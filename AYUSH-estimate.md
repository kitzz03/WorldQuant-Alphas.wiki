b=open;

a = (1+rank(ts_rank(est_epsr/b,60)))*(1+rank(ts_rank(est_sales/sharesout,60)));

group = bucket(rank(cap), range = "0.1667,1,0.1667"); 

group_rank(group_neutralize(a,group),group)    

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/b3acab3f-7d1a-48e5-9562-0eb877849ff1)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/6631702c-054b-4409-a6bf-4c4979652919)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/c58d4ffb-60b0-4222-b0c5-e3ad00ec838c)
