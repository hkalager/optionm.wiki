Welcome to the optionm wiki!

# What?
This repository investigates several aspects of investing in standard 100-shares at-the-money call and put options with 30 calendar days maturity. 

For each contract (standard 30-day at-the-money call/put), the following attributes are computed:
* implied volatility as obtained from OptionMetrics;
* historical realised volatility computed as the sum of squared daily close-to-close returns over 30 days prior to the contract;
* forward-looking realised volatility computed as the sum of squared daily close-to-close returns over 30 days prior from the contract to the expiry date;
* realised forward price calculated as the closing price at the expiry date of the contract.


I compare implied volatility as priced in option contracts with historical realised volatility. I also compare the realised volatility from the date of options contracts to the expiry date. 

# Why?
Options can be used to protect a portfolio or speculate. The latter is the primal focus here. 

# How?
30-day standard option contracts by dates and type (call/put) are obtained from OptionMetrics. These records are then matched with the CRSP dataset and those records with a non-matching CUSIP dropped. Then, I use CRSP market data (price + shares outstanding) to calculate market capitalisation for each firm as of the last trading day before a calendar year. Next, the top 100 firms by market cap are selected and studied for their call and put options. 

Note: Selection of top 100 firms by market cap is solely to ensure liquidity. 

# Findings
To be completed. 
Figure 1 compares three computed values for each contract averaged across a calendar year:

![Image 1](https://github.com/hkalager/optionm/blob/main/fig1_ratios.png)

Figure 2 calculates the proportion of in-the-money (profitable) and out-of-money(unprofitable) derivates by type (call/put option) averaged across a calendar year:

![Image 2](https://github.com/hkalager/optionm/blob/main/fig2_in_out_by_type.png)

Figure 3 calculates the profitability of buying in-the-money (profitable) and out-of-money(unprofitable) derivates by type (call/put option) averaged across a calendar year:

![Image 3](https://github.com/hkalager/optionm/blob/main/fig3_profitability.png)

