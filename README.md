# DS3000 Course Project: Group 11 (Section 4)

## Problem
Predict a recipe's dish category (dessert, drink, main, salad or soup) from its ingredient list. Recipe sites and meal-planning apps receive many recipes without consistent categories, so automatic tagging saves manual work.

**Target:** `category`, derived from the recipe `Title` with keyword rules (notebook Section 3, e.g. "soup"/"stew" -> soup, "chicken"/"beef" -> main). Recipes whose title matches no keyword are dropped. 5 classes. The title is never used as a feature (it defines the label).
**Task type:** multi-class classification. Primary metric: macro F1 (classes are imbalanced: main 44%, drink 4%).

**Final result:** Logistic Regression on TF-IDF ingredient features, test macro F1 **0.783** (95% CI 0.753 to 0.812) vs 0.122 for the majority-class baseline.

## Dataset
Food Ingredients and Recipes Dataset with Images (Epicurious), dataset #30 in the course pool.
Source: https://www.kaggle.com/datasets/pes12017000148/food-ingredients-and-recipe-dataset-with-images

Raw data is NOT committed. See `data/README.md` for download and placement.

## Setup
Python 3.11 to 3.13 (TensorFlow, used for the CNN, does not support newer versions yet).
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```
If the repo lives inside OneDrive (or another deep path on Windows), create the venv outside it instead,
e.g. `python -m venv %USERPROFILE%\.venvs\ds3000`. OneDrive syncing makes installs very slow and the deep
path can exceed the Windows 260-character limit. Then select that interpreter as the notebook kernel in VS Code.

## Run order
1. Download the data into `data/` (see `data/README.md`).
2. Open `DS3000_Project_Group11.ipynb` and select the venv kernel.
3. Kernel > Restart & Run All.

Expected runtime: about 4 minutes on a laptop CPU (3.8 min in the final run). The slowest cells are the image check (2e) and the
hyperparameter search (Section 15, 36 configurations). The CNN (25c) loads `artifacts/cnn_model.keras` if it exists;
delete that file to retrain it (about 1 min: 47 s on our laptop CPU).

## Repository layout
| Path | Contents |
|---|---|
| `DS3000_Project_Group11.ipynb` | The single authoritative notebook (all code, figures and tables) |
| `requirements.txt` | Dependencies |
| `data/README.md` | Data download instructions |
| `artifacts/train_idx.npy`, `val_idx.npy`, `test_idx.npy` | Frozen 60/20/20 split (row indices) |
| `artifacts/final_model.joblib`, `final_config.json` | Selected model (TF-IDF + Logistic Regression) and its settings |
| `artifacts/cnn_model.keras`, `cnn_config.json`, `cnn_history.csv` | Trained CNN on the food images, its settings and learning curves |

## Demo checkpoints
| Stage | Date | Commit hash |
|---|---|---|
| Stage 1 | Oct 22, 2026 | 507728b |
| Stage 2 | Nov 12, 2026 | 64c370a |
| Stage 3 | Dec 3, 2026 | `90aa9ae5eed7a9faae08b269c204b5ada5d754f5` |
| Final submission | Dec 9, 2026 | `e594be91cdb1aa1a07c0d0502f1fd43d31e8c2ce` |

## Group members
| Name | GitHub |
|---|---|
| Yacoub | ycouby77 |
| Kareem | kaljazai |
| Ahnaf | ahnafmorshed |
| Wahab | wsattar3 |
