# QSwift QLz — raw speed

Caches, temporary files and message queues where encode speed matters most. QLz is one of the four modes in the QSwift 4-in-1 package; every mode restores through the same `qswift -d` command.

| Test set | Output | Reduction | Encode MiB/s | Restore MiB/s |
|---|---:|---:|---:|---:|
| 30-file reference set | 2.14 MB | **56.53%** | 617.6 | 1,774 |
| Silesia corpus | 100.23 MB | **52.71%** | 451.0 | 1,109 |
| ClickBench hits (100 MB) | 19.17 MB | **80.83%** | 638.6 | 1,154 |

Run it: `qswift -e input -o input.qsw --mode qlz` and restore with `qswift -d input.qsw -o restored`.
Full comparisons are in the main [QSwift README](../README.md) and `../results/`.

## Add your own QLz results

Save a CSV from `../templates/my-results-template.csv` here as `YYYY-MM-DD-<dataset>-<machine>.csv` with a short `.md` note (files, count, computer, operating system, program version). Keep rows whose restored SHA-256 matches the original.

## Reduce your data even more with QStream

QStream learns the repeated structure of one type of data once and stores it in a small fixed profile. Every later file of that type is then stored without repeating that structure, with QSwift or any of the six standard compressors in Qompress, and every file still restores on its own. On the cloud-event study QStream took QSwift Maximus from **71.15% to 89.65%** reduction and Zstandard 19 from **71.05% to 87.94%**. See the `qstream/` folder for every result.

---

© 2026 Qytte · All Rights Reserved · https://qytte.com
