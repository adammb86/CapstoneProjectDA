# CapstoneProjectDA

Group capstone project for the Data Analysis course at JAIST: collecting and processing tweets about the Ukraine-Russia war with Python.

## What is here

- `CapstoneProjectDA.ipynb`: collects tweets by ID, saves them as CSV files, and merges them
- `hydrate.py`: an alternative way to fetch full tweets with `twarc`
- `csv/`: collected tweets in separate files, named by part, date, and hour
- `combined/result.csv`: all files merged into one

The notebook ends at the first step of data understanding.

## Just want the data?

Open `combined/result.csv`. It has two useful columns, `textID` and `tweet_text`, and no Twitter account is needed.

```python
import pandas as pd

df = pd.read_csv("combined/result.csv", index_col=0)
print(df.head())
```

## Running the notebook

You need Python 3 and JupyterLab. The notebook was last run with Python 3.9.

```bash
git clone https://github.com/adammb86/CapstoneProjectDA.git
cd CapstoneProjectDA
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install jupyterlab pandas tweepy
jupyter lab
```

To collect tweets again:

1. Get your own bearer token from the X (formerly Twitter) developer portal, and put it in `BEARER_TOKEN` in your local copy. Do not commit it.
2. Download the tweet ID files from [echen102/ukraine-russia](https://github.com/echen102/ukraine-russia) into `TweetData/`.
3. Change the file path in the notebook to the hour you want, then run the cells in order.

Access rules for the API have changed since 2022, so collecting tweets may need a paid plan. The cells that merge the CSV files work without the API.

## Credits

- Group 2: Adam Mukharil Bachtiar, Natsumi Kubota, and Wenhao Tang
- Tweet IDs: [echen102/ukraine-russia](https://github.com/echen102/ukraine-russia)
