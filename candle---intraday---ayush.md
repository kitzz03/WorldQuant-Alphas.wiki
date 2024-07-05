candle_up = high - max(open, close);

std_candle_up = candle_up/ts_mean(candle_up, 5);

ret_oc = close/open-1;

ret_co = open/ts_delay(close,1)-1; 

y =log(adv20);

z=log(volume);

treat=ret_co>0;
threat=ret_co<0;

bleh =ret_oc<0;

bruh =ret_oc>0;

NR = ts_mean(treat&&bleh?y:0,185);

PR = ts_mean(threat&&bruh?y:0,185);

P= ts_mean(treat&&bruh?y:0,185);

N= ts_mean(threat&&bleh?y:0,185);

a = -rank(ts_std_dev(std_candle_up, 20))*z;

b = rank(ts_max(close,5)-close)*z;

group = bucket(rank(cap),range='0,1,0.1');

alpha=group_rank(NR,group)+group_rank(-PR,group)+group_rank(P,group) + group_rank(-N,group) + group_rank(a,group)+group_rank(b,group);

cae = trade_when(1,close,-1);

trade_when(1,(alpha)^5,abs(close-cae)/cae>0.17)

![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/a22e356a-6bac-4587-b916-1e62dcb33176)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/a3960717-78b7-40a6-a095-5ad4a9776791)
![image](https://github.com/kitzz03/WorldQuant-Alphas/assets/97734586/88a37d40-80c5-47fb-ad7b-2cc2df953196)


