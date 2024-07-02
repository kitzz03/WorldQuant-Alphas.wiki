group = bucket(rank(cap) , range = "0.1,1,0.1");

SR =  systematic_risk_last_60_days;

USR = (unsystematic_risk_last_60_days);

alpha = group_neutralize((1+rank(ts_rank(USR+SR,60))),group)*(1+7*rank(ts_std_dev(close,60))); 

b = group_rank(alpha , group); 

trade_when(rank(beta_last_60_days_spy)>0.8&& rank(ts_std_dev(close,60))>0.85,b , -1) 
  

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/9cebbd5b-e9f1-48bf-9c1c-5ea8f7f0b81b)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/bd7bd05e-8126-4920-8270-c954be1aed24)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/591b4031-580d-4507-927a-b2eb6ae58cb1)
