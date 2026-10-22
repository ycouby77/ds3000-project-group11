# Data

The raw dataset is not committed to this repo (size and licence). Each member downloads it locally.

## Windows: enable long paths BEFORE unzipping
Some image names are very long (up to 123 characters). Inside a deep folder such as OneDrive, the full path
can pass Windows' 260-character limit, and the unzip then **silently skips** those files. This happened once:
one image went missing, cleaning kept 6,779 rows instead of 6,780, and Section 6 failed with
`KeyError: '[5082] not in index'` because the frozen split expects that row.

1. Open PowerShell **as Administrator** and run:
   ```powershell
   New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name LongPathsEnabled -Value 1 -PropertyType DWORD -Force
   ```
2. Restart the computer, then download and unzip.
3. Check: the image folder should contain **13,582** files, and Section 1 should print `Found 13471 of 13501 images`.

To fetch a single missing image without re-downloading everything (Kaggle CLI, from the repo root):
```bash
kaggle datasets download -d pes12017000148/food-ingredients-and-recipe-dataset-with-images -f "Food Images/Food Images/<Image_Name>.jpg" -p "data/Food Images/Food Images"
```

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
      <Image_Name>.jpg   (13,582 files as downloaded)
```
`Image_Name` in the CSV has no `.jpg` extension; append it when building file paths.

Any broken download must be reported to the TA, not silently replaced (project rules).
