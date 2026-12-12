# Huminahon

*Predicting How Long Philippine Soil Takes to Settle After Typhoons*

A data pipeline and machine learning project built on NASA Earth observation data. It measures how many days soil moisture takes to return to its normal level after typhoons and heavy-rain floods, then predicts which areas stay waterlogged longest.

**Status:** in progress. Themed on the NASA Space Apps 2026 challenge "Be an Earth System Trend Detective". Ingestion is complete (Checkpoint 7), the data is converted to Parquet and queryable in Athena (Checkpoint 8), the recovery-time target was defined and checked by hand on Typhoon Vamco (Checkpoint 9), and it is now computed for all 78 events with a flag for clustered storms (Checkpoint 10). Next: the per-cell version and the feature table, then modelling.

## Research question

After a typhoon or flood event, how many days until root-zone soil moisture returns to its normal level, and which Luzon regions stay waterlogged longest (relevant for crop areas)?

## Study area

- Luzon: latitude 13.69 to 18.62, longitude 119.48 to 122.72.
- Data starts in April 2015, when SMAP L4 begins.
- Region is stored as a partition column, so the Visayas and Mindanao can be added in version 2 without a redesign.

## Data sources

| Data | Product | Used for | Notes |
|---|---|---|---|
| Soil moisture | SMAP L4 `SPL4SMGP` V008 | Root-zone wetness (the recovery target) | 3-hourly, 9 km grid, partly model output. Starts 2015-03-31 |
| Rainfall | GPM IMERG Final Run daily `GPM_3IMERGDF` V07 | Rainfall total and peak | 0.1 degree, mm/day, days are UTC. **The V07 Final record ends on 2025-09-30** |
| Storm events | IBTrACS v04r01, Western Pacific | Storm list, wind strength | Wind in knots, tracks cyclones only. Not yet in S3 (download blocked) |
| Land cover, soil, elevation | MODIS MCD12C1, SMAP L4 constants | Version 2 | Not used in version 1 |

## Method (planned)

- **Target:** days until soil moisture returns to its pre-storm baseline (see "Recovery-time target" under Key decisions), for both the surface and the root-zone layer.
- **Models:** survival analysis (a recovery is censored if the next storm interrupts it or the window ends first) and gradient boosting.
- **Features:** rainfall total and peak, storm wind strength, pre-event wetness, season, location, days since the previous storm.
- **Evaluation:** train/test split by event, baselines, SHAP and feature importance.

## AWS design

- **Region:** `us-west-2`, where NASA Earthdata Cloud data is hosted.
- **Storage:** one S3 bucket with these prefixes: `raw/smap/`, `raw/imerg/`, `raw/ibtracs/`, `reference/`, `processed/`, `athena-results/`, `models/`, `artifacts/layers/`, `artifacts/scripts/` (backed-up scripts), `processed/targets/` (recovery tables). The dashboard goes in its own small bucket.
- **Ingestion:** one job per day (a Lambda function), so failures stay isolated, jobs can run in parallel and a single day can be retried. The days are queued in SQS (`huminahon-ingest-queue`, with a dead-letter queue `huminahon-ingest-dlq`) and Lambda reads them with a concurrency limit of 5. The function gets its libraries (numpy, h5py, earthaccess) from a Lambda layer.
- **Conversion:** a second Lambda (`huminahon-convert`) turns one month of daily `.npz` files into one Parquet file, using AWS's managed "AWS SDK for pandas" layer (pandas and pyarrow), which the ingestion function cannot carry.
- **Query:** Athena over the Parquet files in `processed/`, through external tables in a Glue Data Catalog database (`huminahon`). No Glue crawler, to avoid cost.
- **Secrets and permissions:** the Earthdata username and password are kept in Parameter Store (username as String, password as SecureString). Code uses IAM roles with least-privilege permissions (`huminahon-ingest-lambda-role`, `huminahon-convert-lambda-role`), not access keys.
- **Later:** modelling, a static dashboard served through CloudFront, and infrastructure as code.

## Key decisions

- **Scope:** Luzon only for version 1.
- **"Raw" data** means as delivered by NASA, restricted to the Luzon box. The cut is made right after reading.
- **UTC days** are used for both datasets. Manila's midnight (16:00 UTC) falls in the middle of a 3-hour SMAP window, so it cannot be cut cleanly.
- **SMAP day filter:** keep a granule only if its start time falls on the target date. Searching by date range also returns the previous day's last window.
- **Land mask:** SMAP water cells hold the fill value -9999, so land cells are the ones that are not -9999. The mask is built once, because the grid is the same in every file.
- **Output granularity:** one file per day in `raw/`, to avoid thousands of tiny files that slow Athena down. A consolidated layer in `processed/` holds one Parquet file per dataset per month.
- **Output file format:** a plain NumPy file (`.npz`) per day per dataset in `raw/`, keyed by date: `raw/smap/date=YYYY-MM-DD/smap_YYYYMMDD.npz` and `raw/imerg/date=YYYY-MM-DD/imerg_YYYYMMDD.npz`. Keying by date, not by event, means days shared by overlapping storm windows are stored once. The ingestion Lambda has no pandas or pyarrow (they pushed the package past Lambda's 250 MB limit), so a separate step converts to Parquet, because Athena and Glue read Parquet natively.
- **Skip if exists:** before fetching a day, the function checks for the exact output key (or the no-data marker) with `head_object`. An S3 upload only appears once complete, so a crashed run never leaves a half-written file, and reruns are safe.
- **No-data markers:** when a search succeeds but NASA returns nothing for a day, the function writes a small `NO_DATA.json` in that day's folder (with the dataset, the date and the check time). Errors raise and write no marker, so real failures stay visible. Markers are permanent, so they must be deleted before a day is fetched again.
- **A day counts as done** only when both `raw/smap/date=...` and `raw/imerg/date=...` exist.
- **Unit of work:** one day per Lambda run. A whole 21-day event would take about 17 minutes, over Lambda's 15-minute limit.
- **Event list:** storms with peak wind of at least 34 kt (78 events). Anchor date is `first_in_zone`, because that is when rain starts reaching the soil.
- **Event window:** from `first_in_zone` minus 7 days (the pre-storm baseline) to `last_in_zone` plus 14 days (recovery). Windows are 22 to 28 days long. A fixed window from the first day would cut recovery short for storms that stay in the zone for several days.
- **Rainfall coverage (version 1):** use IMERG V07 Final only, which ends on 2025-09-30. Events that fall after that date are flagged and kept out of the rainfall-based analysis for now. IMERG Late Run is not mixed in, to keep one consistent product. IMERG V08 is tracked for a later upgrade.
- **Parquet layout:** one file per dataset per month, at `processed/{dataset}/region=luzon/year=YYYY/month=MM/{dataset}_{YYYY-MM}.parquet` (snappy). `region`, `year` and `month` live only in the folder path, not inside the file, and Athena reads them as partition columns. SMAP has one row per land cell per 3-hour window (water cells are dropped, -9999 becomes NaN). IMERG has one row per cell per day (negative values become NaN). SMAP times are stored as text, not timestamps.
- **Recovery-time target (final, Checkpoint 10):** the baseline is the average soil moisture over the 7 days before `first_in_zone` (`window_start` to the day before `first_in_zone`, at least 4 days of data). The peak is the wettest day from `first_in_zone` to `last_in_zone` plus **P = 4** days. Recovery is the first day that starts **N = 3** days in a row at or below `baseline + (1 - F) x (peak - baseline)` with **F = 0.9** (the soil has lost 90% of its rise). Recovery time is the days from the peak to that day. If no such run appears before `window_end`, the row is `censored` and keeps the days observed. It is computed separately for the surface (`sm_surface`) and root-zone (`sm_rootzone`) layers. N, F and P are command-line settings of `recovery.py`. Option B (return to the normal level for the time of year) is kept for later, see Checkpoint 9.
- **Clustered storms are flagged, not dropped:** `gap_days` is the number of days between the previous storm's `last_in_zone` and this storm's `first_in_zone` (storms ordered by `first_in_zone`), and `clustered` is True when `gap_days` is 7 or less (the length of the baseline window). 23 of the 78 events are clustered. Their baseline can already be wet from the previous storm, so their recovery times are not directly comparable with isolated storms. Both columns stay in the table, and `clustered` is used as a model input or to split the analysis.

## Updates

### Checkpoint 1

Started setting up AWS. Created an IAM group with the PowerUserAccess policy for the users who act as builders. This policy does not allow viewing billing or managing IAM. Also created a Budget under Billing with a monthly cap of $20. Lastly, created an S3 bucket in the `us-west-2` Region. This Region was selected so the NASA data can be read in-region without having to download it over the internet, even though other Regions are geographically closer to the Philippines. The bucket uses the default SSE-S3 encryption, and versioning is turned off for now.

### Checkpoint 2

Set up the bucket prefixes and ran a pilot search for one day of Typhoon Vamco (2020-11-12) from AWS CloudShell, using the `earthaccess` library with the Earthdata login read from environment variables.

**Findings**

- IMERG returns 1 file per day, about 28.9 MB, covering the whole globe.
- SMAP L4 returns 8 files per day (one per 3 hours), about 140.8 MB each. Storing every file whole for all events would be roughly 1.8 TB, so only the needed variables and the Luzon cells will be read.
- The SMAP search returned 9 files instead of 8. The extra file belonged to the previous day, because its window ends exactly at 00:00. The fix is to filter by start date.
- Each SMAP variable is stored as one block covering the whole grid (1624 x 3856 cells, float32), so slicing a small area saves less than expected. The saving comes from reading only the 4 variables needed out of about 50.
- Opening a granule takes under a second, because the file is read lazily.
- Both a direct `s3://` link and an `https://` link exist for each file. The library's in-region check reported `False` even in `us-west-2`. The cause is not confirmed, and direct S3 access has not been tested yet.

**Lessons**

- In `read -s -p "prompt" NAME`, the variable name at the end is what stores the input. Without it, the input is dropped.
- CloudShell runs Python in a virtual environment, so `pip install --user` does not apply.
- S3 folders are only key prefixes, which is why the CLI shows them as `PRE`.

**Next:** find the Luzon grid cells once from `cell_lat` and `cell_lon`, check whether `sm_rootzone_pctl` is useful for the seasonal baseline, time the read of one granule, then time a full event window.

### Checkpoint 3

Finished the pilot reads for both datasets on one day of Typhoon Vamco, in AWS CloudShell, and worked out the Luzon windows.

**Results**

- **SMAP window:** the Luzon box is a clean rectangle on the grid (rows 553 to 619, columns 3208 to 3241), so 67 x 34 = 2,278 cells. Of these, 1,354 hold valid data, which matches the earlier land-cell count. The remaining cells are water.
- **SMAP read time:** about 1 second for the four variables (`sm_surface`, `sm_rootzone`, `sm_surface_wetness`, `sm_rootzone_wetness`), plus about 0.7 seconds to open the file. Mean root-zone wetness for the Nov 11 22:30 UTC window was 0.944, consistent with the earlier peak.
- **IMERG window:** the `precipitation` variable has axis order (time, lon, lat). The Luzon window is 32 x 49 = 1,568 cells, read in about 0.9 seconds, plus 0.6 seconds to open. The Nov 12 window mean (37.5 mm/day) and maximum (246.6 mm/day) match the earlier box check.
- **Estimate:** about 5.5 minutes per event window (168 SMAP files and 21 IMERG files), read one after another. That fits inside Lambda's 15-minute limit. This comes from single measurements, probably over HTTPS, so it will be measured again inside the Lambda.

**Findings**

- `sm_rootzone_pctl` is a percentile (0 to 100) of root-zone soil moisture. NASA's percentile conversion uses a static climatology data set. It is not yet known whether that reference varies through the year, so it may or may not replace a self-built seasonal baseline.
- SMAP L4 relies on a land model alone during instrument outages (19 June to 23 July 2019 and 6 August to 20 September 2022). Storm events in those windows need flagging.

**Next:** decide the output file format, store the Earthdata login in Parameter Store, then create the Lambda role and function.

### Checkpoint 4

Stored the Earthdata login in Parameter Store, created the Lambda role and function, and got the dependency layer working.

**What was built**

- **Parameter Store:** two parameters under a `/huminahon/earthdata/` path, the username as a String and the password as a SecureString (free on the Standard tier, encrypted with the default AWS-managed key). Parameter Store was chosen over Secrets Manager because it costs nothing for this use.
- **Lambda role:** `huminahon-ingest-lambda-role`, trusted by `lambda.amazonaws.com`, plus the basic execution policy for logs. Its inline policy allows only: read and write objects under `raw/*`, list the bucket limited to the `raw/` prefix, and read parameters under the Earthdata path. Nothing else.
- **Lambda function:** `huminahon-ingest`, with a first test that read both parameters (decrypting the password) and returned only their lengths, so the login itself is never printed or logged.
- **Layer:** `huminahon-deps` (version 1), built in CloudShell with `pip install earthaccess h5py numpy --target ./python`, zipped (about 49 MB, 139 MB unzipped), uploaded to `artifacts/layers/` in the bucket, then created from that S3 location in Copy mode. Compatible with Python 3.13 and x86_64.
- **Import test:** numpy 2.5.5, h5py 3.16.0 and earthaccess 1.0.0 all import from the layer. The run took about 2 seconds and used 126 MB of the 1,024 MB configured.

**Lessons**

- The first build (with pandas and pyarrow) was 389 MB unzipped, over Lambda's 250 MB limit for function plus layers. Dropping pandas and pyarrow from the ingestion step brought it to 139 MB. Parquet conversion moves to a separate step later.
- A layer must match the Lambda's Python version and CPU architecture. CloudShell had Python 3.13 while the function defaulted to a newer runtime, so the function's runtime was changed to 3.13 instead of rebuilding the layer.
- A layer over 50 MB cannot go through the console's direct upload, so it goes via S3 first.
- Lambda roles give temporary credentials, so no access keys are stored anywhere.

### Checkpoint 5

Wrote the one-day ingestion function and checked its output against the pilot numbers.

**Results**

- **Direct S3 access works from Lambda.** The function logs in with the Parameter Store values, searches, and opens NASA's files straight from the NSIDC S3 bucket. Search took about 0.5 seconds, getting the S3 filesystem about 0.6 seconds, and opening one SMAP granule about 1.7 seconds. The CloudShell in-region flag reading `False` turned out not to matter.
- **The function:** input is `{"date": "YYYY-MM-DD"}`. For that day it writes one SMAP file (4 variables, shape 8 windows x 67 x 34, fill value -9999 kept as delivered) and one IMERG file (precipitation 32 x 49 in mm/day, plus lon and lat), then skips any file that already exists.
- **Checked against the pilot for 2020-11-12:** 8 SMAP windows with 1,354 valid land cells each, IMERG mean 37.47 and max 246.6 mm/day. These match the CloudShell pilot, so the window slices and the (time, lon, lat) axis order are right. A second run skipped SMAP, as designed.
- **Timing:** about 50 seconds for one SMAP day (8 files, roughly 6 seconds each, much slower than the 1 second pilot read) and 2.3 seconds for IMERG. Peak memory was 363 MB of the 1,024 MB set. At this rate a 21-day event would take about 17 minutes, which is why the unit of work is now one day.

**Lessons**

- Lambda has no environment variables set for the login, so the function reads the two parameters itself and sets `EARTHDATA_USERNAME` and `EARTHDATA_PASSWORD` before calling `earthaccess.login(strategy="environment")`. Setting `HOME` to `/tmp` first avoids write errors, since only `/tmp` is writable.
- IMERG's data file has a different extension from SMAP's `.h5`, so the first version failed with an empty link list. The link filter now accepts several extensions and reports the links it saw if none match.
- The timeout needs raising from the 3-second default (set to 120 seconds).
- CloudShell's Python is separate from the layer, so `numpy` had to be installed there with `pip install numpy` to inspect the files.
- The SMAP times saved in the files (01:30, 04:30, ..., 22:30) look like the midpoints of each 3-hour window, not the starts. Worth confirming before building time features.

### Checkpoint 6

Built the event list with its windows, saved it to `reference/`, and tested the function on three more days.

**Event list**

- The source file from the earlier laptop work (`events_luzon.csv`) holds 112 storms that entered the Luzon zone, with columns `SID`, `name`, `first_in_zone`, `last_in_zone` and `peak_wind_kt`. Keeping only peak wind of at least 34 kt gives exactly 78 events, matching the earlier count.
- Eight storms have a blank wind value (BARIJAT 2018, SOULIK 2024, TAPAH 2025 and five unnamed ones). The filter drops them. A blank means unknown, not necessarily weak, so they may need a second look.
- The file has no date for peak wind, so the anchor cannot be the peak-wind day without going back to IBTrACS.

**Decisions**

- **Anchor date:** `first_in_zone`, because that is when the rain starts reaching the soil. By `last_in_zone` the downpour may already have happened.
- **Window:** `first_in_zone` minus 7 days to `last_in_zone` plus 14 days (option 2). The alternative, a fixed 7 days before and 14 days after the first day, would give long storms (SAOLA 2023 stayed six days) only about 8 days of recovery. Storms stay in the zone 1.6 days on average (maximum 6, and 14 of 78 stay 3 days or more).
- **Cost of the choice:** about 1,309 unique days against 1,235 for fixed windows, so 74 more days (about 6%). At about 53 seconds per SMAP day, the full run is roughly 19 hours of Lambda time (about 70,000 GB-seconds at 1,024 MB). This is an estimate, to be checked against the budget after the first larger run.
- **Censoring:** if the next storm arrives before the soil has recovered, the true recovery time is not seen, only that it is longer than the days observed. These events stay in the data with an event flag of 0 and are handled by the survival model, not dropped. Longer windows overlap the next storm more often, so more events end up censored, which is real information and not a flaw.

**What was saved**

- `reference/event_windows.csv` (6,066 bytes): `event_id`, `name`, `first_in_zone`, `last_in_zone`, `peak_wind_kt`, `window_start`, `window_end`, `n_days` and `overlaps_smap_outage`. Windows are 22 to 28 days long.
- Three events overlap the SMAP model-only outage windows and are flagged: DANAS 2019, MA-ON 2022 and NORU 2022.
- MAYSAK 2015 starts its window on 2015-03-28, before SMAP begins in April 2015, so the earliest days will have no data. The function needs a clear way to record that.

**Small batch test**

- Ran the function for 2020-11-10, 2020-11-11 and 2020-11-13, joining the earlier 2020-11-12. All four days wrote 8 SMAP windows and an IMERG array of shape 32 x 49.
- SMAP took 53.6 to 59.6 seconds a day and IMERG 1.8 to 2.4 seconds, well inside the 120-second timeout.
- Rerunning 2020-11-12 printed "skipped (already exists)" for both datasets, as designed.
- Sizes in S3: SMAP about 96 to 103 KB a day and IMERG about 4 to 6 KB a day, so the full run needs roughly 130 MB for SMAP.
- Two leftover test files sat in `raw/` outside the `date=` pattern (one SMAP, one IMERG, both for 2020-11-08, in `.nc4` format). They were deleted in Checkpoint 8.

**Lesson**

- With `aws s3 ls`, add `--recursive` to see files inside the prefixes. Without it only the first level is shown.

**Next:** build the driver that turns each event window into dates, skips days that already exist and runs one invocation per missing day, while tracking failures.

### Checkpoint 7

Built the day-by-day driver on SQS, ingested every event day before July 2026, and found that IMERG V07 Final stops on 2025-09-30.

**The driver**

- **To-do list:** `make_days.py` reads `event_windows.csv` and puts every window day into a set, so days shared by overlapping windows count once. The result is 1,309 unique days (2015-03-28 to 2026-08-20), saved as `all_days.txt`. `todo_days.py` lists the S3 day folders under both `raw/smap/` and `raw/imerg/`, treats a day as done only if it is in both, and writes the rest to `todo_days.txt`.
- **No-data marker:** the first 10-day trial showed that days before SMAP's start (2015-03-28 to 2015-03-30) wrote no file, so they stayed on the to-do list forever. The function now writes a small `NO_DATA.json` in that day's folder when the search succeeds but returns nothing, and skip-if-exists checks for either the data file or the marker. A marker file was chosen over a separate list of days because it sits next to the data and a single `aws s3 ls --recursive` shows every gap. It costs almost nothing, since markers are a few bytes. Errors still raise and write no marker.
- **Queue:** `huminahon-ingest-queue` (Standard, visibility timeout 720 seconds, which is 6 times the 120-second function timeout, 4-day retention) with a dead-letter queue `huminahon-ingest-dlq` (14-day retention, 3 maximum receives). With a short visibility timeout a slow SMAP day would reappear while still running, and days that actually worked could land in the DLQ.
- **Lambda trigger:** SQS trigger on `huminahon-ingest` with batch size 1 and maximum concurrency 5. The account's Lambda concurrency limit is 10, so 5 leaves room and avoids pushing NASA hard.
- **Handler:** the function accepts either an SQS message (`{"Records": [{"body": "{\"date\": ...}"}]}`) or a manual `{"date": ...}` event, through a shared `process(day)`. It has no try/except on purpose, so a failed day raises, goes back to the queue and is retried.
- **Permissions:** an inline policy `huminahon-ingest-sqs-read` on the Lambda role allows only `sqs:ReceiveMessage`, `sqs:DeleteMessage` and `sqs:GetQueueAttributes` on that one queue. It was added with the root account, since the builder group (PowerUserAccess) cannot manage IAM. No send permission is needed, because the sender is the builder's own user.
- **Sending:** days are sent from CloudShell with `aws sqs send-message` through `xargs -P 10`.
- **Trial:** 10 days went through the queue first, and `todo_days.py` moved from `1309 14 1295` to `1309 24 1285`, as predicted, with an empty DLQ.
- **Full run:** the 1,242 days before 2026-07-01 were sent in one go (`todo_main.txt`). The 43 days from 2026-07-01 to 2026-08-20 were held back because IMERG might not have been published for them. The queue emptied on its own in well under a day, the DLQ stayed empty, and `todo_days.py` ended at `1309 1266 43`.

**Checking the output**

- Counts in S3: 1,263 SMAP files, 1,158 IMERG files and 111 `NO_DATA.json` markers.
- Expected 1,266 IMERG files and 3 markers. The 3 SMAP markers are the days before SMAP's start. The other **108 markers are IMERG days** where the search succeeded and returned nothing. The empty DLQ was not a sign that everything was complete, because successful empty searches do not fail.
- By month, the IMERG markers fall in 2025-10 (31 days), 2025-11 (30), 2025-12 (10), 2026-01 (22) and 2026-06 (15).

**Finding: IMERG V07 Final stops on 2025-09-30**

- NASA's V07 Final Run record ended on 30 September 2025, because the parent products (CORRA and GPROF) are being upgraded to V08 and running V07 code on them could create discontinuities in the Final record.
- NASA's 6 August 2026 notice says the V08 Final Run will more likely be released in fall 2026, with no firm date, and that the Early and Late Runs stay in a hybrid mode until at least winter 2026. It has not been checked whether V08 Final has been released since.
- The markers are therefore correct, not "not yet published". All 12 events whose windows reach past 2025-09-30 are touched: **8 events lie entirely after it** (FENGSHEN, KALMAEGI, FUNG-WONG, KOTO, NOKAEN, MEKKHALA, NOUL, PEILOU) and **4 are partly affected** (MITAG, RAGASA, BUALOI, MATMO, which have rainfall for the storm but not the last days of recovery). The other 66 events are unaffected.

**Decision:** version 1 uses IMERG V07 Final only (through 2025-09-30) and does not mix in Late Run. The affected events are flagged and kept out of the rainfall-based analysis for now. The 43 held-back late days are not run, since they have no V07 Final rainfall to pair with. IMERG V08 is tracked for a later upgrade (see below).

**Lessons**

- The AWS CLI waits 60 seconds for a reply by default, close to a SMAP day's run time, so synchronous invokes need `--cli-read-timeout 0`.
- An empty DLQ does not mean complete data. Always compare file counts and marker counts with what was expected.
- Markers are permanent: if V08 data is fetched later, the old IMERG markers must be deleted first, or skip-if-exists will block the rerun.
- The queue lets a long job run without CloudShell staying open (CloudShell closes after about 20 to 30 minutes of inactivity).

**Next (done in Checkpoint 8 unless noted):** flag the rainfall-complete events, deal with the two leftover test files, then convert to Parquet and query with Athena. IBTrACS is still open.

### Checkpoint 8

Flagged the event list, cleaned up, converted all raw data to Parquet with a second Lambda, and queried it through Athena.

**Housekeeping**

- The flagged event list is uploaded as `reference/event_windows.csv` (6,487 bytes). New column `imerg_v07_coverage`: 66 events `full`, 4 `partial` (MITAG, RAGASA, BUALOI, MATMO) and 8 `none` (FENGSHEN, KALMAEGI, FUNG-WONG, KOTO, NOKAEN, MEKKHALA, NOUL, PEILOU). The old 6,066-byte version was replaced.
- The two leftover `.nc4` test files were deleted after confirming the `.npz` files for 2020-11-08 exist. `raw/` now holds only the `date=` folders.
- **IBTrACS is blocked.** The NCEI download folder was not loading on 2026-12-03 and was still down on a later try. It is parked: retry the folder later, download the Western Pacific CSV, upload it to `raw/ibtracs/` and note the download date. IBTrACS is not needed for the steps below.

**Cell coordinates**

- The SMAP `.npz` files have no latitude or longitude, only positions on the grid. The coordinates were read once from one SMAP granule (`cell_lat` and `cell_lon`, sliced to the Luzon rows and columns) and saved as `reference/smap_cell_coords.npz`, with arrays `lat` and `lon` of shape (67, 34). Latitudes run from 13.72 to 18.57 and longitudes from 119.55 to 122.63. IMERG files already carry `lon` and `lat`.

**The converter**

- **Function:** `huminahon-convert` (Python 3.13, 1,024 MB, 5-minute timeout). It needs pandas and pyarrow, which the ingestion layer cannot carry, so it uses AWS's managed layer `AWSSDKPandas-Python313` (version 17). Import test: numpy 2.5.4, pandas 3.1.0, pyarrow 24.0.0.
- **Input:** `{"dataset": "smap" | "imerg", "month": "YYYY-MM"}`. It lists that month's `.npz` keys under `raw/{dataset}/date={month}-*`, builds a table, and writes one Parquet file (snappy) per month. One month per run keeps each run well inside the time limit, and the month is the same unit as the Athena partition. It reports the number of days and rows, or "no day files found".
- **Role:** `huminahon-convert-lambda-role`, with the basic execution policy plus an inline policy `huminahon-convert-s3`: `s3:GetObject` on `raw/*` and on `reference/smap_cell_coords.npz`, `s3:PutObject` on `processed/*`, and `s3:ListBucket` on the bucket restricted to the `raw/*` and `processed/*` prefixes. Object actions target `bucket/key`, while `ListBucket` targets the bucket itself.
- **SMAP table:** columns `date`, `time_utc`, `grid_row`, `grid_col`, `lat`, `lon`, `sm_surface`, `sm_rootzone`, `sm_surface_wetness`, `sm_rootzone_wetness`. Only land cells are kept (1,354 per window, 8 windows a day) and -9999 becomes NaN.
- **IMERG table:** columns `date`, `lat`, `lon`, `precipitation_mm_day`, with negative values turned into NaN.

**Conversion results**

- **SMAP:** 67 months, 13,680,816 rows. This equals 1,263 days x 8 windows x 1,354 land cells. The first test month (2020-11) gave 26 days and 281,632 rows.
- **IMERG:** 62 months, 1,158 days, 1,815,744 rows (1,158 x 1,568 cells).
- Parquet column types: text became `string`, integers `bigint`. In the IMERG files `lat` is a `double` while `lon` is a `float`.

**Athena**

- Created a database `huminahon` and set the query results location to `s3://huminahon-bucket-main/athena-results/`.
- **External tables.** `huminahon.smap` and `huminahon.imerg` are external tables: Athena stores only the table definition and reads the Parquet files where they already are in S3. Dropping a table does not delete data, so a wrong column type is fixed with `DROP TABLE` and a new `CREATE`.
- **Partitions.** Both tables are `PARTITIONED BY (region, year, month)`, matching the folder names. A query with `WHERE year = '2020' AND month = '11'` reads only that month's file, which keeps queries fast and cheap. `MSCK REPAIR TABLE` registers the folders as partitions. No Glue crawler is used.
- **DDL types:** `lat double, lon float` for IMERG (matching the files), `float` for the SMAP variables.
- **Verified.** SMAP: 67 partitions and `count(*)` = 13,680,816, equal to the conversion total. IMERG: 62 partitions and `count(*)` = 1,815,744, equal to the conversion total.

**Lessons**

- A partition column is read from the folder name, so the folder names must match the DDL exactly (`region=luzon/year=2020/month=11`).
- `lat` and `lon` can have different types in the same file, so check the Parquet schema before writing the DDL.
- In the Lambda console, the Layers box shows "Edit" instead of an "Add a layer" button. Click Edit, then Add a layer.
- Athena returns partition values as text, so filters use `'2020'`, not `2020`.

### Checkpoint 9

First real Athena queries on Typhoon Vamco (November 2020), a look at how soil moisture responds, and the decision on how to define recovery time.

**Rainfall (IMERG), mean over the whole box per day**

- Peak on **2020-11-11**: mean 104.4 mm/day, single-cell maximum 392.7 mm/day. This fits Vamco's passage over Luzon.
- 55.1 mm/day on 2020-11-08, from a system not yet identified (to check against the event list). 30.9 mm/day on 2020-11-01, probably Goni.
- 37.5 mm/day on 2020-11-12, then about 3 mm/day by the 13th and 14th. 26 days came back (Nov 1 to 26), as expected from the windows.
- The box mean includes ocean cells (IMERG has no land mask here), so it is diluted by sea.
- Queries need `NOT is_nan(...)`, because a NaN inside `avg()` turns the whole result into NaN.

**Soil moisture (SMAP), mean over land cells per day**

- Surface soil moisture peaked on **2020-11-12** at 0.435, one day after the rain peak (the 11th was already high at 0.431). Root zone peaked the same day at 0.443.
- The root zone is higher than the surface on every day and falls more slowly (12th to 26th: surface 0.435 to 0.369, root 0.443 to 0.386). The surface dries first because it is exposed to sun and wind, and SMAP L4's model also smooths the deeper layer.
- Soil moisture did **not** settle at the pre-storm level. It kept falling to 0.355 (surface, Nov 25), well below the pre-storm level of about 0.40 to 0.41. It was already wet before Vamco, because of the rain on Nov 1 and Nov 8, so antecedent wetness is a likely model feature.
- Seasons differ a lot: surface soil moisture is about 0.15 in April 2015 and about 0.35 in July 2015.
- Surface moisture rose again on Nov 26 (0.355 to 0.369), when rain returned.

**Decision: option A (pre-storm baseline)**

- **A:** return to the average of the 7 days before the storm. Advantage: the data is already in hand, and no extra download is needed. Weaknesses: overlapping storms (handled as censoring) and a pre-storm level that may already be wet, which makes recovery look faster.
- **B:** return to the normal level for the time of year. Advantage: it does not depend on the days just before the storm. Weaknesses: year-to-year variation, and, more important, the downloaded days are almost all storm windows, so a "normal" built from them would be biased wet. Proper use needs non-storm days too, or NASA's `sm_rootzone_pctl` percentile variable (not yet checked in the files).
- Option A is the primary definition for version 1. B stays on the roadmap as a check.
- **N = 3 days in a row** below the baseline, as a setting, with N = 2 run for comparison. Longer N is stricter but needs more days after the storm, and some windows only have 14 days after `last_in_zone`.

**Vamco by hand (checked against Athena)**

- Event row: `first_in_zone` 2020-11-11, `window_start` 2020-11-04, `window_end` 2020-11-26 (23 days).
- Baseline (Nov 4 to Nov 10): **surface 0.405, root 0.416**. The Athena average matched the hand average of the daily values. The query that returned nothing at first used the CSV's `11/4/20` date format. The Parquet `date` column holds ISO text such as `2020-11-04`, so queries need ISO dates.
- Recovery: the surface is first back at or below 0.405 on **Nov 16 (4 days after the Nov 12 peak)** and the root zone is first at or below 0.416 on **Nov 18 (6 days after the peak)**. With N = 3 both answers stay the same.

**Daily soil table for the script**

- An Athena query returns one row per date with the mean `sm_surface` and `sm_rootzone` over land cells, plus `n_rows`, for all days. Result: **1,263 dates**, matching the SMAP day count. `n_rows` was 10,832 on every row seen (8 windows x 1,354 land cells), so those days have no missing snapshots.
- The result was copied from Athena's saved CSV in `athena-results/Unsaved/2026/12/08/` into CloudShell as `daily_soil.csv` (values come quoted). Athena also saves a `.csv.metadata` file next to each result, so listings are filtered with `grep '\.csv$'`.
- The recovery script `recovery.py` (pandas, one command-line argument for N) was written: for every event and both layers it computes the baseline (needs at least 4 pre-storm days), the peak (wettest day from `first_in_zone` to `window_end`), and the recovery day with a rolling count of N dry days, marking each case as recovered, censored, `no_baseline`, `no_data` or `no_rise`. It writes `recovery_N{N}.csv`. It was run on all events in Checkpoint 10.

**Lessons**

- Athena text comparisons on dates only work with ISO `YYYY-MM-DD`. The CSV's `m/d/yy` format returns nothing.
- Use `<` on the last baseline date, so the storm's own wet day does not leak into the "before" average.
- A window that crosses a month needs `month IN ('10','11')` (or a wider partition filter), not `month = '11'`.
- A box average hides cell-level variation, so these are first looks, not results.

**Next (done in Checkpoint 10):** run the script for all 78 events, check VAMCO against the hand result, and read the status counts.

### Checkpoint 10

Ran the recovery script on all 78 events, tuned its settings, found that clustered storms behave differently, and froze the target definition.

**First run (N = 3, F = 1.0, peak searched over the whole window)**

- 156 rows (78 events x 2 layers): **87 censored, 60 recovered, 5 `no_rise`, 4 `no_baseline`**. VAMCO matched the hand result (surface 4 days, root zone 6 days).
- `no_baseline` is probably two events (one is MAYSAK 2015) whose windows start before SMAP's start.
- Among the recovered rows the longest recovery is 12 days (root) and 13 days (surface), and the typical one is 5 to 6 days. These numbers are capped by the window (14 days after `last_in_zone`), so **the average of the recovered rows alone is biased low**. Censored rows must be kept, which is what survival analysis does.
- Root zone is censored more often than the surface (48 vs 39 of 78), as expected from its slower fall.

**Tuning the rule**

| Setting | censored | recovered | no_rise |
|---|---|---|---|
| N = 3, F = 1.0 (start) | 87 | 60 | 5 |
| N = 2 | 77 | 70 | 5 |
| N = 3, F = 0.9 | 80 | 67 | 5 |

- N = 2 and F = 0.9 each help a little, so the rule itself is not the main cause of censoring. N = 3 stays as the main setting, with N = 2 as a sensitivity check.
- `F = 0.9` means the soil only has to lose 90% of its storm rise. Near the threshold, rounding decides the date: for VAMCO surface, Nov 15 was 0.4084 against a threshold of 0.40834, so recovery is Nov 16.
- **Peak cap.** Among the censored rows, 37 of 80 were watched fewer than 7 days after their peak, and some were watched 0 days. The wettest day anywhere in the window was often a monsoon wet-up or a later storm. The peak is now searched only from `first_in_zone` to `last_in_zone` plus P days.

| P | censored | recovered | no_rise |
|---|---|---|---|
| none | 80 | 67 | 5 |
| 0 | 65 | 71 | 16 |
| 1 | 66 | 73 | 13 |
| 2 | 67 | 73 | 12 |

- The cap removes late peaks (censored down by 13) but moves some rows to `no_rise`: of the 13 fewer censored rows, 6 became recovered and 7 became `no_rise`.
- **Root zone needs a longer peak window.** Root `no_rise` was 9, 6 and 5 for P = 2, 4 and 7, while surface was 3, 2 and 2. The rows leaving `no_rise` became censored, not recovered (root censored 37, 40, 42). **P = 4 was chosen**: P = 7 gains one row and costs one more censored.

**No-rise events and clustered storms**

- At P = 2 the `no_rise` rows came from 9 events. Six were root-only (MERANTI, MITAG, KALMAEGI 2019, YINXING, MATMO, MEKKHALA), which fits the slow root zone. Three failed on both layers: ATSANI, KONG-REY and NOKAEN. NOKAEN (51 kt, January 2026) is probably a weak dry-season storm, not confirmed.
- ATSANI arrived 3 days after GONI and KONG-REY 5 days after TRAMI, so their 7-day baselines were already wet.
- Gap to the previous storm, over all events: **median 22 days, and 23 of 78 events (29%) have a gap of 7 days or less.** These include VAMCO (6 days after ATSANI), GONI, and the November 2024 run KONG-REY, YINXING, TORAJI, USAGI and MAN-YI. Windows are 22 to 28 days long, so many windows overlap the next storm.
- **Decision: flag, do not drop.** Dropping 23 events would remove many of the severe wet-season storms the project is about, and a model trained only on isolated storms would be biased for clusters.

**Final settings:** N = 3, F = 0.9, P = 4. Output columns: `event_id`, `name`, `layer`, `prev_storm`, `gap_days`, `clustered`, `baseline`, `peak_date`, `peak`, `days`, `status`.

| | censored | recovered | no_rise | no_baseline |
|---|---|---|---|---|
| root, isolated (55 events) | 31 | 18 | 4 | 2 |
| surf, isolated | 26 | 26 | 1 | 2 |
| root, clustered (23 events) | 9 | 12 | 2 | 0 |
| surf, clustered | 4 | 18 | 1 | 0 |

- Totals: root 30 recovered, 40 censored, 6 `no_rise`, 2 `no_baseline`; surface 44, 30, 2, 2.
- **Clustered events are censored less often**, the opposite of the first guess. The likely reason (a hypothesis, not tested) is that their baseline is already wet, so the bar is easy to reach. Their recovery days are therefore not comparable with isolated storms, and `clustered` or `gap_days` must go into the model.
- There is no ground truth for recovery times, so the checks are plausibility (the VAMCO hand check) and stability when settings change, not accuracy.

**Saved**

- `processed/targets/recovery_N3_F0.9_P4.csv` (12,771 bytes), `processed/targets/daily_soil.csv` (49,004 bytes, the daily mean `sm_surface` and `sm_rootzone` per date from Athena), and `artifacts/scripts/recovery.py` (2,992 bytes). CloudShell had already lost a script once, so scripts are backed up to S3.

**Lessons**

- Never quote an average recovery time from the recovered rows alone, because the window cuts off the slow ones.
- Pick the rule for dropping or flagging events from a property of all events (the gap), not from which ones failed.
- `aws s3 ls` takes only one path per command.
- Convert every date column before adding `Timedelta` days to it (`last_in_zone` was still text).
- Changing one setting at a time and comparing counts, with a control run (`F = 1.0` reproducing the old numbers), showed where the censoring came from.

**Next:** per-cell version (common grid, land mask for IMERG), the feature table, then the survival model.

## Open questions for the next session

**Data and modelling**
- Is the root-zone model viable with only 30 recovered rows of 78 (40 censored)? If not, revisit option B (a longer window), which would nearly double ingestion.
- How is the `clustered` flag used: as an input, as separate models, or as a sensitivity run on the 55 isolated events only?
- Is NOKAEN (January 2026, 51 kt) a weak dry-season storm with little rain? Which storm caused the Nov 8, 2020 rainfall bump?
- Is the `sm_rootzone_pctl` climatology seasonal, and is it in the granules we read? (Could provide option B.)
- How are SMAP (9 km) and IMERG (0.1 degree) put on a common grid, and how is the land mask applied to IMERG?
- Events inside the SMAP outage windows (2019 and 2022) are flagged in the event list. Should they be dropped, kept or analysed separately?
- What should be done with the 8 storms that have no wind value?
- Are the SMAP times in the files the window midpoints?
- Storm tracks: fetch IBTrACS once into `raw/ibtracs/` when the NCEI download works again.
- Has IMERG V08 Final been released? If so, would it be better to re-fetch the whole record in V08 (a clean single product) than to stay on V07 for version 1? That needs the old IMERG markers deleted first.
- How is the rainfall-complete flag used in the model step for the 12 affected events (a column in the event list, or a filter)?

**AWS housekeeping**
- Record the Athena "Data scanned" figure for the whole-table query (not noted yet), and check the budget now that ingestion and conversion are done.
- Should the layer build commands, the function code (ingest and convert), the driver scripts and `recovery.py` go into a repo so everything can be rebuilt? (`recovery.py` is backed up in S3 for now.)
- Was the `iam:PassRole` policy for the builder group actually saved? (The functions were created fine, so it may already work.)

## Known limitations

- SMAP L4 is partly model output, not purely observed.
- SMAP L4 is model-only during instrument outages (June to July 2019, August to September 2022), and these overlap typhoon season.
- SMAP (9 km grid) and IMERG (0.1 degree grid) use different grids, so combining them needs a decision (regridding or aggregation).
- IMERG V07 Final has no data after 2025-09-30, so 12 of the 78 events (8 fully, 4 partly) have no complete rainfall record in version 1.
- IMERG is less accurate over complex terrain and coasts.
- IMERG includes ocean cells, so a land mask is needed so both datasets cover the same places.
- IBTrACS only tracks cyclones, so non-storm rain events (monsoon, shear lines) are not included.
- Recovery times are computed from box averages, so a storm that only clips part of Luzon can look like it caused no rise.
- 40 of 78 root-zone rows and 30 of 78 surface rows are censored. Recovery times from the recovered rows alone are biased low.
- 23 of 78 events are clustered (previous storm 7 days or less before). Their baseline can already be wet, which makes their recovery look easier. They are flagged, not corrected.
- There is no ground truth for recovery time, so the target can be checked for plausibility and stability but not for accuracy.
- The downloaded days are storm windows only, so a seasonal climatology cannot be built from them without bias.
- The AWS Free plan ends in May 2027, so the project is meant to be rebuilt from code and notes.

## Roadmap

- [x] AWS account, MFA, budget, IAM user, S3 bucket
- [x] Pilot search for one day (IMERG and SMAP)
- [x] Find Luzon grid cells and time one granule read (SMAP and IMERG)
- [x] Decide the output file format and write the first cut-out to S3 (one day, checked against the pilot)
- [x] Test direct S3 access (works from Lambda)
- [x] Store the Earthdata login in Parameter Store
- [x] Create the Lambda role and function, with a working dependency layer
- [x] Event list with windows saved to `reference/`
- [x] Small manual batch of consecutive days (2020-11-10 to 2020-11-13)
- [x] Day-by-day driver: SQS queue with a dead-letter queue and limited concurrency, no-data markers
- [x] Ingest all event days before July 2026 (1,266 days done; 43 late days deliberately not run)
- [x] Flag the rainfall-complete events and clean up the leftover test files
- [x] Convert to Parquet (SMAP 67 months, IMERG 62 months) and query with Athena
- [x] First Athena queries, daily soil table, and the recovery-time definition, checked by hand on Vamco
- [x] Recovery times for all 78 events (N = 3, F = 0.9, P = 4), with clustered-storm flags, saved to `processed/targets/`
- [ ] Per-cell version: common grid, land mask for IMERG
- [ ] Feature table (rainfall total and peak, wind, antecedent wetness, season, location, days since the previous storm)
- [ ] Seasonal baseline check (option B), if the root-zone model is too weak
- [ ] IBTrACS into `raw/ibtracs/` (blocked)
- [ ] Modelling (survival analysis, gradient boosting) and SHAP
- [ ] Static dashboard
- [ ] Infrastructure as code and a repo (function code, layer build commands, driver scripts, `recovery.py`)
