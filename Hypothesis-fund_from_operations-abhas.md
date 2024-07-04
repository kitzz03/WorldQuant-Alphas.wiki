a = (ts_rank(fnd6_fopo/debt_lt,252)); 

group=bucket(rank(cap),range="0.1,1,0.1");

b = 1+ts_rank(operating_income-operating_expense,63);

a*(group_rank(b,exchange))


**Hypothesis**
Companies that generate high income from operations compared to their debt, may do well in the future

Datasets used:
fnd6_fopo : Funds from operations
dbt_lt: Long Term Total Debt
operating_income: Quaterly operating income after depreciation
operating_expense: Quaterly operating expense

Answers to questions by judges:
How do we know data is quaterly generated: We can see the turnover chart of the fundamental and it contains spikes every quarter