# 1. Interest rates

[Back to contents](../README.md)

## Summary

In your own words, the main ideas of the lesson. Short sentences are fine.

Maths is written between dollar signs. For example `$A = P(1+i)^n$` shows
as $A = P(1+i)^n$, and a displayed formula uses double dollars:
With compound interest, the interest is earned on both the original interest and accumulated interest. 
The actual percentage increase in an investment over one year, accounting for compounding.
The formula for compound interest is:
$$
FV = PV(1+r)^n
$$


Useful for comparing investments with different compounding frequencies.
Continuous compounding assumes interest is compounded continuously rather than at fixed intervals.
The formula for these continuous compounding rates is 
$$
FV=PVe^rt
$$
Also for converting continuous rates into effective annual rates, the formula is 
$$
EAR=e^r -1
$$


$$
\left(1+\frac{i^{(m)}}{m}\right)^m = 1+i
$$

## My example
A bank advertises a nominal annual interest rate of 8%, compounded quarterly. What is the effective annual interest rate?
solution: The formula is reff=(1+r/n)^n-1 so using r=0.8 and n=4 in this case, (1+0.08/4)^4 -1=0.0824=8.24%

.

## Solved exercises

### Exercise 1(from Exercise Sheet 1)
a) Suppose you put £700 in a bank account with nominal interest rate 3%.
How much money will be in the bank account three years from now if the interest is compounded annually?
Using the formula A= P(1+r/n)^nt with n=1, r=0.03, t=3 and P=700, A=700(1+0.03)^3= £764.91
b) How much money will be in the bank account three years from now if the interest is compounded monthly?
Using the same formula in part a, n=12 so 700(1+0.03/12)^36=£765.41
c) How much money will be in the bank account three years from now if the interest is compounded semi-annually?
From the same formula, this time n=2: A=700(1+0.03/2)^6=£765.84
d) How much money will be in the bank account three years from now if the interest is compounded continuously
Using a different formula in A=Pe^rt, A=700e^0.03*3=£765.92
e)Find the effective interest rates reff (effective rate)
 for each case
 i) reff= (1+0.03)-1=0.03 as for one year you use the formula from part a and subtract P from it and divide it all by P
 ii) reff=(1+0.03/12)^12 -1= 0.0304 as for one year you use the formula from part a and subtract P from it and divide it all by P
 iii) reff=(1+0.03/2)^2 -1= 0.0302 as for one year you use the formula from part a and subtract P from it and divide it all by P
 iv) (Pe^r-P)/P= e^r-1=e^0.03-1=0.0305 as the effective annual rate for continuous compounding is e^r-1
f) Suppose the inflation rate (rimf) is 2%. Calculate the ‘inflation adjusted interest rate’ for each case 
for a) The inflation-adjusted interest rate (ra) is
$$
ra=(reff-rimf)/(1+rimf)=0.980% 
$$
for b) ra=(reff-rimf)/(1+rimf)=1.02%
for c) ra=(reff-rimf)/(1+rimf)=1.00%
for d) ra=(reff-rimf)/(1+rimf)=1.03%
From part a, 
g) Suppose interest is compounded semi-annually.How long will it take for the bank balance to grow to £1000? 
For this part, you need to work out the time t when the formula A= P(1+r/n)^nt=£1000  by taking logs,In(1000/700)=2tln(1.015) t=11.98 so round up to get 12 years

## Spreadsheet

[01-InterestRates.xlsx](https://qmulprod-my.sharepoint.com/:x:/r/personal/te24740_qmul_ac_uk/_layouts/15/doc2.aspx?sourcedoc=%7B9549C809-BF0F-4D3B-B142-4DFFE747A269%7D&file=Book.xlsx&action=editNew&mobileredirect=true&wdPreviousSession=5f7de5b3-3640-46b8-a935-9c56a9773d31&wdPreviousSessionSrc=AppHomeWeb) what it
does, which cells to change and what to look at. With 18% compounded monthly, £1,000 grows to £1,195.62, so the effective rate is 19.56%, not 18%. Step 3 shows the effective rate going up the more often it's compounded. The chart in Step 4 shows simple interest growing in a straight line, while compound and continuous interest curve upwards.
