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

 