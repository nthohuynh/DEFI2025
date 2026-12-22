# Bitcoin Daily Market & On-chain Dataset

A daily dataset on the Bitcoin market and network, covering price, blockchain activity, mining, transaction fees and public interest.

## Overview

| Property | Value |
|---|---|
| File | `preprocessed_result.csv` |
| Rows | 4,762 |
| Columns | 20 (1 date column, 19 numeric variables) |
| Date range | 14 April 2011 – 4 May 2025 |
| Date format | `dd/mm/yyyy` |
| Duplicate rows | None |

## Column Descriptions

### Time and market

| Column | Description |
|---|---|
| `Date` | Observation date |
| `Bitcoin Price in USD` | Bitcoin price (USD) |
| `Bitcoin Market Capitalization` | Market capitalization (USD) |

### Network activity

| Column | Description |
|---|---|
| `Number of transactions in blockchain per day` | Daily transaction count |
| `Average block size` | Average block size |
| `Number of unique (from) addresses per day` | Daily count of unique sending addresses |
| `Bitcoin Active Addresses` | Number of active addresses |
| `Sent coins in USD per day` | Total value sent per day (USD) |
| `Avg. Transaction Value` | Average transaction value |
| `Median Transaction Value` | Median transaction value |
| `Bitcoin Top100ToTotal` | Share of coins held by the top 100 addresses (%) |

### Mining and fees

| Column | Description |
|---|---|
| `Average mining difficulty per day` | Average mining difficulty |
| `Bitcoin Hashrate` | Total computing power of the network |
| `Mining Profitability` | Mining profitability |
| `Bitcoin Block Time` | Average time to produce a block (minutes) |
| `Average transaction fee` | Average transaction fee |
| `Median transaction fee` | Median transaction fee |
| `Average Fee Percentage in Total Block Reward` | Fees as a share of the total block reward (%) |

### Public interest

| Column | Description |
|---|---|
| `Bitcoin Tweets` | Daily number of tweets about Bitcoin |
| `Google Trends to Bitcoin` | Google search interest indicator |

## Data Quality

**Missing values**

| Column | Missing rows | Notes |
|---|---|---|
| `Bitcoin Tweets` | 1,556 | First value 9 April 2014, last value 14 March 2023 |
| `Bitcoin Active Addresses` | 22 | |
| `Google Trends to Bitcoin` | 7 | 28 April 2025 to 4 May 2025 |
| `Bitcoin Top100ToTotal` | 6 | |
| `Bitcoin Block Time` | 1 | 11 July 2017 |

**Known issues**

- The date series is not continuous: 373 days are missing (257 in 2011 and 116 in 2012).
- `Bitcoin Top100ToTotal` has 16 values above 100 (maximum 2,245,646), which is invalid if the unit is percent. Remove or interpolate these values.
- `Google Trends to Bitcoin` reaches 616.867, outside the usual 0–100 Google Trends scale. Check how it was normalized.
- Several variables span many orders of magnitude (price, hashrate, difficulty). Consider log transforms or percentage changes.

## Usage

```python
import pandas as pd

df = pd.read_csv("preprocessed_result.csv")
df["Date"] = pd.to_datetime(df["Date"], format="%d/%m/%Y")
df = df.set_index("Date").sort_index()

# Treat invalid values as missing
df.loc[df["Bitcoin Top100ToTotal"] > 100, "Bitcoin Top100ToTotal"] = float("nan")
```

## Possible Applications

- Forecasting Bitcoin price or market trend
- Analyzing the relationship between on-chain data and price
- Time series and feature engineering exercises

When building predictive models, split train and test sets chronologically and use only information available before the prediction time. `Bitcoin Market Capitalization` is directly tied to the same-day price, so using it to predict that price causes data leakage.

## Source and License

- **Data source:** https://github.com/nthohuynh/DEFI/blob/main/crawldata/preprocessed_result.csv
- **Preprocessing steps:** https://github.com/nthohuynh/DEFI/blob/main/crawldata/preprocessed_result.csv
- **License:** _(to be added, subject to the original source's terms)_
## Publications
- An Empirical Study on Bitcoin Price Prediction using Deep Learning
 ## BibTex
 @inproceedings{Huynh2025Bitcoin,
  title     = {An Empirical Study on Bitcoin Price Prediction
               using Deep Learning},
  author    = {Huynh, Ngoc Tho and
               Ha, Thi Minh Phuong and
               Nguyen, Duy Khanh and
               Dao, Khanh Duy and
               Dang, Thi Kim Ngan},
  booktitle = {Proceedings of the Defi2025 Conference},
  volume    = {2},
  year      = {2025},
  address   = {Da Nang, Vietnam},
  publisher = {Vietnam-Korea University of Information and
               Communication Technology, The University of Da Nang}
}
