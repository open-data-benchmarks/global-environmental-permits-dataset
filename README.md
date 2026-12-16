# Global Project-Level Environmental Permits & EIA Decisions Dataset (222K+ Projects)

> 222,546 project-level environmental impact assessments (EIA) and permit decisions across 18 countries/regions — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-222,566-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`222,566` total rows, `10.8 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/global-environmental-permits-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `global_environmental_permits_dataset.parquet` | 222,566 | 10.76 MB | [Download Parquet](https://github.com/open-data-benchmarks/global-environmental-permits-da |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `global_environmental_permits_dataset.parquet` | 222,566 | 10.76 MB | country, record_kind, source_id, project_name, proponent |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/global-environmental-permits-dataset/releases/download/v2026.12/global_environmental_permits_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("global_environmental_permits_dataset.parquet")
```

## Schema Preview (`global_environmental_permits_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `country` | `VARCHAR` |
| `record_kind` | `VARCHAR` |
| `source_id` | `VARCHAR` |
| `project_name` | `VARCHAR` |
| `proponent` | `VARCHAR` |
| `sector` | `VARCHAR` |
| `status` | `VARCHAR` |
| `submitted_on` | `VARCHAR` |
| `decided_on` | `VARCHAR` |
| `expires_on` | `VARCHAR` |
| `admin_area` | `VARCHAR` |
| `latitude` | `VARCHAR` |
| `longitude` | `VARCHAR` |
| `investment_million_usd` | `VARCHAR` |
| `source_url` | `VARCHAR` |
| `source_name` | `VARCHAR` |
| `source` | `VARCHAR` |
| `url` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-envperm-d&utm_source=github&utm_medium=dataset&utm_campaign=global-environmental-permits-dataset) for structured `googlemaps` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/environmental-permit-decisions and original public open records) and enriched with reproducible refresh tooling._
