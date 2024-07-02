m_minus=ts_mean(close, 30)-ts_mean(close, 10);

delta=(ts_max(m_minus, 10)-m_minus)/(ts_max(m_minus, 10)-ts_min(m_minus, 10));

PCY=0.2*delta+0.8*ts_delay(delta, 1);

PCY_avg=ts_mean(PCY, 120);

PCY_no_drift = PCY-PCY_avg; 

signal = -(close)/vwap;

group=bucket(rank(cap),range='0.1,1,0.1');

alpha=trade_when (PCY_no_drift>ts_delay(PCY_no_drift, 1), signal,-1);

hump(group_neutralize(alpha,group),hump=0.0011)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/ca800cbc-bb50-4b41-92d1-87ad92b48627)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/b3f6c2c4-5e30-4a41-99ed-d423e7a2ee71)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/050a4672-7838-46a4-976c-4db8e2a6798d)

 