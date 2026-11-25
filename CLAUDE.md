# CLAUDE.md: DS3000 Project, Group 11 (Section 4)

Shared instructions for any group member using Claude Code on this repo.

## What this repo is
Term project for DS3000 (Intro to Machine Learning), Western University, Fall 2026. Group of 4.
Full spec: `Project_Information_2026.pdf` (on OWL, not in the repo). Ask the member to attach it if needed.

- Dataset: #30, Food Ingredients and Recipes with Images (Epicurious, ~13.5K recipes).
  Kaggle: https://www.kaggle.com/datasets/pes12017000148/food-ingredients-and-recipe-dataset-with-images
  Columns: Title, Ingredients, Instructions, Image_Name, Cleaned_Ingredients. Plus a folder of food images.
  Exact local layout is in `data/README.md` (images are in `data/Food Images/Food Images/`).
- **Target (confirmed in Stage 1):** `category` (drink / soup / salad / main / dessert), derived from `Title`
  with keyword rules (Section 3). "other" rows are dropped. Features: TF-IDF of `Cleaned_Ingredients`.
  `Title` is never a feature (leakage). Primary metric: validation macro F1.

## Environment notes
- Python 3.11 to 3.13. Dependencies in `requirements.txt` (uses `ipykernel`, not the full `jupyter` package).
- If the repo is inside OneDrive or another deep Windows path, put the venv OUTSIDE it
  (e.g. `%USERPROFILE%\.venvs\ds3000`). In-repo venvs under OneDrive install very slowly and hit the
  260-character path limit.
- The notebook runs from the repo folder, so paths are relative to it (`data/...`).

## Current status (Nov 25, 2026)
- Stage 1 (Sections 0-11) done. Best baseline: Linear SVM, val macro F1 0.819 (dummy 0.122).
- Stage 2 (Sections 12-19) done. Finalist: Logistic Regression (C=10), val macro F1 0.821, saved in
  `artifacts/final_model.joblib` + `final_config.json` (trained on train only).
- **Stage 3 demo is Dec 3, 2026 (Lab 11). Final submission Dec 9.** Sections 20-27 are TODO scaffolding:
  20 protocol (fix test-set use BEFORE touching it), 21 one-time test evaluation + bootstrap CI + confusion matrix,
  22 error analysis, 23 LR coefficient interpretation, 24 robustness slices, 25 optional image extension,
  26 limitations/ethics/reproducibility, 27 final conclusion.
- The test set is scored ONCE with the saved checkpoint. No retraining or model changes after seeing test scores.
- Scaffold was written without the spec PDF: check it against the Stage 3 / final-report rubric.

## Ownership (commits are graded per person)
| Sections | Owner |
|---|---|
| 0 Setup, 1 Load, 2 Audit | Yacoub |
| 3 Target, 4 EDA, 5 Cleaning | Kareem |
| 6 Split, 7 Preprocessing | TBD |
| 8 Metrics, 9 Baselines, 10 Comparison | TBD |
| 12 Protocol, 15 HPO | TBD |
| 13 Tree models | TBD |
| 14 MLP | TBD |
| 16 Comparison, 17 Selection/checkpoint, 18 Label check | TBD |
| 20 Protocol, 21 Test evaluation | TBD |
| 22 Error analysis, 23 Interpretation | TBD |
| 24 Robustness, 25 Image extension (optional) | TBD |
| 26 Limitations/ethics, 27 Conclusion, README | TBD |
Known GitHub usernames: kaljazai. Update this table as roles are agreed.

## Stage 1 deliverables (5% of grade)
Rubric: EDA 0.5, split 0.5, **baselines 3.0**, live explanation 1.0.
1. Load data, check every Image_Name maps to a real file.
2. Audit: shape, missingness, duplicates, broken/blank image names.
3. Target definition + class balance (WAIT for group confirmation).
4. At least 2 informative EDA figures, labelled Fig. N.
5. Missing-value handling with justification.
6. Frozen stratified 60/20/20 split, fixed seed, indices saved to `artifacts/`. Split table.
7. Preprocessing fit on train only.
8. Metric justification (likely macro F1 if imbalanced).
9. Dummy baseline + at least 2 lab models (LR, KNN, SVM) on identical features/split/metrics.
10. Comparison table: metrics, parameter count, train time, inference time, improvement over dummy.
11. One concrete conclusion + one unresolved risk.

## Hard rules (from the spec)
- All executable modelling/analysis/figure code lives in the notebook. No core logic in .py files.
- Fit scalers/imputers/encoders/feature selection on TRAIN ONLY. Watch for leakage, especially:
  any column used to build the label must not be used as a feature, and duplicate recipes must not
  land in both train and test.
- Test set stays untouched until Stage 3. Report validation metrics in Stage 1 unless the TA says otherwise.
- Relative paths only. Never commit raw data, `kaggle.json`, `access_token`, credentials, or caches.
- Fixed global SEED used everywhere.

## How Claude should help (applies to every member)
- **Academic integrity:** members are not allowed to submit AI-written analysis as their own.
  - Default mode: explain what a cell needs to do, list the functions/APIs with syntax, give small
    examples on toy data, review code the member wrote, explain errors, and help debug (including fixing
    bugs in code they wrote).
  - Writing notebook code to save time is allowed only with this confirmation step:
    1. Claude shows the exact code in chat first, with a short line-by-line explanation of the reasoning.
    2. Claude does NOT edit the notebook until the member explicitly says they understand the code
       (e.g. "I understand, go ahead"). A plain "do it" or "just write it" is not enough; ask them to confirm
       they understand it.
    3. If the member asks questions or cannot explain part of it, explain or simplify before writing.
    4. After writing, remind the member to note the AI-written cell in the References cell (spec 9.2).
  - Setup/config work (environment, kernel, git, file layout, docs) Claude can just do.
- Match the style of the course labs (pandas, numpy, matplotlib, sklearn `Pipeline`, f-string prints),
  not advanced idioms the member cannot explain.
- **Do not commit or push.** Each member makes their own commits so the history reflects their work.
  Suggest commit messages instead.
- Every member must be able to explain every line live in the demo, so explain the reasoning behind suggestions.
- AI assistance must be disclosed in the notebook's References cell (spec section 9.2).
- Style: concise, no em dashes, no filler, structured bullets.

## Teamwork
Before working on a section, pull first (`git pull`) and only edit your own sections of the notebook.
Notebook merge conflicts are painful: coordinate in the group chat so two people do not edit the
notebook at the same time, and commit small, frequent changes.
