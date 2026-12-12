5. Stochastic rates
Back to contents

Summary
In your own words, the main ideas of the lesson. Short sentences are fine.
Stochastic rates are interest rates that change randomly over time. Each period can have a different interest rate, affecting the accumulated value of an investment. You may ask what is the difference between deterministic and stochastic rates? The difference is that for deterministic, the interest rate is fixed e.g. 5% per year whereas for stochastic it isn't fixed. 
A varying interest rate model:
Independent: one year's rate does not affect another year's rate.
Later, identically distributed: every year's rate has the same probability distribution.
Together, these assumptions are called i.i.d. Interest rates may be positively correlated across nearby years and their uncertainty may also increase further into the future.
The interest rate can change each year with each year's interest rate is modeled as a random variable.
## Growth of a single deposit ##

- A deposit grows by a different random interest rate each year.
- The accumulated value is the product of the yearly accumulation factors.
- The expected value depends on the mean interest rate.
- The variance also depends on the variability of interest rates.
- Greater interest rate uncertainty leads to greater uncertainty in the final accumulated value.

## Growth of regular deposits ##

- Additional deposits are made at regular intervals.
- Each new deposit is added to the existing accumulated value before interest is applied.
- The final value depends on both the deposit amounts and the sequence of interest rates.
- The expected accumulated value can be calculated recursively, year by year.
If the yearly accumulation factors are i.i.d. log-normal, then Sn is log-normally distributed. 
This follows because a logarithm of the product becomes a sum. \ln S_n=\sum_{i=0}^{n-1}\ln(1+R_i). A sum of independent normal random variables is also normally distributed.
In reality, interest rates may be positively correlated across nearby years. Their uncertainty may also increase further into the future.
 Stochastic rate models are often log-normally distributed and log-normal random variable is always positive because its natural logarithm follows a normal distribution.
- This makes the distribution useful for modelling positive accumulation factors.
- If yearly accumulation factors are independent and log-normally distributed, their product is also log-normally distributed.
- This allows probabilities of reaching a particular investment value to be calculated using the normal distribution.


My example
You place a deposit of £600 in 1 year's time for 1 year. The rate is R= 5% w.p. 0.6 and 2% w.p. 0.4. 
Find how much money you will have at the end of the deposit term, and its expected value, under each of the following conventions.
R is the continuously compounded rate, so that cash grows by a factor of Exp(R).
You end the year with 600e^0.05=630.76 and 600e^0.02=612.12
Expectation=600(0.4*1.020201 + 0.6*1.051271)=£623.31
R is the effective (spot) rate, so that cash grows by a factor of Exp(1+R).
The outcomes are £612 and £631. E=600(1+(0.4)(0.02)+(0.6)(0.05))=£622.80
Solved exercises
Exercise 1(from Exercise Sheet 5)
a) You place a deposit of £P
 in a year’s time for one year. Find how much money you will have at the end of the deposit term, and its expected value, under each of the following conventions.
R is the continuously compounded rate, so that cash grows by a factor of Exp(R)
As it is continuously compounded, you end the year with Pe^R so Pe^0.03=1.030455P (prob 0.3) and Pe^0.035=1.035620P (prob 0.7).
Hence, the expected rate is P((0.3*1.030455)+(0.7*1.035620))=1.034070P
b) R is the effective (spot) rate, so that cash grows by a factor of Exp(1+R)
You end the year with either 1.03P (probability 0.3) or 1.035P (probability 0.7).
E(P(1+R))=P(1+0.3(0.03)+0.7(0.035))=1.0335P
As 1+R is linear in R, this equals P(1+E(R)).


Exercise 2:
a) Take the same random interest rate R in exercise 1 and treat it as a continuously compounded annual rate, so that over one year a deposit grows by the factor exp(R). Find expected rate=0.3(0.03)+0.7(0.035)=0.0335=3.35%
b) exp(E(R))=e^0.0335=1.0340675
c) E(exp(R))= 0.3e^(0.03) + 0.7e^(0.035) = 1.0340702
d) E(exp(R)) is not the same as exp(E(R)) as e^x is convex, E(exp(R)) is greater than or equal to exp(E(R)) with equality only when $R$ is constant. So (c) is bigger than (b) with 1.0340702>1.0340675. Also, you can’t find the expected growth by plugging the expected rate into the growth formula. That shortcut works only when the growth factor is linear in R with 1+R for example.

Spreadsheet
05-StochasticRates.xlsx: With rates of 6%, 8% or 10%, the average rate is 7.8% and the expected value of £5,000 after 5 years is £7,286. Using the average rate in the formula only gives £7,279, so the expected value is slightly higher. what it does, which cells to change and what to look at. https://qmulprod-my.sharepoint.com/:x:/r/personal/te24740_qmul_ac_uk/_layouts/15/Doc.aspx?sourcedoc=%7B1A7B4562-513C-447C-AF94-D6D112A7037A%7D&file=05-StochasticRates%20(1)%20(1).xlsx&action=default&mobileredirect=true&wdslf=myfiles-c&wdwpf=t
