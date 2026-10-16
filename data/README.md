# Data

The raw dataset is not committed to this repo (size and licence). Each member downloads it locally.

## Option A: Kaggle website
1. Go to https://www.kaggle.com/datasets/pes12017000148/food-ingredients-and-recipe-dataset-with-images
2. Click Download, unzip into this `data/` folder.

## Option B: Kaggle CLI
1. Authenticate once (kaggle CLI 2.x): run `kaggle auth login` (browser OAuth), or generate a token at
   Kaggle > Settings > API and save it to `~/.kaggle/access_token`. Older CLIs use `~/.kaggle/kaggle.json`.
   Never put any token in this repo.
2. From the repo root:
```bash
kaggle datasets download -d pes12017000148/food-ingredients-and-recipe-dataset-with-images -p data --unzip
```

## Expected layout after download
Names must match exactly (the notebook uses these relative paths). Note the image folder is nested twice.
```
data/
  README.md
  Food Ingredients and Recipe Dataset with Image Name Mapping.csv   (~26.6 MB)
  Food Images/
    Food Images/
      <Image_Name>.jpg   (13,581 files as downloaded)
```
`Image_Name` in the CSV has no `.jpg` extension; append it when building file paths.

Any broken download must be reported to the TA, not silently replaced (project rules).
