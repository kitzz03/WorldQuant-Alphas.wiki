https://help.stockdoctor.com.au/hc/en-us/articles/4409959355791-What-is-the-value-in-Earnings-Revisions-under-Golden-Rule-3-Outlook-and-Active-Risks#:~:text=Analysts%20may%20revise%20earnings%20estimates,changes%20in%20the%20economic%20conditions.

https://www.investopedia.com/articles/stocks/06/earningsforecasts.asp
## Alpha

a = vector_neut((rank(mdl175_darev)),(1+rank(mdl175_moneyflow20)))*(1+rank(mdl175_beta20));

group = bucket(rank(cap) , range = '0,1,0.25');

c = group_neutralize(a,group);

d = ts_decay_exp_window(c,10, factor = 0.2); d

## Hypothesis

Stocks with upwards earnings revision by analysts and high beta values can be seen as undervalued growth opportunities that can lead amplified returns during market upswings.

(Analysts may revise earnings estimates to reflect the changes in the expectations of the company’s performance in the future. This tends to occur following a better or worse than expected profit announcement or changes in the economic conditions.  Their recommendations can significantly affect share prices, with upgrades to EPS forecasts capable of pushing share prices higher. The change to earnings forecasts is known as earnings revision.)

 (“Do Earnings Revisions Matter in Asia” by S&P Global in December 2017 revealed that stock prices tend to move in the same direction as their earnings revisions in the majority of the Pan Asian markets)
## Datasets used:
mdl175_darev: Changes of forecast earnings by analyst

[The basic measurement](https://www.investopedia.com/articles/basics/03/052303.asp) of earnings is earnings per share. This metric is calculated as the company's net earnings—or [net income](https://www.investopedia.com/terms/n/netincome.asp) found on its income statement—minus dividends on preferred stock, divided by the number of [outstanding shares](https://www.investopedia.com/terms/o/outstandingshares.asp))

(So, why does the investment community focus on earnings, rather than other metrics such as sales or cash flow? Any finance professor will tell you the only proper way to value a stock is to predict the long-term [free cash flows](https://www.investopedia.com/terms/f/freecashflow.asp) of a company, discount those free cash flows to the present day and divide by the number of shares. But this is much easier said than done, so investors often shortcut the process by using accounting earnings as a "good enough" substitute for free cash flow. Accounting earnings certainly are a much better proxy for free cash flow than sales. Besides, accounting earnings are fairly well defined and public companies' earnings statements must go through rigorous accounting audits before they are released. As a result, the investment community views earnings as a fairly reliable, not to mention convenient, measure. (To read more, see: [Getting The Real Earnings](https://www.investopedia.com/ask/answers/070114/what-formula-calculating-earnings-share-eps.asp).)

mdl175_moneyflow20: 20-day money flow 
(Money flow is calculated by averaging the high, low and [closing prices](https://www.investopedia.com/terms/c/closingprice.asp), and multiplying by the daily volume. Comparing that result with the number for the previous day tells traders whether money flow was positive or negative for the current day. Positive money flow indicates that prices are likely to move higher, while negative money flow suggests prices are about to fall.)

mdl175_beta20: 20-day Beta value of individual stocks

## Initial Alpha
With some explanation about sharpe/ turnover/ returns-to-drawdown ratio

Some explanation of why such a setting is choosen

possible explanation of areas where alpha has huge drawdown/ profit (jump)/ or is stagnant (no profit or loss for a large period)

[what was happening to the US/CHN market at that time]


image of initial pnl

## Improved Alpha
explanation why such strategies are used

improvement can be in multiple steps with pnl of each step attached

## Answers to questions by judges:
possible questions with answers which can be expected from the judges

if you dont find answer to a specific question add the question and leave it blank, we will discuss together.
_**1**_ 
_**2**_ 
_**3**_ 
_**4**_ 


## Links:
links to sources research papers articles news etc.


## Backstory:

(optional)

some quote

something related to chess

some book

## Further scope of improvement:
(Consensus estimates are so powerful that even small deviations can send a stock higher or lower. If a company exceeds its consensus estimates, it is usually rewarded with an increase in stock price. If a company falls short of consensus numbers—or sometimes if it only meets expectations—its [share price](https://www.investopedia.com/ask/answers/061615/how-companys-share-price-determined.asp) can take a hit.

With so many investors watching consensus numbers, the difference between actual and consensus [earnings](https://www.investopedia.com/terms/e/earnings.asp) is perhaps the single most important factor driving share-price performance over the short term.)


### ChatGPT:
Reasons for Neutralizing with Respect to Money Flow
Controlling for Investor Sentiment:

Money Flow as Sentiment Indicator:

Definition: Money flow measures the net inflow and outflow of money into a stock over a given period. It reflects the aggregate buying and selling activities of investors.
Indication of Interest: High money flow is a signal of strong investor interest, indicating that a stock is being actively accumulated or distributed by investors.
Sources: Money flow is often used in technical analysis to gauge investor sentiment and market trends .
Impact on Price:

Market Movements: Stocks with high money flow are likely experiencing significant price movements driven by investor actions, such as heavy buying or selling.
Potential Distortion: These price movements may not necessarily reflect changes in the stock's intrinsic value but rather short-term investor behavior and sentiment .
Isolating Revisions Impact:

Goal: By neutralizing earnings revisions with respect to money flow, the alpha signal aims to isolate the specific effect of changes in earnings expectations.
Avoiding Confounding Effects: This ensures that the signal primarily captures the impact of earnings revisions rather than being distorted by the broader investor sentiment and market dynamics .
Reasons for Neutralizing with Respect to Beta
Controlling for Market Sensitivity:

Beta as Volatility Measure:

Definition: Beta is a measure of a stock's volatility relative to the overall market. A beta greater than 1 indicates that the stock is more volatile than the market, while a beta less than 1 indicates lower volatility.
Sensitivity to Market Movements: High-beta stocks tend to amplify market movements, showing greater increases in up markets and larger decreases in down markets .
Impact on Returns:

Higher Returns and Risks: Stocks with high beta values may exhibit higher returns during market upswings but also carry higher risks during downturns.
Volatility Influence: The performance of high-beta stocks is heavily influenced by overall market movements, which can overshadow the effects of other factors like earnings revisions .
Isolating Revisions Impact:

Goal: By neutralizing earnings revisions with respect to beta, the alpha signal seeks to ensure that the predictive power of earnings revisions is not confounded by the stock's inherent volatility.
Clearer Signal: This helps in capturing the true impact of earnings revisions on stock performance, independent of the systematic risk captured by beta .
Summary
Neutralizing earnings revisions with respect to both money flow and beta helps in isolating the specific impact of earnings revisions on stock performance. This approach controls for the influences of investor sentiment and market sensitivity, leading to a more robust and reliable alpha signal for identifying potential growth opportunities.

Sources
Investopedia - Money Flow Definition: https://www.investopedia.com/terms/m/moneyflow.asp
Investopedia - Understanding Money Flow Index: https://www.investopedia.com/terms/m/mfi.asp
CFA Institute - Market Sentiment Indicators: https://www.cfainstitute.org/en/research/financial-analyst-journal/2020/market-sentiment-indicators
Wiley Online Library - Investor Sentiment and Stock Market Response: https://onlinelibrary.wiley.com/doi/full/10.1111/j.1540-6261.2005.00747.x
SSRN - Investor Sentiment and Stock Prices: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2510645
ResearchGate - The Impact of Investor Sentiment on Stock Returns: https://www.researchgate.net/publication/343601348
Investopedia - Beta Definition: https://www.investopedia.com/terms/b/beta.asp
Investopedia - Beta and Its Importance in Stock Valuation: https://www.investopedia.com/terms/b/beta.asp
CFA Institute - The Role of Beta in Portfolio Management: https://www.cfainstitute.org/en/research/financial-analyst-journal/2020/the-role-of-beta-in-portfolio-management
Wiley Online Library - Beta, Risk, and Return: https://onlinelibrary.wiley.com/doi/full/10.1111/j.1540-6261.1980.tb04316.x
SSRN - The Impact of Volatility on Stock Returns: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2800973
ResearchGate - Beta and the Cross-Section of Stock Returns: https://www.researchgate.net/publication/220503295