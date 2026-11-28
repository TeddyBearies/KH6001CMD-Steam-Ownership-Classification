# Steam Ownership Band Classification — Milestone 3 Submission

**Student ID and random seed:** `2400144`  
**Module:** `KH6001CMD / KH6006CEM`  
**GitHub Repository URL:** https://github.com/TeddyBearies/KH6001CMD-Steam-Ownership-Classification  
**Selected Dataset URL (Kaggle):** https://www.kaggle.com/datasets/nikdavis/steam-store-games

This folder contains the final cumulative coursework submission through **Milestone 3**, covering all six CRISP-DM phases (`Phase 1: Business understanding` through `Phase 6: Deployment`) in one sequential pass.

## Submission Files

| File | Where It Goes / Purpose |
| --- | --- |
| `Milestone_3_Final_Report.docx` | **Upload to Moodle** — Final written report (1,460 body words, ≤ 2,000 limit) with embedded figures, tables, Appendix B (full code text), and Appendix C (AI interaction log). *Paste your public Kaggle / GitHub / OneDrive URL at the top of Page 1 before uploading.* |
| `Milestone_3_Notebook.ipynb` | **Upload to Kaggle / GitHub / TKH OneDrive** — Fully executed cumulative Jupyter notebook (66 cells / 34 code cells, 7 saved figures) covering Phases 1–6 and the AI baseline comparison. |
| `README.md` | **Keep in GitHub / TKH OneDrive folder** — Required dataset URLs, licence, SHA-256 verification, and instructions for running the notebook. |
| `steam.csv` | **Keep in GitHub / TKH OneDrive folder** — Unchanged official Kaggle dataset (27,075 rows × 18 columns, SHA-256 verified). |
| `5_Minute_Viva_Plan.md` | **For your Week 12 / Exams Week Viva** — Minute-by-minute walkthrough of the executed cell outputs across Phases 1 to 6. |

## Dataset Source and Verification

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

## How to Run the Notebook

- **On Kaggle:** Choose **File → Import Notebook**, select `Milestone_3_Notebook.ipynb`, attach `nikdavis/steam-store-games` under **Add Input**, and choose **Save Version → Save & Run All**. The notebook automatically detects `/kaggle/input/.../steam.csv` and verifies its SHA-256 checksum.
- **Locally:** Keep `steam.csv` in the same folder as `Milestone_3_Notebook.ipynb`, open with Python 3.11 (`pandas==2.3.3`, `numpy==2.3.4`, `matplotlib==3.10.8`, `seaborn==0.13.2`, `scikit-learn==1.7.2`), and choose **Run All**.
