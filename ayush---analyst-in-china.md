a = vector_neut((rank(mdl175_darev)),(1+rank(mdl175_moneyflow20)))*(1+rank(mdl175_beta20)); 

group = bucket(rank(cap) , range = '0,1,0.25');

c = group_neutralize(a,group);

d = ts_decay_exp_window(c,10, factor = 0.2);
d
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/f42987ee-1e00-4242-992c-6cbc6a531ca0)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/36644c95-b7f4-4700-ad14-edda1970dce8)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/5358a497-34da-46cd-a81c-0537038e650e)

