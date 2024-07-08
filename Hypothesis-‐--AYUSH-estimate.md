## Alpha

b=open;

a = (1+rank(ts_rank(est_epsr/b,60)))*(1+rank(ts_rank(est_sales/sharesout,60)));

group = bucket(rank(cap), range = "0.1667,1,0.1667");

group_rank(group_neutralize(a,group),group)

## Hypothesis

Using comparision of estimated earnings per share over the past quarter for a stock by itself we go long on the ones having better values than before.

## Datasets used:
1 est_epsr : Estimated earning per share

2 est_sales : Estimated sales

3 sharesout : No. of shares

## Initial Alpha

b=open;
a = (rank(ts_rank(est_epsr/b,60)));
a

Using comparision of estimated earnings per share over the past quater for a stock by itself we decide to take long positions on alphas which perform better .
We divided our per share value with the price of stock in that day to make it represent the profit of a firm. We chose **open** value as the price of the stock so it can react to the most recent updates in the market as we trading in D0 market. At the end use rank operator to cross-sectionally rank the stocks . 

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/a63389b7-3ea3-422c-8c54-60a3ed7faf87)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/89f01bce-c102-4460-83f4-2459a7b793a6)

We see that the alpha shoots up lately but is not at very good initially. We need to do something to stabilize it initial phase.

## Improved Alpha
b=open;

a = (1+rank(ts_rank(est_epsr/b,60)))*(1+rank(ts_rank(est_sales/sharesout,60)));

group = bucket(rank(cap), range = "0.1667,1,0.1667");

group_rank(group_neutralize(a,group),group)

As earnings and sales together go in hand in hand we tried to combine them by multiplying their per share value to indicate a better view of company and stabalize the signal in initial part.
Also as we had 2 ranks multipilied in our alpha we did (1+ rank) for better scalability and issues like multiplication with 0.
We used cap gfor custom neutralization and used  group_rank to finally rank them cross-sectionally
Then using group_rank for ranking  as well as to remove outliers that might generate due to combination of datasets.

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/c54b681e-0203-422b-bfe3-10b20411520e)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/7c2cc960-7d58-42d1-82ce-b2a2c46f2001)

## Answers to questions by judges:
Reason for industry neutralization? 
As analyst data represents fututre prediction of fundamental values we used industry neutralization( Learning from brain plat form). 

if you dont find answer to a specific question add the question and leave it blank, we will discuss together.
_**1**_  What can be reason for alpha performing bad in initial implementation?
 
_**2**_  Whys is rank(cap) used 





## Links:
links to sources research papers articles news etc.


## Backstory:

(optional)

some quote

something related to chess

some book

## Further scope of improvement:




================================================================================
low turnover because of using fundamental data which is generated quaterly as seen from the turnover chart having spikes at regular intervals

"Birds of same feather flock together" - group neutralize

https://www.investopedia.com/terms/o/outstandingshares.asp

The term outstanding shares refers to a company's stock currently held by all its [shareholders](https://www.investopedia.com/terms/s/shareholder.asp). Outstanding shares include share blocks held by institutional investors and restricted shares owned by the company’s officers and insiders. These shares appear on a company’s [balance sheet](https://www.investopedia.com/terms/b/balancesheet.asp) under Capital Stock. A company's number of outstanding shares is not static and may fluctuate wildly over time. Outstanding shares are used to calculate key metrics for companies.

As noted above, a company's outstanding shares are those that are held by its shareholders. Any [authorized shares](https://www.investopedia.com/terms/a/authorizedstock.asp) that are held by or sold to a corporation’s shareholders, exclusive of [treasury stock](https://www.investopedia.com/terms/t/treasurystock.asp) which is held by the company itself, are known as outstanding shares.1
Cornell University, Legal Information Institute. "[Outstanding Stock](https://www.law.cornell.edu/wex/outstanding_stock)."

Put simply, the number of shares outstanding represents the amount of stock on the open market, including those held by:

Individual investors
Institutional investors
Restricted shares held by insiders and company officers


In addition to listing outstanding shares or capital stock on the company’s balance sheet

https://www.investopedia.com/ask/answers/031815/how-are-three-major-financial-statements-related-each-other.asp

Also referred to as the statement of financial position, a company's balance sheet provides information on what the company is worth from a book value perspective.
A company's income statement provides details on the revenue a company earns and the expenses involved in its operating activities.
The cash flow statement provides a view of a company’s overall liquidity by showing cash transaction activities.
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/dfcfdf68-de8b-4d0c-aad7-a2e2c38edda5)
https://www.wallstreetprep.com/knowledge/how-are-the-three-financial-statements-linked/
