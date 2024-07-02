group=bucket(rank(cap),range="0,1,0.1");

alpha=-ts_backfill(zscore(goodwill/sales),65)*(1+rank(fn_accrued_liab_a))*(1+rank(vector_neut(capex,cap)))*(1+rank(dividend/sharesout))*(1+rank(debt_st));

winsorize(alpha)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/f0f4c1b9-381c-478e-8b83-a5b5ff5bc8f5)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/11487f3f-8c87-44bc-b075-ac409044e8b2)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/81937731-a959-486e-9ee9-ea256c0d09e9)
