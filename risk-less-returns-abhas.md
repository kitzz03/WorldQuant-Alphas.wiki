group=bucket(rank(cap),range="0.1,1,0.1");

mkt = group_sum(returns*cap,group)/group_sum(cap,group);

returns_avgreturns_ratio=ts_regression(vector_neut(returns,cap),mkt,20,rettype=2);

returns_avgreturns_ratio_std=ts_regression(vector_neut(returns,cap),mkt,20,rettype=8);

alpha = rank(returns_avgreturns_ratio/returns_avgreturns_ratio_std)*(1+ts_rank(sales,252))*(1+rank(vector_neut(capex,cap)));

x = trade_when(rank(cap)<0.7,alpha,-1);

ts_decay_exp_window(x,5,factor=0.5)


![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/d911fc8b-9a5b-4f90-8a85-fd5999ef4359)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/2669c47f-4bad-4caf-a90a-0edccc6c8907)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/ca95e070-e830-4a3b-a78c-9ce452690319)
