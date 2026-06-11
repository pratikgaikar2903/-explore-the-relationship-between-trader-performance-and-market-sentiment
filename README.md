# Cryptocurrency Trading Performance by Fear & Greed Index

## Project Overview
This project analyzes cryptocurrency trading performance in relation to the Crypto Fear & Greed Index. The goal is to understand how different market sentiments (Extreme Fear, Fear, Neutral, Greed, Extreme Greed) correlate with trading outcomes such as Profit and Loss (PnL), win rates, and trading volume. Additionally, it identifies top-performing cryptocurrencies under various sentiment conditions to suggest potential asset rotation strategies.

## Data
The analysis uses two primary datasets:

1.  **`fear_greed_index.csv`**: Contains daily sentiment data, including a timestamp, a numerical 'value' for the index, and a 'classification' (e.g., 'Extreme Fear', 'Greed'). https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing
2.  
3.  **`historical_data.csv`**: Contains detailed historical trading records, including execution prices, trade sizes, PnL, timestamps, and coin information.
https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing

## Methodology

The analysis pipeline involves the following steps:

1.  **Data Loading**: Both `fear_greed_index.csv` and `historical_data.csv` are loaded into pandas DataFrames.
2.  **Date Preprocessing**: Dates in both DataFrames are converted to a standard `datetime.date` format for accurate merging and daily aggregation. Specifically, `Timestamp IST` from the historical data is parsed from `DD-MM-YYYY HH:MM` format.
3.  **Trade Filtering**: Only trades with a `Closed PnL` not equal to zero are considered, as these represent completed positions.
4.  **Daily Performance Aggregation**: Daily trading performance metrics are calculated, including `Total_PnL` (sum of daily PnL), `Total_Trades`, `Win_Trades`, and `Total_Volume_USD`. A `Win_Rate` is then derived from `Win_Trades` and `Total_Trades`.
5.  **Sentiment Merging**: The daily performance data is merged with the Fear & Greed Index data on the respective date columns.
6.  **Sentiment Classification Analysis**: The merged data is grouped by `classification` (sentiment category) to calculate:
    *   `Avg_Daily_PnL`: Average daily profit/loss per sentiment.
    *   `Total_PnL`: Total profit/loss per sentiment.
    *   `Avg_Win_Rate`: Average daily win rate per sentiment.
    *   `Total_Trades`: Total number of trades per sentiment.
    *   `Avg_Daily_Volume`: Average daily trading volume per sentiment.
    *   `Days`: Number of days observed for each sentiment.
7.  **Visualization**: Bar plots are generated to visually represent `Avg_Daily_PnL`, `Avg_Win_Rate`, and `Avg_Daily_Volume` across the different sentiment classifications.
8.  **Coin-Level Analysis**: Top-performing coins (by `Total_PnL`) are identified during 'Extreme Fear' and 'Greed/Extreme Greed' periods to highlight potential asset rotation strategies.

## Key Findings

### Sentiment Analysis Summary
| Classification  | Avg_Daily_PnL | Total_PnL   | Avg_Win_Rate | Total_Trades | Avg_Daily_Volume | Days |
|:----------------|:--------------|:------------|:-------------|:-------------|:-----------------|:-----|
| Extreme Fear    | 32129.60      | 4.498e+05   | 0.66         | 6395         | 3.06e+06         | 14   |
| Fear            | 37284.22      | 2.796e+06   | 0.89         | 21153        | 2.77e+06         | 75   |
| Neutral         | 23662.31      | 1.278e+06   | 0.82         | 12977        | 1.64e+06         | 54   |
| Greed           | 9456.05       | 1.579e+06   | 0.82         | 20409        | 6.88e+05         | 167  |
| Extreme Greed   | 24235.73      | 2.617e+06   | 0.89         | 19685        | 5.07e+05         | 108  |

-   **Higher PnL in Fearful Markets**: 'Fear' and 'Extreme Fear' periods show a significantly higher `Avg_Daily_PnL` compared to 'Neutral' and 'Greed' periods. This suggests that volatile or bearish market conditions, often associated with fear, might present more profitable trading opportunities or higher risk-adjusted returns for certain strategies.
-   **Consistent Win Rates**: While `Avg_Daily_PnL` varies, `Avg_Win_Rate` remains relatively high across most sentiments (around 0.8-0.9), except for 'Extreme Fear' which is lower (0.66). This could indicate that traders generally have successful individual trades, but the magnitude of profit per trade, or the frequency of high-profit trades, shifts with sentiment.
-   **Volume Declines with Greed**: `Avg_Daily_Volume` is highest during 'Extreme Fear' and 'Fear', and significantly lower during 'Greed' and 'Extreme Greed'. This could imply that market participants are more active during periods of uncertainty or price drops, possibly engaging in dip-buying or selling into panic.

### Top Coins by Sentiment

**Top Coins in Extreme Fear:**
| Classification | Coin    | Total_PnL     | Volume        | Trades |
|:---------------|:--------|:--------------|:--------------|:-------|
| Extreme Fear   | HYPE    | 446044.40     | 12022486.98   | 2467   |
| Extreme Fear   | ETH     | 127796.21     | 2083402.18    | 435    |
| Extreme Fear   | MELANIA | 97379.17      | 542149.62     | 350    |

**Top Coins in Greed/Extreme Greed:**
| Coin | Total_PnL     | Volume        |
|:-----|:--------------|:--------------|
| @107 | 2696777.00    | 14366933.92   |
| SOL  | 499234.30     | 10162452.87   |
| BTC  | 278116.90     | 91237872.27   |

-   **Specific Asset Performance**: Different coins show prominence during different sentiment phases. `HYPE`, `ETH`, and `MELANIA` appear to be strong performers during 'Extreme Fear', while `@107`, `SOL`, and `BTC` show high `Total_PnL` during 'Greed/Extreme Greed'. This suggests potential for dynamic asset allocation based on market sentiment.

## Visualizations

Three bar plots are generated and saved:
-   `Avg_Daily_PnL_by_Sentiment.png`: Displays average daily PnL across sentiment categories.
-   `Avg_Win_Rate_by_Sentiment.png`: Shows average win rates for each sentiment.
-   `Avg_Daily_Trading_Volume_by_Sentiment.png`: Illustrates average daily trading volume across sentiments.

These plots provide a visual summary of the findings.

## How to Run the Code

1.  **Ensure Data Availability**: Make sure `fear_greed_index.csv` and `historical_data.csv` are accessible in the specified paths (`/content/drive/MyDrive/task/`).
2.  **Execute Cells**: Run all the Python cells sequentially in the notebook. The first cell loads and displays basic info about the datasets. The subsequent cells perform preprocessing, analysis, and visualization.
3.  **Review Output**: The notebook will print the sentiment analysis summary and top coins data, and generate image files for the plots in the working directory.
