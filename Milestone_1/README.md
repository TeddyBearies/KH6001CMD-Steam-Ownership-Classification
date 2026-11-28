# Milestone 1 — Steam ownership band classification

Student ID and random seed: **2400144**. Module: KH6001CMD / KH6006CEM.

This folder contains seven working files. For the current Milestone 1 submission,
submit only `Milestone_1_Notebook.ipynb`. Its explanations, source links, licence,
setup instructions, tables, charts and findings are all included. The Word report
and other files are local working copies; the notebook does not depend on them
for reading or interpretation.

## Files

| File | Purpose |
| --- | --- |
| `Milestone_1_Notebook.ipynb` | Beginner-friendly code, explanations, tables and charts |
| `Milestone_1_Report.docx` | Completed Introduction and Data Preparation sections |
| `README.md` | Dataset links, source checks and instructions |
| `requirements.txt` | Python packages used by the notebook |
| `steam.csv` | Unchanged official source, with 27,075 rows and 18 columns |
| `steam_subsample_2400144.csv` | My unmodified 75% personalised sample, with 20,306 rows |
| `steam_preprocessed_milestone1.csv` | Final processed table, with 46 predictors and one target |

## Dataset source and verification

The source is Nik Davis's *Steam Store Games (Clean dataset)*:

- [Official Kaggle dataset](https://www.kaggle.com/datasets/nikdavis/steam-store-games)
- [Official download endpoint](https://www.kaggle.com/api/v1/datasets/download/nikdavis/steam-store-games)
- [Official version and licence metadata](https://www.kaggle.com/api/v1/datasets/view/nikdavis/steam-store-games)
- [Creator's project](https://github.com/nik-davis/steam-data-science-project)
- [Steam data cleaning notes](https://nik-davis.github.io/posts/2019/steam-data-cleaning/)
- [SteamSpy data cleaning notes](https://nik-davis.github.io/posts/2019/steamspy-data-cleaning/)
- [SteamSpy's limitations](https://steamspy.com/about)

The data was collected around May 2019. Kaggle version 3 was updated on
12 June 2019 and uses **CC BY 4.0**, with attribution to Nik Davis. The original
CSV is unchanged. The derived files apply sampling, text cleaning, target creation,
encoding, logarithmic transformations and descriptive scaling as shown in the notebook.

On 15 October 2026, a fresh official download of `steam.csv` matched the local
`steam.csv` byte for byte. The CSV is 5,815,053 bytes. Its SHA-256 is:

`783087562c9bab27faf7c4c1c8040269489ab2fc2054549971be01eb6c007f99`

The notebook checks that fingerprint before loading the data. Prices are in GBP.
Ownership bands are estimates, not exact sales or profit, and the snapshot does
not establish which metadata was available before release. Some software entries
may remain. The original download metadata and earlier versions are archived in
the coursework `backups` folder.

## Run the notebook

Download the official Kaggle ZIP, extract `steam.csv`, and place it beside the
notebook. Use Python 3.11 with the packages listed inside the notebook, select that
kernel, and run all cells from top to bottom. The code checks the file fingerprint,
then saves the personalised sample and final processed CSV beside the notebook.
It does not switch folders or download data automatically. Once the CSV is present,
the analysis runs offline. All tables and five charts stay in the notebook outputs.

The code uses normal loops, clear variables and standard pandas commands. It has
24 code cells and stops at Milestone 1: problem definition, dataset selection,
personalisation, EDA and preprocessing.

The sample uses `random_state=2400144` and stratifies on the target. Class 0 is the
published `0-20000` band, with 13,947 titles; class 1 covers higher bands, with
6,359. The other 25% is unused public data. No model test set is created.

All 20,306 sample rows are kept. Missing or blank developer and publisher values
become `Unknown`; genre and platform labels are matched exactly. All 29 genres
are encoded. Price and achievements use `log1p`, and five numeric inputs use
sample z-scores. This is descriptive preprocessing; later model evaluation will
need parameters calculated from training partitions.
