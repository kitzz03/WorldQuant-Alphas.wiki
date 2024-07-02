turn = volume/sharesout;

turn20 = rank(regression_neut(-ts_mean(turn,20), cap));

STR = (regression_neut(-ts_std_dev(turn,20),cap));

UTR = STR+ turn20*(STR/(1+abs (STR)));

a = regression_neut(regression_neut(regression_neut(sign(UTR)*power(abs(UTR), 0.5), turn20), adv20),ts_delta(mdl175_retainedearnings/ sharesout, 252)) ;

group = bucket(rank(cap) , range = '0,1,0.2');

b = group_neutralize(group_rank(a , exchange)*log(adv20)*(1+rank(ts_mean(returns,63))),group);

c = ts_decay_exp_window(b ,5, factor = 0.9) ; 

rank(c)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/6bbdc2b2-6aba-411b-b463-6366da56bb07)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/6a547433-5864-47b6-a227-198e396a4c22)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/dc2eaf58-737b-45a8-8b77-ad0c21900088)
