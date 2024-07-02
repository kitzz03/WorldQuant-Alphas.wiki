alpha=group_vector_neut((1+rank(-close+ts_mean(close,5)))*rank(-mdl175_volatility*log(volume))*(1+group_rank(mdl175_trevenuettm,subindustry)),ts_mean(mdl175_02amvt,252),subindustry);

trade_when(mdl175_vol120-ts_weighted_decay(mdl175_vol120)>0,1.7^alpha,-1)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/1b30ed67-2396-4331-9fd7-7c4db50e77bb)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/3e26db35-95e4-4629-abf1-3f42c73077f1)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/ca8f5e8a-21f0-4632-9a4f-4f3b7216f2e8)
