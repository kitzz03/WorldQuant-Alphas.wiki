group=bucket(rank(cap),range="0.05,1,0.05");

alpha=(1+rank(ts_decay_linear(volume/ts_sum(volume,252),20)))*(1+rank(ts_co_kurtosis(news_cap,returns,252)))*(1+rank(-ts_delta(open,5)));

beta=group_neutralize(alpha,group);

hump(beta,hump=0.00005)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/b290d0b9-e9f9-48d5-ba58-b83e91aae79f)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/2c4a3afc-0a3e-47ed-8bb1-20e267c5f54f)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/76e5f4e3-2257-4d4d-bc77-190a0af9662a)

 