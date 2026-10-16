# DS3000 Course Project: Group 11 (Section 4)

## Problem
TODO: one or two sentences. What are we predicting, from what inputs, and why it matters.

**Target:** TODO (exact definition, how it is derived, number of classes)
**Task type:** TODO (classification / regression)

## Dataset
Food Ingredients and Recipes Dataset with Images (Epicurious), dataset #30 in the course pool.
Source: https://www.kaggle.com/datasets/pes12017000148/food-ingredients-and-recipe-dataset-with-images

Raw data is NOT committed. See `data/README.md` for download and placement.

## Setup
Python 3.11 to 3.13.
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
2. Open `DS3000_Project_Group11.ipynb`.
3. Kernel > Restart & Run All.

Expected runtime: TODO (fill in after the first full run)

## Repository layout
| Path | Contents |
|---|---|
| `DS3000_Project_Group11.ipynb` | The single authoritative notebook |
| `requirements.txt` | Dependencies |
| `data/README.md` | Data download instructions |
| `artifacts/` | Frozen split indices, small checkpoints (if size allows) |

## Demo checkpoints
| Stage | Date | Commit hash |
|---|---|---|
| Stage 1 | Oct 22, 2026 | TODO |
| Stage 2 | Nov 12, 2026 | TODO |
| Stage 3 | Dec 3, 2026 | TODO |
| Final submission | Dec 9, 2026 | TODO |

## Group members
| Name | GitHub |
|---|---|
| Yacoub | TODO |
| TODO | kaljazai |
| TODO | TODO |
| TODO | TODO |
