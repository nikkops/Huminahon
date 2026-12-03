# Huminahon
 
*Predicting How Long Philippine Soil Takes to Settle After Typhoons*
 
A data pipeline and machine learning project built on NASA Earth observation data. It measures how many days soil moisture takes to return to its seasonal normal after typhoons and heavy-rain floods, then predicts which areas stay waterlogged longest.
 
**Status:** in progress. Themed on the NASA Space Apps 2026 challenge "Be an Earth System Trend Detective". Ingestion of the event windows is complete (see Checkpoint 7).
 
## Research question
 
After a typhoon or flood event, how many days until root-zone soil moisture returns to its normal seasonal range, and which Luzon regions stay waterlogged longest (relevant for crop areas)?
 
## Study area
 
- Luzon: latitude 13.69 to 18.62, longitude 119.48 to 122.72.
- Data starts in April 2015, when SMAP L4 begins.
- Region is stored as a partition column, so the Visayas and Mindanao can be added in version 2 without a redesign.
## Data sources
 
| Data | Product | Used for | Notes |
|---|---|---|---|
| Soil moisture | SMAP L4 `SPL4SMGP` V008 | Root-zone wetness (the recovery target) | 3-hourly, 9 km grid, partly model output. Starts 2015-03-31 |
| Rainfall | GPM IMERG Final Run daily `GPM_3IMERGDF` V07 | Rainfall total and peak | 0.1 degree, mm/day, days are UTC. **The V07 Final record ends on 2025-09-30** |
| Storm events | IBTrACS v04r01, Western Pacific | Storm list, wind strength | Wind in knots, tracks cyclones only |
| Land cover, soil, elevation | MODIS MCD12C1, SMAP L4 constants | Version 2 | Not used in version 1 |
 
## Method (planned)
 
- **Target:** days until root-zone wetness returns to its seasonal normal range.
- **Models:** survival analysis (a recovery is censored if the next storm interrupts it) and gradient boosting.
- **Features:** rainfall total and peak, storm wind strength, pre-event wetness, season, location, days since the previous storm.
- **Evaluation:** train/test split by event, baselines, SHAP and feature importance.
## AWS design
 
- **Region:** `us-west-2`, where NASA Earthdata Cloud data is hosted.
- **Storage:** one S3 bucket with these prefixes: `raw/smap/`, `raw/imerg/`, `raw/ibtracs/`, `reference/`, `processed/`, `athena-results/`, `models/`, `artifacts/layers/`. The dashboard goes in its own small bucket.
- **Ingestion:** one job per day (a Lambda function), so failures stay isolated, jobs can run in parallel and a single day can be retried. The days are queued in SQS (`huminahon-ingest-queue`, with a dead-letter queue `huminahon-ingest-dlq`) and Lambda reads them with a concurrency limit of 5. The function gets its libraries (numpy, h5py, earthaccess) from a Lambda layer.
- **Secrets and permissions:** the Earthdata username and password are kept in Parameter Store (username as String, password as SecureString). Code uses an IAM role (`huminahon-ingest-lambda-role`) with least-privilege permissions, not access keys.
- **Later:** Parquet files queried with Glue and Athena, modelling, a static dashboard served through CloudFront, and infrastructure as code.
## Key decisions
 
- **Scope:** Luzon only for version 1.
- **"Raw" data** means as delivered by NASA, restricted to the Luzon box. The cut is made right after reading.
- **UTC days** are used for both datasets. Manila's midnight (16:00 UTC) falls in the middle of a 3-hour SMAP window, so it cannot be cut cleanly.
- **SMAP day filter:** keep a granule only if its start time falls on the target date. Searching by date range also returns the previous day's last window.
- **Land mask:** SMAP water cells hold the fill value -9999, so land cells are the ones that are not -9999. The mask is built once, because the grid is the same in every file.
- **Output granularity:** one file per day in `raw/`, to avoid thousands of tiny files that slow Athena down. A consolidated layer in `processed/` is planned.
- **Output file format:** a plain NumPy file (`.npz`) per day per dataset in `raw/`, keyed by date: `raw/smap/date=YYYY-MM-DD/smap_YYYYMMDD.npz` and `raw/imerg/date=YYYY-MM-DD/imerg_YYYYMMDD.npz`. Keying by date, not by event, means days shared by overlapping storm windows are stored once. The ingestion Lambda has no pandas or pyarrow (they pushed the package past Lambda's 250 MB limit), so a separate later step converts to Parquet (one row per cell per timestamp) in `processed/`, because Athena and Glue read Parquet natively.
- **Skip if exists:** before fetching a day, the function checks for the exact output key (or the no-data marker) with `head_object`. An S3 upload only appears once complete, so a crashed run never leaves a half-written file, and reruns are safe.
- **No-data markers:** when a search succeeds but NASA returns nothing for a day, the function writes a small `NO_DATA.json` in that day's folder (with the dataset, the date and the check time). Errors raise and write no marker, so real failures stay visible. Markers are permanent, so they must be deleted before a day is fetched again.
- **A day counts as done** only when both `raw/smap/date=...` and `raw/imerg/date=...` exist.
- **Unit of work:** one day per Lambda run. A whole 21-day event would take about 17 minutes, over Lambda's 15-minute limit.
- **Event list:** storms with peak wind of at least 34 kt (78 events). Anchor date is `first_in_zone`, because that is when rain starts reaching the soil.
- **Event window:** from `first_in_zone` minus 7 days (the pre-storm baseline) to `last_in_zone` plus 14 days (recovery). Windows are 22 to 28 days long. A fixed window from the first day would cut recovery short for storms that stay in the zone for several days.
- **Rainfall coverage (version 1):** use IMERG V07 Final only, which ends on 2025-09-30. Events that fall after that date are flagged and kept out of the rainfall-based analysis for now. IMERG Late Run is not mixed in, to keep one consistent product. IMERG V08 is tracked for a later upgrade.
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
- Two leftover test files sit in `raw/` outside the `date=` pattern (one SMAP, one IMERG, both for 2020-11-08, in `.nc4` format). They are harmless now but must be dealt with before the Parquet and Athena step.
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
**Next:** fetch IBTrACS once into `raw/ibtracs/`, add a flag for the rainfall-complete events to the event list, deal with the two leftover test files, then convert to Parquet and query with Athena.
 
## Open questions for the next session
 
**Data and modelling**
- Is the `sm_rootzone_pctl` climatology seasonal, or can it not replace a self-built baseline?
- How are SMAP (9 km) and IMERG (0.1 degree) put on a common grid, and how is the land mask applied to IMERG?
- Events inside the SMAP outage windows (2019 and 2022) are flagged in the event list. Should they be dropped, kept or analysed separately?
- What should be done with the 8 storms that have no wind value?
- Are the SMAP times in the files the window midpoints?
- Storm tracks: fetch IBTrACS once into `raw/ibtracs/` as a separate step.
- Has IMERG V08 Final been released? If so, would it be better to re-fetch the whole record in V08 (a clean single product) than to stay on V07 for version 1? That needs the old IMERG markers deleted first.
- How is the rainfall-complete flag stored for the 12 affected events (a column in the event list, or a filter in the model step)?
**Reading speed**
- A SMAP day takes about 50 to 60 seconds, mostly reading four full-grid variables from each of 8 files. It was fast enough with 5 days in parallel, so inner parallelism is not needed for now.
**AWS housekeeping**
- Was the `iam:PassRole` policy for the builder group actually saved? (The function was created fine, so it may already work.)
- What happens to the two leftover `.nc4` test files in `raw/`?
- Should the layer build commands, the function code and the driver scripts go into the repo so everything can be rebuilt?
- Check the budget now that the full run is done.
## Known limitations
 
- SMAP L4 is partly model output, not purely observed.
- SMAP L4 is model-only during instrument outages (June to July 2019, August to September 2022), and these overlap typhoon season.
- SMAP (9 km grid) and IMERG (0.1 degree grid) use different grids, so combining them needs a decision (regridding or aggregation).
- IMERG V07 Final has no data after 2025-09-30, so 12 of the 78 events (8 fully, 4 partly) have no complete rainfall record in version 1.
- IMERG is less accurate over complex terrain and coasts.
- IMERG includes ocean cells, so a land mask is needed so both datasets cover the same places.
- IBTrACS only tracks cyclones, so non-storm rain events (monsoon, shear lines) are not included.
- Only a few days around one storm have been checked so far, and box averages hide cell-level variation.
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
- [ ] IBTrACS into `raw/ibtracs/`
- [ ] Flag the rainfall-complete events and clean up the leftover test files
- [ ] Convert to Parquet, query with Athena
- [ ] Seasonal baselines and recovery-time target
- [ ] Modelling and SHAP
- [ ] Static dashboard
- [ ] Infrastructure as code
 
