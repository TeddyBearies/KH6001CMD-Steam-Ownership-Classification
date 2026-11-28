# Steam Ownership Band Classification — KH6001CMD / KH6006CEM

**Student ID and random seed:** `2400144`  
**Module:** `KH6001CMD / KH6006CEM`  
**GitHub Repository URL:** https://github.com/TeddyBearies/KH6001CMD-Steam-Ownership-Classification  
**Selected Dataset URL (Kaggle):** https://www.kaggle.com/datasets/nikdavis/steam-store-games

This repository contains the executed Jupyter Notebook, verified dataset, and documentation for the **KH6001CMD / KH6006CEM** Machine Learning coursework through **Milestone 3**, covering all six CRISP-DM phases (`Phase 1: Business understanding` through `Phase 6: Deployment`) in one sequential pass.

## Repository Contents

| File | Purpose |
| --- | --- |
| `Milestone_3_Notebook.ipynb` | Executed cumulative Jupyter notebook (66 cells / 34 code cells, 7 saved figures) covering Phases 1–6 and the AI baseline comparison |
| `README.md` | Dataset URLs, licence, SHA-256 verification, and instructions for running the notebook |
| `steam.csv` | Unchanged official Kaggle dataset (27,075 rows × 18 columns, SHA-256 verified) |
| `requirements.txt` | Python package versions used to run the notebook |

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

- **Locally:** Keep `steam.csv` in the same folder as `Milestone_3_Notebook.ipynb`, open with Python 3.11 (`pandas==2.3.3`, `numpy==2.3.4`, `matplotlib==3.10.8`, `seaborn==0.13.2`, `scikit-learn==1.7.2`), and choose **Run All**.
- **On Kaggle:** Choose **File → Import Notebook**, select `Milestone_3_Notebook.ipynb`, attach `nikdavis/steam-store-games` under **Add Input**, and choose **Save Version → Save & Run All**. The notebook automatically detects `/kaggle/input/.../steam.csv` and verifies its SHA-256 checksum.
