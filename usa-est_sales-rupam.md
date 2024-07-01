alpha= -ts_zscore(enterprise_value/ebitda, 60);
group1=bucket(rank((est_sales/sharesout)*snt_social_value),range="0.1667,1,0.1667");
ranked_alpha=zscore(1+ts_zscore(group_neutralize(alpha,group1),820));
hump(ranked_alpha, hump=0.0014)
   
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/e4f849e2-1cc4-4675-bda4-d1bddc76ada9)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/ae3f3691-1984-4e30-989e-d7c4f10ead74) 
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/99a11c51-bc22-45bc-88eb-fbbde6dceefc)
