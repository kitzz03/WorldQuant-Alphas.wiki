group=bucket(rank(pv13_h_min24_500_sector),range="0.1,1,0.1");

GTS = -group_rank(ts_mean(est_tot_goodwill,252)/ts_mean(fnd6_cptmfmq_saleq,63),group) ;

x = GTS*rank(ts_delta(close,2))+0.5;

y = trade_when(days_from_last_change(rp_css_mna)>4,group_rank(signed_power(x,2.5),industry),-1)*(1+0.5*rank(-close/vwap))*log(volume);

ts_decay_exp_window(y^0.1,30,factor=0.99)


![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/59407d18-4411-4473-8d57-58de5112a525)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/97199c18-4475-4a24-a597-b0171eb5e3e2)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/ef5a548a-5cb4-4ca3-b089-0bcb5c3b2edc)
