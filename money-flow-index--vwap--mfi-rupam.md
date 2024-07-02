price=(high+low+close)/3;

rmf=((high+low+close)/3)*volume;

days=5;

pmf=ts_sum(rmf-ts_delay(rmf,1)>0?rmf-ts_delay(rmf,1):0,days);

nmf=ts_sum(rmf-ts_delay(rmf,1)<0?-rmf+ts_delay(rmf,1):0,days);

mfr=pmf/(pmf+nmf);

mfi=100-100/(1+mfr);

alpha = (-rank(rank((mfi-50)*adv20*ts_zscore(operating_income/cap,252))*rank(vwap*(close-ts_sum(close,days)/days))));

alpha

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/74743b35-d38c-41fc-9b88-37fa5c66f0a3)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/91164e64-de4e-4404-bdeb-019e1f027917)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/413295c5-0569-4248-81f2-16aa7040ebfa)
