Equities and their derivatives
[Back to contents](../README.md)

## Summary
A share (or stock) represents a unit of ownership in a company. Shareholders own a proportion of the company and may receive dividends.

The total market value of a company's shares is its
Forward contracts are agreements between two parties to buy or sell an asset at a specified future date \(T\), for an agreed price \(F\). They are used to:
**Hedge:** reduce exposure to future price changes.
**Speculate:** take a position (long or short) based on expected future price movements.
A **derivative** gets its value from an underlying asset. An option gives the buyer the right, but not the obligation, to trade at a fixed strike price \(K\).

**Call:** right to buy.
**Put:** right to sell.
**European:** exercise only at expiry.
**American:** can exercise before expiry.
**Put-call parity** links European call and put prices:

$$
C-P=S(0)-D(T)K
$$

The **no-arbitrage principle** means there should be no way to guarantee a profit without risk. The arbitrage theorem says either an arbitrage opportunity exists or a risk-neutral probability distribution exists, but not both.

Risk-neutral probabilities are not real-world probabilities. They are chosen so that the expected profit from a fair bet is zero. For bookmaker odds \(o_i\), the implied probability is:

$$
\tilde p_i=\frac{1}{1+o_i}
$$

These probabilities must be positive and sum to one.

Under risk-neutral pricing, an asset's current price equals its discounted expected future value:

$$
S(0)=D(T)\tilde{\mathbb E}[S(T)]
$$

For European options:

$$
\boxed{V(0)=D(T)\tilde{\mathbb E}[V(T)]}
$$




Maths is written between dollar signs. For example `$A = P(1+i)^n$` shows
as $A = P(1+i)^n$, and a displayed formula uses double dollars:

$$
\left(1+\frac{i^{(m)}}{m}\right)^m = 1+i
$$

## My example
Suppose a European call and put option have the following characteristics:
- Current share price: (S0=£100)
- Strike price: (K=£105)
- Risk-free interest rate: (r=5%) (continuously compounded)
- Time to maturity: (T=2) years
- Call option price: (C0=£8)
Calculate the price of the European put option
C-P0=S(0)-Ke^-rT is the formula that needs to be used
8-P0=100-105e^-0.1
 8-P0=100-95.0082
  P0=3.01
  


## Solved exercises

### Exercise 1 (from Exercise Sheet 6)
You buy a car with a loan of 
£12,000, to be repaid in 36 equal monthly instalments, the first one in a month’s time. The interest rate is 
6%, compounded monthly. Calculate the monthly instalment.
Firstly, as the interest rate is compounded monthly, you need to convert to the monthly rate. 6% is the the nominal annual rate. Knowing this, the effective monthly rate is: i=0.06/12=0.005. Therefore, the monthly discount factor= 1/1+i=\(\beta\). The present value is P=\(\beta\)+P**^2+...P**^36 which is a geometric series. P=the (first ratio- last discount monthly factor*ratio)/(1-ratio). This is equal to 12000=P((\beta\)-\(\beta\)^37)/(1-\(\beta\) To make P the subject: P=12000(1-\(\beta\))/(\(\beta\)=\(\beta\)^37) Subbing in \(\beta\)=1/1-0.005: P=£365.06=montly installment
### Exercise 3
Write down an expression of ‘put-call parity’ if interest is continuously-compounded.
'Put-call parity' is C-P=S(0)-D(T)K
FIr continuousky ocmpounded interst, D(T)=e^-rT so C-P=S(0)-Ke^-rT
### Exercise 4b
Calculate its present value if the first payment is today
If the first payment is today, it is received immediately. Therefore, there's an extra payment today which is immediately payed (£2500)+62,500 from 4a. So, the present value=£65000.
### Exercise 4c
Calculate its present value if the first payment is in 10 year's time
In 10 year's time, the perpetuity has the same value as in 4a when calculated at the end of the 9th year. C/r always values a perpetuity one year before its first payment. This is due to the first pyament being received one year later so it must be discoutned 9 years back. So, PV= 62500/((1.04)^9)= £43,911.67
## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
