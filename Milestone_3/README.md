# Milestone 3 — Steam ownership band classification (Phases 1 to 6)

Student ID and random seed: **2400144** | Module: **KH6001CMD / KH6006CEM**

This folder contains the final cumulative coursework deliverables through **Milestone 3**, following all six CRISP-DM phases (`Phase 1: Business understanding` through `Phase 6: Deployment`) in one sequential pass.

## Files in this folder

| File | Purpose |
| --- | --- |
| `Milestone_3_Notebook.ipynb` | Cumulative executed notebook (66 cells / 34 code cells, 7 saved figures) covering Phases 1–6 and the AI baseline comparison |
| `Milestone_3_Final_Report.docx` | Final written report (<2,000 body words) with embedded charts, tables, Appendix B (full code text), and Appendix C (AI log) |
| `Milestone_3_Final_Report.md` | Markdown copy of the final written report |
| `5_Minute_Viva_Plan.md` | Minute-by-minute walkthrough plan for the 5-minute demonstration and on-campus viva |
| `README.md` | Dataset links, source verification, and execution instructions |
| `requirements.txt` | Python package versions used to run the notebook |
| `steam.csv` | Unchanged official Kaggle dataset (27,075 rows × 18 columns, SHA-256 verified) |

## Dataset source and verification

The source dataset is Nik Davis's *Steam Store Games (Clean dataset)*:

- **Official Kaggle Dataset URL:** https://www.kaggle.com/datasets/nikdavis/steam-store-games
- **Official ZIP Download URL:** https://www.kaggle.com/api/v1/datasets/download/nikdavis/steam-store-games
- **Official Metadata & Licence (CC BY 4.0):** https://www.kaggle.com/api/v1/datasets/view/nikdavis/steam-store-games
- **Creator's Project Repository:** https://github.com/nik-davis/steam-data-science-project
- **Steam Data Cleaning Notes:** https://nik-davis.github.io/posts/2019/steam-data-cleaning/
- **SteamSpy Data Cleaning Notes:** https://nik-davis.github.io/posts/2019/steamspy-data-cleaning/
- **SteamSpy Limitations:** https://steamspy.com/about

`steam.csv` is 5,815,053 bytes and its verified SHA-256 fingerprint is:

`783087562c9bab27faf7c4c1c8040269489ab2fc2054549971be01eb6c007f99`

## How to run the notebook

- **Locally:** Keep `steam.csv` in the same folder as `Milestone_3_Notebook.ipynb`, select a Python 3.11 kernel with the packages in `requirements.txt`, and choose **Run All**.
- **On Kaggle:** Import `Milestone_3_Notebook.ipynb`, attach `nikdavis/steam-store-games` under **Add Input**, and choose **Save & Run All**. The loader checks the local folder first and falls back to `/kaggle/input` automatically.
