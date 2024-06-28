rt=power(fnd6_intc,3);
b=ts_mean(rt,22);
o=ts_std_dev(rt,12);
drt=-(ts_delta(b-rt,20)/22)+o * ts_delta(sqrt(rt),8)/8 * quantile(returns,driver=gaussian,sigma=1);
group=bucket(rank(cap),range="0.1,1,0.1");
alpha=group_backfill(group_rank(drt,industry),group,500);
# beta=trade_when(volume>adv20,alpha,-1);
# alpha
hump(alpha,hump=0.000009)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/2324b878-c24d-47d6-a933-9c979d84b4b0)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/19fddfd1-f2bb-4e9c-9238-8d10134b53a9)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/2fa50b46-a829-4b8c-835a-6f09de2bbfa3)
