## Alpha
ranked_alpha=rank((rank(ts_delta(mdl175_retainedearningsps, 65)))(rank(ts_delta(mdl175_salesexpensettm,65)))(1+0.5*rank(-open+ts_sum(open,20)/20)));
ranked_alpha


## Hypothesis
Retained Earnings is a measure of a firm's net income that it has after the distribution of dividend. We put more money on stocs that have increasing trend of retained earnings over time

## Datasets used:
1) mdl175_retainedearningsps : Retained earnings
2) mdl175_salesexpensettm : Sales expense , TTM

## Initial Alpha
Retained Earnings are an indicator of the capability of future investment and dividend. The stocks with increasing retained earnings with time point towards a stock that increases  and we go long on them after using rank to seperate them cross-sectionally.

ranked_alpha=(rank(ts_delta(mdl175_retainedearningsps, 65)));
ranked_alpha

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/3ae981fe-8900-42bf-b30f-b15b199ec60d)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/2c44140d-6b90-4fd1-bc0e-8aa2948916c0)


We see that the alpha has a good signal overall except the last few months of the IS period.


## Improved Alpha
ranked_alpha=rank((rank(ts_delta(mdl175_retainedearningsps, 65)))(rank(ts_delta(mdl175_salesexpensettm,65)))(1+0.5*rank(-open+ts_sum(open,20)/20)));
ranked_alpha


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
