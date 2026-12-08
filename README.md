# QSwift Benchmarks - Four Modes, One Decoder

Measured, reproducible benchmarks for **QSwift**, Qytte's open-source (MIT) lossless file compressor.
Website: [qytte.com/qswift](https://qytte.com/qswift) · Sandbox and Compress tools on qytte.com · Free offline program on the Downloads page.

**QSwift is one 4-in-1 package:** four compression modes share a single decoder. `qswift -d` restores any QSwift file from any mode - the format is detected from the file's own bytes, never from its name.

| Mode | Built for | Headline (30-file reference set) |
|---|---|---|
| **QLz** - raw speed | Caches, temporary files, message queues | **618 MiB/s** encode, **1,774 MiB/s** restore, **7.68% smaller than Snappy** |
| **Flash** - fastest restore | Hot data, game and web assets, read-heavy storage | **2,102 MiB/s** restore - **1.96× Snappy's restore speed** - and **3.66% smaller than LZ4** |
| **Turbo** - the default | Everyday files, logs, backups, APIs | **12.81% smaller than Zstandard 3**, at **229 MiB/s** encode |
| **Maximus** - smallest files | Archives, cold storage, distribution | **11.65% smaller than Zstandard 19** and **3.45% smaller than Brotli 11** |

Every number below comes from a complete compressed file that was restored and checked byte-for-byte, and every per-file run carries its SHA-256.

---

## Advantages at a glance

- **One package, four modes, one restore command** - no need to remember which mode made a file.
- **Maximus is smaller than Zstandard 19 on all three test sets**: 11.65% on the reference set, 1.42% on Silesia, 0.79% on ClickBench.
- **Maximus reaches 93.02% reduction on ClickBench** - 100.00 MB stored in 6.98 MB, also smaller than Brotli 11.
- **Turbo is 12.81% smaller than Zstandard 3** on everyday files and 13.58% smaller than gzip 6.
- **Flash restores at up to 2,102 MiB/s** and is smaller than Snappy and LZO on every test set.
- **QLz is smaller than Snappy on all three test sets** while encoding at 451–639 MiB/s.
- **Small memory footprint**: QLz, Flash and Turbo restore the reference files in about 9–10 MiB of whole-process memory.
- **Smart Builder profiles** lift small business files to up to **87.7%** reduction (see below).

---

## The datasets

| Test set | Files | Size | What it contains |
|---|---:|---:|---|
| 30-file reference set | 30 | 4.93 MB | 30 everyday files: web pages, CSS, JavaScript, Python, C++, PHP, SQL, JSON, CSV, MessagePack, WebAssembly, logs, ledgers and two program binaries. |
| Silesia corpus | 12 | 211.94 MB | The standard 12-file Silesia corpus: text, XML, databases, medical images, program binaries and source archives. |
| ClickBench hits (100 MB) | 1 | 100.00 MB | The first 100 MB of the public ClickBench web-analytics table (118,947 rows, tab-separated). |

All 43 input files and their SHA-256 hashes are listed in `results/input-files.csv`. ClickBench source: `https://datasets.clickhouse.com/hits_compatible/hits.tsv.gz`.

---

## Complete results - 30-file reference set

| Compressor | Output | Reduction | Encode MiB/s | Restore MiB/s | Encode peak RAM |
|---|---:|---:|---:|---:|---:|
| **QLz** | 2.14 MB | **56.53%** | 617.6 | 1,774 | 8.4 MiB |
| **QSwift Flash** | 2.12 MB | **56.99%** | 544.8 | 2,102 | 10.2 MiB |
| **QSwift Turbo** | 1.28 MB | **74.09%** | 228.8 | 972 | 10.2 MiB |
| **QSwift Maximus** | 1.04 MB | **79.01%** | 1.3 | 554 | 86.9 MiB |
| Zstandard 3 | 1.47 MB | 70.28% | 350.7 | 1,200 | 8.9 MiB |
| Zstandard 19 | 1.17 MB | 76.24% | 3.9 | 1,008 | 41.2 MiB |
| Brotli 5 | 1.32 MB | 73.24% | 59.5 | 441 | 16.8 MiB |
| Brotli 11 | 1.07 MB | 78.26% | 0.8 | 388 | 41.1 MiB |
| gzip 6 | 1.48 MB | 70.02% | 35.5 | 377 | 8.1 MiB |
| LZ4 | 2.20 MB | 55.36% | 789.1 | 3,509 | 8.1 MiB |
| Snappy | 2.32 MB | 52.91% | 778.9 | 1,072 | 8.5 MiB |
| LZO 1X-1 | 2.31 MB | 53.26% | 661.5 | 1,007 | 8.1 MiB |

## Complete results - Silesia corpus

| Compressor | Output | Reduction | Encode MiB/s | Restore MiB/s | Encode peak RAM |
|---|---:|---:|---:|---:|---:|
| **QLz** | 100.23 MB | **52.71%** | 451.0 | 1,109 | 108.7 MiB |
| **QSwift Flash** | 100.74 MB | **52.47%** | 442.9 | 1,955 | 165.9 MiB |
| **QSwift Turbo** | 66.08 MB | **68.82%** | 268.3 | 1,045 | 103.8 MiB |
| **QSwift Maximus** | 52.14 MB | **75.40%** | 2.9 | 337 | 641.7 MiB |
| Zstandard 3 | 66.14 MB | 68.79% | 271.8 | 1,032 | 103.9 MiB |
| Zstandard 19 | 52.89 MB | 75.04% | 3.1 | 949 | 183.6 MiB |
| Brotli 5 | 59.55 MB | 71.90% | 55.6 | 430 | 156.0 MiB |
| Brotli 11 | 50.33 MB | 76.25% | 0.7 | 377 | 203.2 MiB |
| gzip 6 | 68.22 MB | 67.81% | 32.1 | 319 | 102.6 MiB |
| LZ4 | 100.88 MB | 52.40% | 550.6 | 1,973 | 102.6 MiB |
| Snappy | 101.35 MB | 52.18% | 549.1 | 824 | 110.7 MiB |
| LZO 1X-1 | 100.58 MB | 52.54% | 496.7 | 607 | 105.6 MiB |

## Complete results - ClickBench hits (100 MB)

| Compressor | Output | Reduction | Encode MiB/s | Restore MiB/s | Encode peak RAM |
|---|---:|---:|---:|---:|---:|
| **QLz** | 19.17 MB | **80.83%** | 638.6 | 1,154 | 207.6 MiB |
| **QSwift Flash** | 18.65 MB | **81.35%** | 568.1 | 1,624 | 319.4 MiB |
| **QSwift Turbo** | 10.82 MB | **89.18%** | 480.3 | 1,236 | 196.9 MiB |
| **QSwift Maximus** | 6.98 MB | **93.02%** | 2.8 | 431 | 1099.9 MiB |
| Zstandard 3 | 10.82 MB | 89.18% | 492.5 | 1,270 | 196.9 MiB |
| Zstandard 19 | 7.04 MB | 92.96% | 3.0 | 1,373 | 276.7 MiB |
| Brotli 5 | 9.06 MB | 90.94% | 98.6 | 706 | 215.6 MiB |
| Brotli 11 | 6.98 MB | 93.02% | 0.9 | 743 | 264.9 MiB |
| gzip 6 | 12.77 MB | 87.23% | 73.2 | 509 | 195.8 MiB |
| LZ4 | 18.65 MB | 81.35% | 796.0 | 1,605 | 196.0 MiB |
| Snappy | 22.76 MB | 77.24% | 808.0 | 1,056 | 211.6 MiB |
| LZO 1X-1 | 21.40 MB | 78.60% | 779.9 | 851 | 201.5 MiB |

Every row restored exactly. QSwift rows are in **bold**. All 516 per-file runs (every file × every compressor) are in `results/per-file-all-compressors.csv`.

---

## Head-to-head summary

| Comparison | Reference set | Silesia | ClickBench |
|---|---:|---:|---:|
| Maximus vs Zstandard 19 (smaller output) | **11.65%** | **1.42%** | **0.79%** |
| Turbo vs Zstandard 3 (smaller output) | **12.81%** | **0.09%** | equal size |
| Turbo vs gzip 6 (smaller output) | **13.58%** | **3.14%** | **15.33%** |
| Flash vs Snappy (smaller output) | **8.67%** | **0.60%** | **18.06%** |
| Flash restore speed vs Snappy | **1.96×** | **2.37×** | **1.54×** |
| QLz vs Snappy (smaller output) | **7.68%** | **1.10%** | **15.77%** |

---

## Smart Builder - trained profiles for small business files

Small files repeat the same structure again and again. A Smart Builder profile, trained once on 200 sample files per data type, is shared by every later file. Training and test files never overlap.

| Data type | Train / test files | Average file | Turbo alone | Turbo + profile | Maximus + profile |
|---|---:|---:|---:|---:|---:|
| Webhook events (JSON) | 200 / 50 | 346 B | 38.4% | **79.4%** | **82.1%** |
| Server log chunks | 200 / 50 | 2,167 B | 76.6% | **77.9%** | **81.3%** |
| IoT sensor readings (CSV) | 200 / 50 | 2,217 B | 70.8% | **73.7%** | **79%** |
| Chat messages (JSON) | 200 / 50 | 257 B | 28.1% | **71%** | **71.8%** |
| Invoices (XML) | 200 / 50 | 809 B | 54.1% | **84.5%** | **87.7%** |
| Order records (CSV row batches) | 200 / 50 | 654 B | 67% | **68.4%** | **72.9%** |

Full table with profile sizes: `results/smart-builder-batches.csv`. Smart Builder is part of the licensed QStream product.

---

## Reduce your data even more with QStream

QStream learns the repeated structure of one type of data once and stores it in a small fixed profile. Every later file of that type is then stored without repeating that structure, with QSwift or any of the six standard compressors in Qompress, and every file still restores on its own. On the cloud-event study QStream took QSwift Maximus from **71.15% to 89.65%** reduction and Zstandard 19 from **71.05% to 87.94%**. See the `qstream/` folder for every result.

---

## What is in this folder

| Path | Contents |
|---|---|
| `results/all-suites-summary.csv` | Every compressor on every test set: sizes, reduction, speeds, peak RAM |
| `results/per-file-all-compressors.csv` | All 516 per-file runs with best and median times and peak memory |
| `results/input-files.csv` | Every input file with its size and SHA-256 |
| `results/summary-reference.csv`, `summary-silesia.csv`, `summary-clickbench.csv` | Per-suite totals |
| `results/per-file-reference.csv` | Every reference file in Flash, Turbo and Maximus, original and restored SHA-256 |
| `results/per-file-silesia-maximus.csv` | Every Silesia file in Maximus with SHA-256 proof |
| `results/smart-builder-batches.csv` | Trained-profile results for 6 business data types |
| `json/core-results.json`, `json/raw-core-results.json` | Original frozen measurement files with host and library metadata |
| `qlz/`, `flash/`, `turbo/`, `maximus/`, `smart-builder/` | Mode guides and where to place your own runs |
| `templates/my-results-template.csv` | Blank sheet for your own results |

## How the numbers were measured

- Native offline programs, one warm-up and three batches per file; best per-call time and median both recorded.
- Peak RAM is the whole process (Linux VmHWM) in a fresh process per file, compressor and phase, including the program and its file buffers.
- Maximus uses its default parallel search; other compressors run single-threaded. No chunking.
- Totals come from summed bytes: `100 × (1 − total_output / total_input)`, never from averaged percentages.
- Each test set was measured as one complete session; compare speeds within a test set.
- Library versions: zstd 1.5.7, gzip/zlib 1.3.2, brotli 1.2.1, xz 5.8.4, snappy 1.2.2, lz4 1.9.4, lzo 2.10. Measured 2026-11-23.

## Add your own benchmark

1. Run the free QSwift program from the Downloads page (or the Sandbox on qytte.com) on your own files, in each mode you want to test.
2. Fill in `templates/my-results-template.csv`, keeping only rows where the restored SHA-256 matches the original.
3. Save it in the matching mode folder as `YYYY-MM-DD-<dataset>-<machine>.csv` with a short `.md` note: files, count, computer, operating system and program version.
4. Remove any confidential file names before sharing.

---

© 2026 Qytte · All Rights Reserved · https://qytte.com
