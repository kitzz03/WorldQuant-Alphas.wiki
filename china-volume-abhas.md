group = bucket(rank(cap),range ='0.1,1,0.1');

alpha=trade_when(volume>=0.5*adv20 ,group_rank(mdl175_grossprofit/(mdl175_02dtsvt),group),abs(returns)>=0.15); 

clamp(exp(exp(alpha)), lower = 0, upper = 0.25, inverse = True, mask = 0);

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/fc0bd967-9284-48c3-b02c-0c57142c25a9)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/ccdc67e1-14c7-4ba1-acfa-e8855016727a)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/7cb2226e-da51-4894-b1fc-1f86a71d2214)
