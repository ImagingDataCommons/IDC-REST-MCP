# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) with one house rule: the
**MAJOR version is pinned to the served URL prefix** — `/v3` ↔ `3.y.z`. A breaking change to the
REST or MCP contract means a new prefix (`/v4`) and a new major (`4.0.0`), never a silent break
under `/v3`. See [CONTRIBUTING.md](CONTRIBUTING.md#versioning) for the full policy.

Entries describe **user-visible** change — endpoints, MCP tools, response shapes, configuration.
Refactors, CI, and formatting land in the git history, not here.

## [Unreleased]

## [3.0.0b9] — 2026-12-17

Beta iteration: serves the IDC **v26** data release. No REST or MCP contract changes.

### Changed

- **Serving IDC v26** (`idc-index` 0.14.0 / `idc-index-data` 26.0.0, previously v25): 182
  collections, 28 analysis results, 1,116,808 series, 102.5 TB. New are the collections
  `alchemist_alch`, `ccg_cupp` and `exact` and the analysis results `cptac_cmb_ct_seg` and
  `vhp_wholebody_volumes`; the 429 `breast_diagnosis` series dropped in 25.1.1 return as new
  series. `GET /v3/version` and `get_idc_version` report `v26`, and `get_release_changes` defaults
  to v26. Table and column schemas are unchanged.

## [3.0.0b8] — 2026-12-11

Beta iteration: picks up `idc-index-data` 25.1.1, which rebuilds the IDC v25 index tables from
corrected source metadata, so counts, licences and some series metadata change (see below). Still
IDC v25, with no REST or MCP contract changes.

### Changed

- **`idc-index` 0.13.7 / `idc-index-data` 25.1.1** (still IDC v25): the index tables are rebuilt
  from source metadata that IDC corrected after 25.0.5. Responses change accordingly:
  - `breast_diagnosis` drops 429 of its 523 series (88 → 50 patients, about 61 GB), so `index`
    has 1,043,762 series, down from 1,044,191, and the archive totals about 99.88 TB. The series
    are not in `prior_versions_index`, so `get_release_changes` does not list them as removed.
  - `phantom_fda` series (4,433) are licensed CC BY 4.0, not CC BY-NC 3.0, which changes
    `licenses` / `get_licenses` for any cohort that includes them.
  - `BodyPartExamined` is normalized (`BREAST`, `LOWERLIMB`, `PELVIS`), mostly in `cbis_ddsm`,
    `qin_sarcoma` and `eay131`, and `SOPClassUID` is corrected, mostly in
    `b_mode_and_ceus_liver`. `ct_index`, `mr_index`, `pt_index`, `contrast_index` and
    `volume_geometry_index` follow the same corrections.
  - In `cbis_ddsm`, 1,745 two-instance ROI series report a different `SeriesDescription`
    (`ROI mask images` ↔ `cropped images`), `StudyDate` or `PatientID` than before. Each of these
    series holds a mask and a cropped image whose DICOM headers disagree on those attributes, and
    the index reports one instance's value. The new value is not more correct than the old one, so
    don't use `SeriesDescription` to tell masks from crops in this collection.
  - `collections_index` corrects `cancer_types` / `species` for the phantom collections
    (`Not Applicable`, `Physical Phantom`) and `updated` dates. In `sources`, the `catch`
    citation adds three authors (Wilm, Aubreville, Bridge), every analysis-result source now
    carries `provenance` (92 had none in 25.0.5), and a duplicated "TCIA" is dropped from 4
    source titles. No source DOI changes, so `get_citations` / `GET /v3/citations` return the
    same citations as before.
  - Provenance is updated in `analysis_results_index` as well: 16 of the 26 analysis results
    change `provenance`, either `dicom_conversion_by` (`NOT_DOCUMENTED` → `NOT_APPLICABLE`) or a
    corrected `source_data_provider`.

  `GET /v3/version` and `get_idc_version` report `idc_index_data_version` `25.1.1`. Table and
  column schemas are unchanged.
- The MCP server instructions, the `idc://guide` resource and the `get_cohort_urls` description
  now say that downloading from IDC buckets is free (no egress fees), and that checking a cohort's
  size first is about transfer time and disk space, not cost. Agents had read "warn before any
  download" as a cost warning.

## [3.0.0b7] — 2026-10-19

Beta iteration: adds release history (`get_release_changes`), cohort filters that exclude or
isolate analysis results, and bound `params` for SQL, and picks up `idc-index-data` 25.0.5. Still
IDC v25. REST and MCP changes are additive, but SQL that tested a missing value with `= ''` must
now test `IS NULL`.

### Added

- `POST /v3/sql` and the MCP `run_sql` tool take `params`, bound to `?` placeholders in the
  statement through DuckDB's prepared-statement mechanism. A caller no longer has to quote or
  escape a value it did not author — an identifier taken from a URL, a name a user typed — and
  such a value can no longer change the shape of the query.
- Cohort filters take `analysis_results`: `include` (default), `exclude` (original data only)
  or `only` (analysis results only), as in idc-index's `download_from_selection`. It applies to
  `cohort/counts`, `cohort/manifest`, `cohort/manifest.txt`, `citations`, `licenses` and the
  matching MCP tools, and is echoed in `filters_applied`. A collection filter returns that
  collection's analysis results too, and until now there was no way to drop them short of SQL
  ([#43](https://github.com/ImagingDataCommons/IDC-REST-MCP/issues/43)).
- The cohort download payload includes `idc download <analysis_result_id>` when the filter is only
  `analysis_result_id` values, as it already did for `collection_id`.
- `get_attribute_values` / `GET /v3/attributes/{attribute}/values` return `null_count`, the
  number of series with no value, which `values` does not list.
- `GET /v3/releases/changes?version=N` and the MCP tool `get_release_changes(version)` describe
  what changed in IDC release N (`24` or `v24`; default the served release) against N-1: series
  added, revised and removed with TB and patients affected, new, updated and removed collections,
  and analysis results with changed series. Any past release is covered, computed from the served
  release's tables; v1 and v2 carry a `warnings` entry, since v1 is only partly recorded
  ([#40](https://github.com/ImagingDataCommons/IDC-REST-MCP/issues/40)).
- MCP prompt `whats_new` (optional `version`) asks for a summary of a release.
- `GET /v3/tables` / `list_tables` give each table a few `notable_columns`, such as
  `series_init_idc_version` on `index`.

### Changed

- **`idc-index` 0.13.4 / `idc-index-data` 25.0.5** (still IDC v25): a missing value in
  `index.PatientAge`, `index.SeriesDescription`, `pt_index.SeriesType`,
  `collections_index.supporting_data` or `clinical_index.column_label` is now NULL, never an empty
  string, so SQL that tested `= ''` must test `IS NULL`. `volume_geometry_index` adds
  `origin_patient`, `ImageOrientationPatient` and `slice_spacing_mm`. `GET /v3/version` and
  `get_idc_version` report `idc_index_data_version` `25.0.5`; collection, series, and size totals
  are unchanged. `prior_versions_index` now has a table description and column descriptions,
  which say it is not a record of what is new: a row also ends when a version only moved storage
  bucket.

### Fixed

- `get_table_schema` and `list_attributes` describe 19 columns that had no description, among
  them `SeriesInstanceUID` in `index`, `sm_index` and `ann_index`, and `Rows`/`Columns` in
  `ct_index`, `mr_index` and `pt_index`. `analysis_result_id` is described as NULL for original
  data rather than as "not empty", and `seg_index.segmented_SeriesInstanceUID` says when it is
  NULL.

## [3.0.0b6] — 2026-10-15

Beta iteration: picks up the `idc-index-data` 25.0.1 patch, so `seg_index` covers Label Map
Segmentation series. Still IDC v25; no REST or MCP contract changes.

### Fixed

- **`idc-index` 0.13.1 / `idc-index-data` 25.0.1** (still IDC v25): `seg_index` now includes
  Label Map Segmentation series, which 25.0.0 omitted — 193,283 rows, up from 193,154. SQL that
  joins `seg_index` to find segmented anatomy no longer misses them. `GET /v3/version` and
  `get_idc_version` report `idc_index_data_version` `25.0.1`; collection, series, and size
  totals are unchanged.

## [3.0.0b5] — 2026-10-07

Beta iteration: serves the IDC **v25** data release, and makes struct columns
self-describing so SQL callers no longer have to guess their fields. No REST or MCP
contract changes.

### Changed

- **Serving IDC v25** (`idc-index` 0.13.0 / `idc-index-data` 25.0.0, previously v24): 179
  collections, 26 analysis results, 1,044,191 series, 99.9 TB. `GET /v3/version` and the MCP
  `get_idc_version` now report `v25`. The release adds a `provenance` column to
  `analysis_results_index` — a struct naming who contributed the data to IDC, who provided the
  source material, who performed de-identification, and who produced the DICOM representation —
  and drops `gcs_bucket_1` from `prior_versions_index`.

### Fixed

- `get_table_schema` / `GET /v3/tables/{table}` now describe struct (`RECORD`) columns by their
  full field list — `analysis_results_index.provenance` and the nested
  `collections_index.sources` — instead of a bare `RECORD` that named no field a caller could
  select. Writing `SELECT provenance.data_contributor` in `run_sql` no longer requires guessing
  the field names.

- Range filters now validate their bounds instead of failing or silently matching nothing:
  numeric attributes require a number (previously an internal error), and `StudyDate` /
  `SeriesDate` require a real date as `"YYYY-MM-DD"` (`"YYYYMMDD"` is normalized). Invalid
  bounds return a 400 `invalid_query` / MCP tool error naming the field.

## [3.0.0b4] — 2026-10-01

Security-maintenance release; no API or MCP contract changes.

### Security

- Dependency updates for known vulnerabilities: PyJWT 2.13.0 → 2.15.1 (CVE-2026-102274) and
  urllib3 2.7.0 → 2.8.0 (CVE-2026-97687, CVE-2026-97688, CVE-2026-97689). Also refreshed: MCP SDK
  1.29 → 1.30, anyio 4.14.2, pydantic 2.13.5, pyarrow 25.0.1.

## [3.0.0b3] — 2026-08-10

Beta iteration: one shape for every cohort filter, and no request that silently answers with the
whole archive instead of your cohort (both beta contract changes).

### Changed

- **Breaking (beta): `POST /v3/cohort/counts` and `POST /v3/licenses` now take the filter under
  `filters`**, like every other filter endpoint: `{"filters": {"terms": …}}`. The old bare body
  (`{"terms": …}`) returns `422` naming the fix. The shapes used to differ per endpoint, which is
  what made the bug below possible.
- **Breaking (beta): the series-enumerating surfaces require at least one filter predicate** —
  `POST /v3/cohort/manifest`, `POST /v3/cohort/manifest.txt`, and the MCP `build_cohort` /
  `get_cohort_urls`. Unfiltered they returned a download payload for the whole archive; they now
  return `400`. The aggregate surfaces (`cohort/counts`, `licenses`) still answer an unfiltered
  filter, with a warning.

### Added

- Responses built from a cohort filter now carry `filters_applied` (the predicates that reached
  SQL) and `warnings` (predicates dropped, whether nothing was filtered, and — when a cohort
  matches nothing only because of letter case — the casing that does exist): `POST /v3/cohort/counts`,
  `POST /v3/licenses`, `POST /v3/citations`, the `counts` object in `POST /v3/cohort/manifest`,
  and the MCP `build_cohort` / `get_licenses` / `get_citations` results.
- A "Limits" section in the user guide: the per-request caps (SQL timeout and row ceiling,
  manifest cap, page size, memory) and the fact that there is no per-caller rate limit or `429`.

### Fixed

- A mis-shaped filter body no longer returns all of IDC at HTTP 200. Unrecognized keys in a
  filter body (`{"term": …}`, a range bound misspelled `{"min": …}`) and malformed MCP filter
  arguments are now errors rather than silently dropped predicates.
- `POST /v3/citations` / `get_citations` resolve DOIs in batches via DataCite instead of one
  request each — a cohort spanning every DOI in IDC took 237 serial round-trips, now 5. Any DOI
  the batch doesn't cover still falls back to a per-DOI resolve, so citations stay complete.
- The `/v3/viewer-url` OpenAPI examples (the values Swagger UI's "Try it out" pre-fills) used a StudyInstanceUID and SeriesInstanceUID that are not present in IDC, so running the example returned a `not_found` error instead of a viewer link. Both now use resolvable UIDs.

## [3.0.0b2] — 2026-07-14

Beta iteration: drops the local-download surface (a beta contract change) and fixes
`source=gcs` manifests.

### Removed

- **The local-download surface: `POST /v3/download` (REST) and the `download_cohort` MCP tool**
  (beta contract change). Both only worked when the server ran on the caller's own machine and
  errored everywhere else — on the hosted deployment (the common case) the tool's mere presence
  misled agents into calling it. Downloading through the server is also never the right path:
  every IDC bucket is public, so direct S3/GCS transfer is strictly more efficient. Retrieval is
  now manifests/URLs only on every surface — use `get_cohort_urls` / `POST /v3/cohort/manifest.txt`
  or the ready-to-run `idc` CLI commands in the `build_cohort` response. The
  `IDC_API_ENABLE_LOCAL_DOWNLOAD` config variable is gone with it.

### Fixed

- `get_cohort_urls` / `POST /v3/cohort/manifest.txt` with `source=gcs` now return `s3://` URLs
  (GCS's S3-compatible endpoint) instead of `gs://` URLs. This matches how `idc-index` itself
  reaches GCS, and fixes a real breakage: `idc download-from-manifest` only recognizes `s3://`
  lines in a manifest file, so a saved `gs://` manifest silently downloaded nothing.

## [3.0.0b1] — 2026-07-13

First public release of the v3 API: a rewrite that replaces the v1/v2 service with a single
backend-agnostic core behind two thin adapters (REST + MCP), served from the `idc-index` Parquet
index queried locally with DuckDB.

**This is a beta.** The `/v3` contract may still change in response to feedback before `3.0.0`.
Pin to an exact version if you need stability. Legacy v1/v2 endpoints are unaffected — they are
served by a different backend and v3 lives only under `/v3/*`.

### Added

- **REST API**, entirely under the `/v3` prefix: discovery (`/v3/version`, `/v3/stats`,
  `/v3/collections`, `/v3/analysis_results`, `/v3/attributes`, `/v3/tables`), cohort building,
  retrieval (manifests / cohort URLs, viewer URLs), citations and licenses, guarded SQL, and
  `/v3/health`. Interactive docs at `/v3/docs`; the bare domain redirects there.
- **MCP server** over stdio (local) and streamable-http (hosted at `/mcp`), exposing the same
  capabilities as tools — `list_collections`, `get_collection`, `list_attributes`,
  `get_attribute_values`, `build_cohort`, `get_cohort_urls`, `download_cohort`, `get_viewer_url`,
  `run_sql`, `get_citations`, `get_licenses`, and the clinical/table introspection tools — plus
  an `idc://guide` resource describing the data model and workflow.
- **Guarded SQL** (`POST /v3/sql`, `run_sql`): read-only DuckDB with external access and
  extension loading disabled, single-statement enforcement, a server row cap, and a timeout.
  See [SECURITY.md](SECURITY.md).
- **Specialized indices** joinable to `index` on `SeriesInstanceUID` (`seg_index`, `ann_index`,
  `ct_index`, `mr_index`, `pt_index`, `sm_index`, …) and per-collection **clinical tables** under
  a `clinical` schema, both fetched from `idc-index` releases at build time.
- **Software version reporting**, distinct from the IDC *data* version: `/v3/version` returns
  `api_version` (and `build`, when a deploy stamps `IDC_API_BUILD`); the same string appears in
  the OpenAPI `info.version` and the MCP `initialize` handshake (`serverInfo.version`).
- **Structured audit logging** — one JSON line per REST request and MCP tool call.
  `IDC_API_SQL_LOG_MODE` selects how the guarded SQL query is rendered (`snippet` or `hash`).
- **HSTS**: every REST and hosted-MCP response carries a `Strict-Transport-Security` header
  (NCI security policy). Max-age is configurable via `IDC_API_HSTS_MAX_AGE` — default one year;
  dev/test deploys use 3600.

[Unreleased]: https://github.com/ImagingDataCommons/IDC-REST-MCP/compare/v3.0.0b9...HEAD
[3.0.0b9]: https://github.com/ImagingDataCommons/IDC-REST-MCP/compare/v3.0.0b8...v3.0.0b9
[3.0.0b8]: https://github.com/ImagingDataCommons/IDC-REST-MCP/compare/v3.0.0b7...v3.0.0b8
[3.0.0b7]: https://github.com/ImagingDataCommons/IDC-REST-MCP/compare/v3.0.0b6...v3.0.0b7
[3.0.0b6]: https://github.com/ImagingDataCommons/IDC-REST-MCP/compare/v3.0.0b5...v3.0.0b6
[3.0.0b5]: https://github.com/ImagingDataCommons/IDC-REST-MCP/compare/v3.0.0b4...v3.0.0b5
[3.0.0b4]: https://github.com/ImagingDataCommons/IDC-REST-MCP/compare/v3.0.0b3...v3.0.0b4
[3.0.0b3]: https://github.com/ImagingDataCommons/IDC-REST-MCP/compare/v3.0.0b2...v3.0.0b3
[3.0.0b2]: https://github.com/ImagingDataCommons/IDC-REST-MCP/compare/v3.0.0b1...v3.0.0b2
[3.0.0b1]: https://github.com/ImagingDataCommons/IDC-REST-MCP/releases/tag/v3.0.0b1
