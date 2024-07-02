slope = ts_regression(fnd6_newqv1300_drcq,step(1),252,rettype=2);

slope_std = ts_regression(fnd6_newqv1300_drcq,step(1),252,rettype=8);

event=rank(slope/slope_std)>0.51 || rank(slope/slope_std)<0.49;

close_at_event = trade_when(event, close, -1);

alpha = trade_when(event, zscore(slope/slope_std), abs(close - close_at_event) / close_at_event > .1);

alpha

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/6f70e0bd-615b-4b47-a5be-163d36d09a7e)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/56cb3709-7a89-476b-aefa-3d4fca7af1e8)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/0fa5000a-ba32-4bab-85d4-ed333f0a1104)

