# RANO Changelog
## v1.4.5 (30/11/2026)
- **Unified 4G + 5G RSRP 10m Outdoor Cloud Sync**: upgraded Cloud Sync GUI, 0-byte metadata scanner, and CLI (`--tech 4g|5g|both`, `--4g-only`, `--5g-only`) to ingest both 4G and 5G (SS-RSRP / `5G_RSRP` / `4GAPI_NR_*`) 10m outdoor sector CSVs into `coverage_a1.db` and push delta tiles to Turso Cloud.
- **Smart Noise & Duplicate Filtering**: automatically skips non-RSRP metrics (RSRQ, SINR, Throughput, Serving PCI), 20m/indoor/cluster aggregates lacking a sector column, and auto-unchecks Central-region or backup/duplicate folders in the 0-byte preview list with `[4G]`, `[5G]`, `[4G+5G]` badges.
- **Strict South-Province Turso Routing & 4G/5G Live Stats**: `turso_province_of()` routes only South-region cells (`HCM`, `DNI`, `TNI`) into Turso Cloud (reporting skipped non-South cells cleanly), and **Check Live** now displays per-province 4G vs 5G cell counts.

## v1.4.4 (29/11/2026)
- **Fix Turso Cloud `Check Live` / Delta Sync when ENM SOCKS5 proxy is active**: Turso Cloud HTTPS (`api.turso.tech` / `*.turso.io`) now connects directly (matching `update.rs` & `license.rs`) instead of routing through the internal ENM jump-host SOCKS5 proxy.
- **Cloud Sync Advanced Settings polish**: `Local DB` browse now uses a standard Open File picker (no Windows overwrite prompt), Enter in DB/Vault inputs immediately re-scans, and any Turso connection error is displayed inline.

## v1.4.3 (29/11/2026)
- **Centralized 1-Click Cloud Sync GUI** (Module A1 toolbar → **Cloud Sync**): combines 0-byte CSV folder preview, local `coverage_a1.db` streaming update, and automatic **Turso Cloud Delta Sync** (`HCM` / `DNI` / `TNI`) into a single window — 100% native Rust (zero CLI, zero Python, zero daily settings).
- **Auto-Detection**: automatically locates `coverage_a1.db` next to `swaptool.db`, decrypts the Windows DPAPI vault (`turso\turso_accounts.dpapi`) in RAM, remembers your 4G CSV root folder, and provides 1-click **Check Live** remote Turso status (cells/tiles/bins).
- **0-Byte Metadata Preview**: scans your entire OneDrive 4G tree in ~1 second without downloading cloud-only files, skips already-ingested CSVs automatically, lists ONLY subfolders with new CSVs + checkboxes, and auto-unchecks nested duplicate-size folders.
- **Built-in Force Replace Drawer & Retry Guard**: wipe & force-overwrite specific sites (e.g. fixed CNS coordinates) to both local DB and Turso in 1 click, plus 1-click **Retry Turso Push** if a network error occurs after local DB commit.

## v1.4.2 (29/11/2026)
- Lossless Coverage DB (`coverage_a1.db` v2, ~27x smaller than CSV, 4KB pages Turso-ready): streaming 1-file-at-a-time CSV ingestion with OneDrive Free up space, Smart Combine (prefer new + fill clipped corners), Coverage Health Audit (.xlsx), and Turso Cloud sync scripts (`turso_sync.py`, `daily_covdb_sync.ps1`).
- Added **Force Update (wipe all old)** mode (`CovDbMode::ForceReplace`, CLI `--force-update` / `--mode force`, and Turso `delta --force-latest`) to cleanly replace corrupted CNS site/cell exports across all periods while keeping split CSVs in the same batch intact.

## v1.4.1 (23/11/2026)
- General update.

## v1.4.0 (22/11/2026)
- General update.

## v1.3.9 (21/11/2026)
- General update.

## v1.3.8 (21/11/2026)
- General update.

## v1.3.7 (21/11/2026)
- cg fat

## v1.3.6 (21/11/2026)
- add pakh & a1 module

## v1.3.5 (06/11/2026)
- General update.

## v1.3.4 (04/11/2026)
- General update.

## v1.3.3 (04/11/2026)
- General update.

## v1.3.2 (04/11/2026)
- General update.

## v1.3.1 (02/11/2026)
- General update.

## v1.3.0 (30/10/2026)
- General update.

## v1.2.9 (29/10/2026)
- General update.

## v1.2.8 (28/10/2026)
- update trace

## v1.2.7 (27/10/2026)
- General update.

## v1.2.6 (27/10/2026)
- General update.

## v1.2.5 (27/10/2026)
- tool optimize size with library window defaul

## v1.2.4 (24/10/2026)
- General update.

## v1.2.3 (23/10/2026)
- General update.

## v1.2.2 (23/10/2026)
- General update.

## v1.2.1 (23/10/2026)
- new

## v1.2.0 (19/10/2026)
- update rule

## v1.1.10 (16/10/2026)
- UPDATE BL

## v1.1.9 (15/10/2026)
- add baseline

## v1.1.8 (13/10/2026)
- add prach distance 3G

## v1.1.7 (08/10/2026)
- update rule kpi

## v1.1.6 (07/10/2026)
- add menu KPI

## v1.1.5 (30/09/2026)
- update something

## v1.1.4 (28/09/2026)
- update about

## v1.1.3 (28/09/2026)
- update hint command

## v1.1.2 (25/09/2026)
- update new 1

## v1.1.1 (25/09/2026)
- update 2

## v1.1.0 (25/09/2026)
- update rule color ecli

## v1.0.9 (22/09/2026)
- fix ecli new

## v1.0.8 (22/09/2026)
- optimize ecli

## v1.0.7 (17/09/2026)
- addnew

## v1.0.6 (17/09/2026)
- optimize tab ECLI - enm command line

## v1.0.5 (17/09/2026)
- add ecli - enm command line

## v1.0.4 (26/08/2026)
- update rule parse cmedit nexops

## v1.0.3 (20/08/2026)
- update layer themes

## v1.0.2 (20/08/2026)
- fix themes

## v1.0.1 (20/08/2026)
- themes update

## v1.0.0 (19/08/2026)
- renew1

## v0.3.9 (19/08/2026)
- fix icon

## v0.3.8 (19/08/2026)
- fix for cmedit log

## v0.3.7 (19/08/2026)
- update check license

## v0.3.6 (18/08/2026)
- fix mobile

## v0.3.5 (18/08/2026)
- fix admin

## v0.3.4 (18/08/2026)
- change logo

## v0.3.3 (18/08/2026)
- new header

## v0.3.2 (18/08/2026)
- General update.

## v0.3.1 (18/08/2026)
- Change form

## v0.3.0 (18/08/2026)
- Auto-update: About -> Check for updates -> download the new build, verify SHA-256, self-replace and restart.
- License is encrypted per machine and re-verified with the server when online.
- Added website and releases links in the About tab.

## v0.2.0
- Renamed column Operator -> Company; split contact info (name, email, country, company) into separate fields.
- Improved legacy data handling and user notification emails.
