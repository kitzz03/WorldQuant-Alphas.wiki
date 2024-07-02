a=ts_mean(fn_oth_income_loss_fx_transaction_and_tax_translation_adj_a,252) ;

alpha=a * (log(adv20));

beta=rank(zscore(alpha));

c1=signed_power(beta-0.5,6);

p1=ts_decay_linear(c1,10);

tp=beta * rank(-returns * open);

c2=signed_power(tp-0.5,6);

p2=hump(ts_decay_linear(c2,10),hump=0.001);

exp(p1+p2)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/74395be8-1023-4d85-b731-d00e221cb3c5)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/63639279-7f14-4499-9f80-45d4e0f48398)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97735230/e5034f9f-7c1c-45c8-bbaf-3abcfdc248f5)
