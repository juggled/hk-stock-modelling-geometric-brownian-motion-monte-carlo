<h1 align = center>
📈 Predicting Stocks in Hong Kong 📈
</h1>
<h3 align = center>
A Geometric Brownian Motion and Monte Carlo Simulation Approach
</h3>
<h5 align = center><i>Data and questions sourced from ListOfSecurities excel file from HKEX. Direct link is not added due to Terms & Conditions (TOS) of site.</h5>
<h6 align = center>Please see https://www.hkex.com.hk/ for their TOS. This project is not endorsed by HKEX.</i></h6>

---

## Steps to follow

1. Clone repository
```bash
git clone https://github.com/juggled/hk-stock-modelling-geometric-brownian-motion-monte-carlo.git
```
2. Install requirements
```bash
pip3 install -r requirements.txt
```
3. Download ListOfSecurities excel file from HKEX for your personal use. Place this under data/01-raw. 
4. There are three different ipynb files based on your needs. All three files provide a VaR95, and a 95% confidence interval for the next day and 100th day. main.ipynb is where testing of stock, minus a few days, and then it compares the model against the actual stock itself. all_stocks aims to run all equity stocks from ListOfSecurities, but this takes an extremely long time to run due to rate limits and number of stocks. selected_stocks allows the user to input as many stocks they want, provided it's a Hong Kong stock.
5. Data will be shown in data/02-processed
---
## Explanation of files
### File directory
```bash
📦stocks
 ┣ 📂data
 ┃ ┣ 📂01-raw
 ┃ ┃ ┗ 📜ListOfSecurities.xlsx # Not uploaded due to TOS
 ┃ ┗ 📂02-processed
 ┃ ┃ ┣ 📜selected_stocks_VaR95_tmr_100_days.csv # Not uploaded due to TOS
 ┃ ┃ ┗ 📜VaR95_tmr_100_days.csv # Not uploaded due to TOS
 ┣ 📂src
 ┃ ┣ 📜all_stocks.ipynb
 ┃ ┣ 📜main.ipynb
 ┃ ┗ 📜selected_stocks.ipynb
 ┣ 📜README.md
 ┗ 📜requirements.txt
 ```
- data/01-raw
    - File from HKEX
- data/02-processed
    - Simulation files
- src
    - all_stocks.ipynb
        - Run simulations for all equity stocks from ListOfSecurities
    - main.ipynb
        - Testing stocks, comparing against past data and showing the simulation via a graph
    - selected_stocks.ipynb
        - Input as many stocks as the user wants to run simulations on those stocks, given that they exist in ListOfSecurities
- README.md
    - The current file
- requirements.txt
    - Required libraries to install