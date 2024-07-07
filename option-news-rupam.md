b=  group_rank(-close/bookvalue_ps*(1+rank(pcr_vol_120)),densify(pv13_reveremap));

trade_when(rank(vec_avg(nws12_mainz_sl))<0.6,b,-1)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/78e8de40-4ecb-4440-bb1f-c1696df8a6f3)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/c99d07d6-590d-4408-a8e2-993feb1c1d06)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/36eb4f59-512d-4526-854a-1cea3e47796c)


ALPHA: 

b= group_rank(-close/bookvalue_ps*(1+rank(pcr_vol_120)),densify(pv13_reveremap)); 

trade_when(rank(vec_avg(nws12_mainz_sl))<0.6,b,-1) 

Book value per share: 

Book value per share (BVPS) takes the ratio of a firm's common equity divided by its number of shares outstanding. 

Book value of equity per share effectively indicates a firm's net asset value (total assets - total liabilities) on a per-share basis. 

When a stock is undervalued, it will have a higher book value per share in relation to its current stock price in the market. 

BVPS is used mainly by stock investors to evaluate a company's stock price. 

https://www.investopedia.com/terms/b/bvps.asp#:~:text=Book%20value%20per%20share%20(BVPS)%20takes%20the%20ratio%20of%20a,on%20a%20per%2Dshare%20basis. 

 

Close: 

Price at the end of day 

Agar close price> bookvalue per share se iska mtlb h log jyada paise dena chah rhe hai uski worth se toh stock overvalued hai. 

So we should go long on undervalued stocks  

That’s where the initial idea comes from to rank the stock on basis of ( -close/book value per share ), i.e. we should go long on undervalued stocks 

Pcr_vol_120 

Ratio of put volume to call volume on a stock's options with expiration 120 days in the future. 

Modification: 

Now jiska -close/bookvalue_ps jitna negative hoga mtlb stock utna jyada overvalued h, so now we are modifying the signal by adding another signal i.e. rank(pcr_vol_120) 

If put call ratio of a stock is more it means put volume is more than thye call volume which means people are selling more than buying the stock, which means that stock is not doing great that’s why people are selling it more so multiplying it with the rank of 1+pcr_vol_120 we will make what is negative more negative  

 

Densify: 

densify(x) 

This operator converts a grouping field of many buckets into lesser number of only available buckets so as to make working with grouping fields computationally efficient. The below example will make the implementation more clear. 

We densified the alpha with  a custom group(pv13_reveremap) taki correlation na aaye 

pv13_reveremap: relationship data for equity k andar aata hai 

 

nws_12_mainz_sl: 

Whether a long or short position would have been more advantageous:If (EODHigh - Last) > (Last - EODLow) Then LS = 1;If (EODHigh - Last) = (Last - EODLow) Then LS= 0;If (EODHigh - Last) < (Last - EODLow) Then LS = -1. 

 

Decay=23 because there are around 20-23 days in a month 


If a company’s BVPS is higher than its [market value](https://www.investopedia.com/terms/m/marketvalue.asp) per share—its current stock price—then the stock is considered undervalued. If the firm's BVPS increases, the stock should be perceived as more valuable, and the stock price should increase. An exception to this valuation is in bank stocks which tend to [trade below their BVPS](https://www.investopedia.com/articles/investing/051316/book-value-share-banks-it-good-measure-jpm-bac.asp) due to their increased risk from trading activities.


BVPS is the sum that shareholders would receive in the event that the firm was liquidated, all of the tangible assets were sold and all of the liabilities were paid. However, as the assets would be sold at market prices, and book value uses the historical costs of assets, market value is considered a better floor price than book value for a company.


When evaluating a company's financial health and calculating metrics such as the book value of equity available to common shareholders, it's essential to distinguish between different types of equity. Here's a breakdown of the statement:

Shareholders' Equity: This represents the owners' claim after all liabilities have been settled. It's the residual interest in the assets of the entity after deducting liabilities. It includes common stock, preferred stock, retained earnings, and additional paid-in capital.

Preferred Stockholders: Preferred stockholders have a higher claim on assets and earnings compared to common shareholders. This means that in the event of liquidation or bankruptcy, preferred stockholders are paid before common shareholders. They typically receive fixed dividends and do not have voting rights, unlike common shareholders.

Common Shareholders: Common shareholders are the owners of the company who have voting rights and potentially unlimited upside if the company performs well. However, they are last in line to claim the company's assets and earnings.

Equity Available to Common Shareholders: This is the portion of shareholders' equity that is attributable to common shareholders after accounting for the claims of preferred stockholders.

Why Subtract Preferred Stock from Shareholders' Equity?
Higher Claim Priority: Since preferred stockholders have a higher priority claim on the company's assets and earnings, their equity needs to be separated from that available to common shareholders.
Accurate Valuation: For common shareholders, it's crucial to understand the value of the equity that is truly available to them. By subtracting the preferred stock from the total shareholders' equity, you derive the equity portion that is available to common shareholders, providing a more accurate picture of their stake.


Current and Long-Term Assets

Total assets include current and [noncurrent assets](https://www.investopedia.com/terms/n/noncurrent-assets.asp). [Current assets](https://www.investopedia.com/terms/c/currentassets.asp) include cash and anything that can be converted to cash within a year, such as accounts receivable and inventory.


Aside from stock (common, preferred, and treasury) components, the SE statement includes retained earnings, unrealized gains and losses, and contributed (additional paid-up) capital.

[The retained earnings portion](https://www.investopedia.com/ask/answers/030215/how-are-retained-earnings-related-companys-income-statement.asp) reflects the percentage of net earnings that were not paid to shareholders as dividends and should not be confused with cash or other liquid assets.
Long-term assets are possessions that cannot reliably be converted to cash or consumed within a year. They include investments; [property, plant, and equipment](https://www.investopedia.com/terms/p/ppe.asp) (PPE), and intangibles such as [patents](https://www.investopedia.com/terms/p/patent.asp).

Current and Long-Term Liabilities

Total liabilities consist of current and [long-term liabilities](https://www.investopedia.com/terms/l/longtermliabilities.asp).

[Current liabilities](https://www.investopedia.com/terms/c/currentliabilities.asp) are debts typically due for repayment within one year. This includes [accounts payable](https://www.investopedia.com/terms/a/accountspayable.asp) (AP) and any outstanding taxes.

Long-term liabilities are obligations that are due for repayment over periods longer than one year. Companies may have [bonds](https://www.investopedia.com/terms/b/bond.asp) payable, leases, and pension obligations under this category.


The number of shares issued and outstanding is a more relevant measure than shareholder equity for certain purposes, such as dividends and [earnings per share](https://www.investopedia.com/terms/e/eps.asp) (EPS). This measure excludes Treasury shares, which are stock shares owned by the company itself.