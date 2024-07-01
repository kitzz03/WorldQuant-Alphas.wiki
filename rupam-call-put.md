alpha=trade_when(pcr_oi_1080 < 0.99 && rank(adv20)>0.3 && rank(ts_backfill(snt_buzz,252))>0.2,jump_decay(signed_power((implied_volatility_call_1080-implied_volatility_put_1080),1.5),20,sensitivity=0.2,force=0.3), -1);
beta=(hump(alpha,hump=0.0012));
group1=bucket(rank(parkinson_volatility_180),range="0,1,0.02");
group2=bucket(rank(cap),range="0,1,0.1");
# group_zscore(group_neutralize(beta,group),industry)
zeta=group_zscore(group_neutralize(beta,group1),group2);
tera=ts_decay_linear(zscore(zeta*log(volume*adv20)),5);
tera

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/2539bae4-c0c9-4ae5-8289-5bec24565773)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/dd01bb67-3fc4-4676-ad86-efcaf81066f6)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/96094465-3cd9-4321-a0c8-8bdab5a75779)
