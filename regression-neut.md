group=bucket(rank(cap),range="0,1,0.1");
alpha=regression_neut( ts_std_dev(group_normalize(snt_social_value*snt_buzz*log(volume)/snt_social_volume,densify(pv13_hierarchy_min2_focused_pureplay_3000_513_sector)) ,7) ,group);
beta=group_neutralize(winsorize(alpha),exchange);
ts_decay_exp_window(trade_when(ts_rank(volume,20)>0.5,beta,-1),5,factor=0.7)
# hump(alpha,hump=0.0001)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/017aa6c6-78ae-4dbf-b4d9-d400f51671ec)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/ef1bfe48-23b7-4a6a-bae9-08a9a466cc6b)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/28fd4580-7624-4d4c-ba51-b4f1ceee8627)
