vhat=vector_neut (volume, ts_backfill(snt_buzz_ret,10)*snt_buzz_bfl*snt_value); 

ehat=ts_regression (returns, vhat, 252);

group = bucket(rank(cap) , range = '0.1,1,0.1');

alpha=group_neutralize(-ehat*(1+ts_rank (vhat, 10)/ts_std_dev(vhat, 10)), group); 

event=abs(returns) <0.08;

close_at_event = trade_when(event, close, -1);

x = trade_when(event, alpha, abs ((close-close_at_event)/close_at_event)>0.03); 

group_rank (hump(x, hump=0.0015), exchange)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/65235b5b-5599-45a4-afc2-ed15a71e99de)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/163a5a57-464c-4fb1-acb7-06dd6bb17f43)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/76acf71a-8ed8-4e6a-860e-eaf50ca47b27)
