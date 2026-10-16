# Data

The raw dataset is not committed to this repo (size and licence). Each member downloads it locally.

## Option A: Kaggle website
1. Go to https://www.kaggle.com/datasets/pes12017000148/food-ingredients-and-recipe-dataset-with-images
2. Click Download, unzip into this `data/` folder.

## Option B: Kaggle CLI
1. Kaggle > Settings > API > Create New Token. This downloads `kaggle.json`.
2. Put it in `~/.kaggle/kaggle.json` (Windows: `C:\Users\<you>\.kaggle\kaggle.json`). Never put it in this repo.
3. From the repo root:
```bash
kaggle datasets download -d pes12017000148/food-ingredients-and-recipe-dataset-with-images -p data --unzip
```

## Expected layout after download
TODO: confirm exact names after unzipping and update this section.
```
data/
  <recipes csv>.csv
  <images folder>/
```

Any broken download must be reported to the TA, not silently replaced (project rules).
