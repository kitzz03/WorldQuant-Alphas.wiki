alpha=(zscore(cash_st/debt_st))*(1+ts_rank(cashflow,704))*(1+10*rank(est_sales/sharesout));  

group=bucket(rank(cap),range="0.1667,1,0.1667");

beta=hump(group_rank(group_neutralize(alpha,group),exchange),hump=0.001);

beta

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/34be6798-184d-4312-a80b-b1ff5c324b8b)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/26bc32de-8ec5-4e70-8185-ab09ad8bdf5a)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/b17ad81b-078a-4d17-8356-bad44c5051af)
