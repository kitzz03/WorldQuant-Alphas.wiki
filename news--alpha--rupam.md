avg_news = vec_avg(nws12_afterhsz_sl);
alpha=rank(ts_sum(avg_news, 504)) > 0.5 ? 1 : rank(-ts_delta(close, 3));
beta=signed_power(alpha-0.5,5);
group=bucket(rank(cap),range="0,1,0.1667");
zeta=group_zscore(group_neutralize(beta,group),industry);
# ts_weighted_decay(zeta,k=0.7);
a=signed_power(hump(zeta, hump=0.00025),1.5);
trade_when(rank(volume) >0.2 ,a,-1)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/f20f76ab-a433-4fd0-a2c7-af31b2776618)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/ecc116e6-51c0-460e-a7a9-43211098e173)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/67b02f20-3d17-4bcb-a4f8-d34ff224d8f4)

