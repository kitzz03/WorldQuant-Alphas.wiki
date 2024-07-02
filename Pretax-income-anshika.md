alpha=rank((1+quantile(ts_rank(pretax_income,252),driver=uniform))*(1+quantile(ts_rank(sales,252),driver=uniform))*(1+quantile(-ts_weighted_decay(volume)*vwap,driver=uniform)));

trade_when(returns>ts_weighted_decay(returns),exp(exp(alpha^2)),-1)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/07fa6452-4be6-476a-8596-e1abc631a123)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/cffd9c46-6442-410d-85f8-c739eed38b30)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/dc5cd966-8e08-44cb-b9f3-be74ce37d977)

