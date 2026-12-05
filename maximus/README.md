# QSwift Maximus — smallest files

Archives, cold storage and software distribution. Maximus is one of the four modes in the QSwift 4-in-1 package; every mode restores through the same `qswift -d` command.

| Test set | Output | Reduction | Encode MiB/s | Restore MiB/s |
|---|---:|---:|---:|---:|
| 30-file reference set | 1.04 MB | **79.01%** | 1.3 | 554 |
| Silesia corpus | 52.14 MB | **75.40%** | 2.9 | 337 |
| ClickBench hits (100 MB) | 6.98 MB | **93.02%** | 2.8 | 431 |

Run it: `qswift -e input -o input.qsw --mode maximus` and restore with `qswift -d input.qsw -o restored`.
Full comparisons are in the main [QSwift README](../README.md) and `../results/`.

## Add your own Maximus results

Save a CSV from `../templates/my-results-template.csv` here as `YYYY-MM-DD-<dataset>-<machine>.csv` with a short `.md` note (files, count, computer, operating system, program version). Keep rows whose restored SHA-256 matches the original.

## Reduce your data even more with QStream

QStream learns the repeated structure of one type of data once and stores it in a small fixed profile. Every later file of that type is then stored without repeating that structure, with QSwift or any of the six standard compressors in Qompress, and every file still restores on its own. On the cloud-event study QStream took QSwift Maximus from **71.15% to 89.65%** reduction and Zstandard 19 from **71.05% to 87.94%**. See the `qstream/` folder for every result.

---

© 2026 Qytte · All Rights Reserved · https://qytte.com
