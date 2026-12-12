# 4. Bonds

[Back to contents](../README.md)

## Summary
A bond is a debt security issued by a company or government to raise money. The investor receives fixed coupon payments and there is a face value at maturity. 
The main features are:
Issue price: the amount paid for the bond.
Face value: the amount repaid at maturity.
Coupon: regular interest payments.
Maturity: when the bond is repaid.
The price of a bond is the present value of its future cash flows. The bond price is the present value of all future coupon payments plus the final redemption payment at maturity.
Bond prices and market interest rates move in opposite directions. When market interest rates rise, newly issued bonds offer more attractive returns, making existing bonds with lower coupon payments less valuable. Therefore as bond price lowers, a more competitive yield is achieved. On the other hand, as market rates fall, bond prices increase.
The formula for a bond price is:
$$
P = \sum_{k=1}^{n} \frac{C}{(1+i)^k} + \frac{R}{(1+i)^n}
$$
This calculates the bond's price as the present value of all coupon payments plus the redemption payment. Above, C is coupon payment per period, R is redemption payment at maturity, n= number of coupon periods, i=yield per period and P=bond price. 
In your own words, the main ideas of the lesson. Short sentences are fine.

Maths is written between dollar signs. For example `$A = P(1+i)^n$` shows
as $A = P(1+i)^n$, and a displayed formula uses double dollars:

$$
\left(1+\frac{i^{(m)}}{m}\right)^m = 1+i
$$

## My example
Suppose that the no-arbitrage price of 500 zero-coupon bonds each with maturity 1 year is £410 and that the no-arbitrage price of 500 zero-coupon bonds each with maturity 3 years is £405. Calculate: the discount factors in years 1 and 3
for 1 year: DF(0,1)=bond price/face value=410/500=0.82 
for 3 year bonds: DF(0,3)= 405/500=0.81 so as the discount factor tells you how much £1 received in the future is worth today, £1 received in 1 year is worth £0.82 today and £1 received in 3 years is worth £0.81 today.


## Solved exercises

### Exercise 3 (from Exercise Sheet 4)
What is the connection between a zero coupon bond and the discount factor.
A zero coupon bond is a way of observing a discount factor for a specific maturity and a zero coupon bond pays no interest, pays a fixed price at face value and is purchased at present value. The formula for a discount factor (for its maturity) is the zero coupon bonds price divided by the face value. The discount factor can then be used to calculate the spot interest rate. 
### Exercise 6a
Suppose that the no-arbitrage price of 1,000 zero-coupon bonds each with maturity 1 year is £931 and that the no-arbitrage price of 1,000 zero-coupon bonds each with maturity 3 years is £785. Calculate the spot rates s1 and s2:
Using the formula for a spot rate: Sn=(FV/P)^1/n -1 and for a zero-coupon bond, P=FV/(1+sn)^n. SO, 931=1000,(1+s1)^1 s1=7.41%. For 785=1000/(1+s3)^3 and therefore s3=8.40%
### Exercise 6b
Calculate the 2 year forward rate f1,3: The 2 year forward rate is the interest rate agreed in the present for borrowing or investing between year 1 and year 3. THe relaionship between spot rates and a 2 year forward rate is and through rearranging to get (1+f1,3)^2 by itself, you get (1+s3)^3/(1+s1). For the last step, square root both sides and subtract by 1 to get ((1+s3)^3/(1+s1))^1/2 -1.


## Spreadsheet

[04-Bonds.xlsx](): With a 1.7% coupon and a 1.5% interest rate, the bond's price is £100,582, which is above its £100,000 face value because the coupon is higher than the interest rate. If you pay £100,000 for it, the yield is 1.7%, which is above 1.5%, so it's worth buying. Step 4 shows the price falling as the interest rate rises. what it
does, which cells to change and what to look at. https://qmulprod-my.sharepoint.com/:x:/r/personal/te24740_qmul_ac_uk/_layouts/15/Doc.aspx?sourcedoc=%7BC6D5E465-7296-4477-A953-FE36AED315DA%7D&file=04-Bonds%20(1).xlsx&action=default&mobileredirect=true&wdslf=myfiles-c&wdwpf=t
