# group = bucket(rank(pcr_vol_120),range="0.1,1,0.1");
group = bucket(rank(cap),range="0.1,1,0.1"); 
alpha = group_neutralize(implied_volatility_call_120/parkinson_volatility_120,group);
trade_when(ts_rank(volume,20)>0.6,alpha,-1)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/fe0594f3-d581-447a-ab23-1fe19f1b47d4)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/53daed5c-1f4b-46ed-9471-db5e99be8286)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/5ea54abe-2be1-4c6d-ad76-27c47458963a)
