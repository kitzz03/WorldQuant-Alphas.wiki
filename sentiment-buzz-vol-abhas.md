sent_vol = vec_sum(scl12_alltype_buzzvec); 

a = trade_when(rank(sent_vol)>0.94 , (-zscore(-snt_buzz_bfl)*ts_zscore(sent_vol,5)), -1);

hump(a,hump=0.0032)


![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/8cd91845-aaf6-484d-803b-6427c63d7616)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/c040c238-b804-4254-aa4b-8c8461b87dae)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/e1ef2fd9-6d72-4471-99ae-a215a198523a)
