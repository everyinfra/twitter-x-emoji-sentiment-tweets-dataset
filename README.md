# Twitter / X Public Tweets with Emoji Annotations Dataset

> Public English tweets paired with emoji labels for social-media sentiment and emotion classification — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-218,093-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`218,093` total rows, `10.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/twitter-x-emoji-sentiment-tweets-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `backhand_index_pointing_right.parquet` | 20,332 | 1.54 MB | [Download Parquet](https://github.com/everyinfra/twitter-x-emoji-sentiment-tweets-dataset/ |
| `check_mark_button.parquet` | 20,170 | 1.34 MB | [Download Parquet](https://github.com/everyinfra/twitter-x-emoji-sentiment-tweets-dataset/ |
| `check_mark.parquet` | 51,376 | 1.28 MB | [Download Parquet](https://github.com/everyinfra/twitter-x-emoji-sentiment-tweets-dataset/ |
| `egg.parquet` | 19,961 | 1.17 MB | [Download Parquet](https://github.com/everyinfra/twitter-x-emoji-sentiment-tweets-dataset/ |
| `pile_of_poo.parquet` | 20,092 | 1.28 MB | [Download Parquet](https://github.com/everyinfra/twitter-x-emoji-sentiment-tweets-dataset/ |
| `party_popper.parquet` | 37,516 | 1.06 MB | [Download Parquet](https://github.com/everyinfra/twitter-x-emoji-sentiment-tweets-dataset/ |
| `middle_finger.parquet` | 28,632 | 1.18 MB | [Download Parquet](https://github.com/everyinfra/twitter-x-emoji-sentiment-tweets-dataset/ |
| `partying_face.parquet` | 20,014 | 1.10 MB | [Download Parquet](https://github.com/everyinfra/twitter-x-emoji-sentiment-tweets-dataset/ |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `backhand_index_pointing_right.parquet` | 20,332 | 1.54 MB | Text, column1, column2 |
| `check_mark_button.parquet` | 20,170 | 1.34 MB | Text, column1, column2 |
| `check_mark.parquet` | 51,376 | 1.28 MB | Text, column1, column2, column3, column4 |
| `egg.parquet` | 19,961 | 1.17 MB | Text, column1, column2 |
| `pile_of_poo.parquet` | 20,092 | 1.28 MB | Text, column1, column2, column3, column4 |
| `party_popper.parquet` | 37,516 | 1.06 MB | Text, column1, column2, column3, column4 |
| `middle_finger.parquet` | 28,632 | 1.18 MB | Text, column01, column02, column03, column04 |
| `partying_face.parquet` | 20,014 | 1.10 MB | Text, column1, column2, column3, column4 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/twitter-x-emoji-sentiment-tweets-dataset/releases/download/v2026.12/backhand_index_pointing_right.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("backhand_index_pointing_right.parquet")
```

## Schema Preview (`backhand_index_pointing_right.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Text` | `VARCHAR` |
| `column1` | `VARCHAR` |
| `column2` | `VARCHAR` |

## Weekly Rolling Snapshots & Live API Extension

We refresh this repository on a recurring schedule via GitHub Actions. If your pipeline needs real-time or custom-filtered records beyond the static release, run `scripts/fetch_latest.py` with an [EveryInfra API key](https://everyinfra.com/?ref=g3-gh-twemoj-c&utm_source=github&utm_medium=dataset&utm_campaign=twitter-x-emoji-sentiment-tweets-dataset) (Pull live X (Twitter) posts, replies, profiles, and search trends via EveryInfra API.).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset ericwang1011/tweets-with-emoji and original public platform records) and enriched with reproducible refresh tooling._
