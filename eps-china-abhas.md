x =rank(ts_delta(mdl175_spe, 63) / ts_std_dev(ts_delta(mdl175_spe, 63), 126))*ts_rank(sales,63)*(ts_rank(-debt_lt,63));

y= regression_neut(regression_neut(x,ts_delta(close,378)),ts_mean(log(volume),20));

signed_power(y-0.5,5)


![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/2e95d385-4926-4e96-b40e-66793164bff9)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/0c98917d-fe33-418b-bff2-108c332ab252)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/0dad8a96-147f-4b1b-be80-9cae8a632ca0)
