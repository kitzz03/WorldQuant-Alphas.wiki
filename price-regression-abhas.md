a=(close+open+high+low)/4;

group=bucket(ts_rank(cap,280),range="0.1667,1,0.1667");

b=ts_std_dev(a,20);

alpha=(zscore(ts_regression(a/b, ts_mean(a/b,20), 280, lag = 0, rettype = 6)));

x = group_rank(group_neutralize(-alpha,group),subindustry)*(1+0.25*rank(est_epsr/close));

y = jump_decay(x, 120, sensitivity=0.25, force=0.2);

if_else(y>0,y,x)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/67004452-4b98-402b-a7c9-9ad605391e6a)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/f916d6fa-0d75-47de-9894-ae6b86143c34)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/8c05d7bc-bd33-4931-8875-24ca04ee5968)
