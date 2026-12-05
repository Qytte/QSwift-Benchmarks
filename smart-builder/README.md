# QSwift + Smart Builder

Smart Builder (part of the licensed QStream product) trains a small profile on sample files of one data type. Turbo and Maximus then store every later file of that type far smaller, and each file still restores on its own through the shared QSwift decoder.

Each profile was trained on 200 files and tested on 50 different files of the same type, with every file restored exactly.

| Data type | Average file | Profile | Turbo alone | Turbo + profile | Maximus + profile |
|---|---:|---:|---:|---:|---:|
| Webhook events (JSON) | 346 B | 8,766 B | 38.4% | **79.4%** | **82.1%** |
| Server log chunks | 2,167 B | 65,562 B | 76.6% | **77.9%** | **81.3%** |
| IoT sensor readings (CSV) | 2,217 B | 33,447 B | 70.8% | **73.7%** | **79%** |
| Chat messages (JSON) | 257 B | 6,262 B | 28.1% | **71%** | **71.8%** |
| Invoices (XML) | 809 B | 29,702 B | 54.1% | **84.5%** | **87.7%** |
| Order records (CSV row batches) | 654 B | 7,110 B | 67% | **68.4%** | **72.9%** |

The profile is a one-off shared file: per-file figures show what each new file costs once the profile exists, and a whole-batch total adds the profile once.

## Add your own results

1. Split sample files into **training** and **test** groups.
2. Train with `--train`, then compress the test group with `-p <profile>` in Turbo or Maximus, and without it.
3. Fill in `../templates/my-results-template.csv` and save it here as `YYYY-MM-DD-<dataset>-<mode>.csv` with a short `.md` note.
4. Keep profiles and sample files private; share the results only.

## Reduce your data even more with QStream

QStream learns the repeated structure of one type of data once and stores it in a small fixed profile. Every later file of that type is then stored without repeating that structure, with QSwift or any of the six standard compressors in Qompress, and every file still restores on its own. On the cloud-event study QStream took QSwift Maximus from **71.15% to 89.65%** reduction and Zstandard 19 from **71.05% to 87.94%**. See the `qstream/` folder for every result.

---

© 2026 Qytte · All Rights Reserved · https://qytte.com
