# Welcome to the WorldQuant-Alphas wiki!

You can add the alpha expressions along with their graph, IS tests, and settings in this wiki.

All the alphas would be available in the right-hand side under the wiki page to view and edit.

Happy adding alphas!!

Here's a sample wiki code:

**<Your Alpha Code>**
group = bucket(rank(cap),range="0,1,0.1667");
m = regression_neut(ts_backfill(vec_avg(nws12_prez_4l),504)*ts_mean(log(volume),63)*(1+ts_rank(-debt_st,63))*(rank(ts_backfill(vec_avg(nws12_prez_1s),126))),ts_av_diff(close,63));
a = group_neutralize(trade_when(volume > adv20 , m , - 1),group);
trade_when(ts_rank(volume,5)>0.55  && rank(ts_backfill(vec_avg(nws12_mainz_range),252))<0.9,a,-1)

**<Graph of PnL>**
![Graph](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/8b31de5f-343e-4d5f-917b-57b97cf7adb0)

**<IS Testing Scores>**
![IS](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/e151d8ec-6f2c-4a7c-97c2-eba7f761d890)

**<Settings>**
![Settings](https://github.com/kitzz03/WorldQuant-Alphas/assets/122742809/23f707af-e6ee-49a4-8d7e-e39064bcbc62)

**NOTE:** Directly copy and paste your image.