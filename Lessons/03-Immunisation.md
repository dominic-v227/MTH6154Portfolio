# 3. Immunisation

[Back to contents](../README.md)

## Summary
Immunisation is a way of reducing the risk caused by changes in interest rates. Companies often have assets and liabilities and so if interest rates change, the present value of both can change. The aim is to structure these cash flows so that the company is less exposed to these changes.
mmunisation needs to satisy the 3 redington conditions:
1. **Zero-order immunisation:** The present value of assets must equal the present value of liabilities.

$$
V_A(r_0)=V_L(r_0)
$$

2. **First-order immunisation:** The effective durations of assets and liabilities must also be equal. This means their present values respond similarly to small changes in interest rates.

$$
v_A(r_0)=v_L(r_0)
$$

3. **Convexity condition:** The convexity of the assets must be greater than the convexity of the liabilities.

$$
c_A(r_0)>c_L(r_0)
$$

Convexity measures how the sensitivity of present value changes as interest rates move. 
Immunisation can be achieved using zero-coupon bonds. These bonds make a single payment at maturity, rather than regular coupon payments.
By choosing bonds with different maturity dates and amounts, an investor can match the present value and duration of their assets with their liabilities. The convexity condition is then checked to see whether Redington immunisation has been achieved.
In your own words, the main ideas of the lesson. Short sentences are fine.

Maths is written between dollar signs. For example `$A = P(1+i)^n$` shows
as $A = P(1+i)^n$, and a displayed formula uses double dollars:

$$
\left(1+\frac{i^{(m)}}{m}\right)^m = 1+i
$$

## My example
A company must pay £100,000 in 10 years. The interest rate is 5% compounded annually. It can invest in 5-year and 15-year zero coupon bonds. Find the portfolio that matches the PV and duration of the liability, and determine whether it Redington immunises the liability.
Solution: PV of the liability = 100,000v^10 = 61,391.33, and its mean term is 10. Let A and B be the PVs invested in the 5-year and 15-year bonds:
A+B=61,391.33
5A+15B=613,913.3
Through solving these 2 simultaneous equations, A=B=30,695.67. This is symmetric because 10 is exactly halfway between 5 and 15. The face values are 50,000 × 1.05⁵ = £63,814 for the 15-year bond and 50,000 × v⁵ = £39,176 for the 5-year bond. Through checking convexity, assets: 25A + 225B = 125 × 61,391.33 = 7,673,916. Liabilities: 100 × 61,391.33 = 6,139,133 and assets>liabilities, so we can achieve Redington immunisation. 

## Solved exercises

### Exercise 1(from Exercise Sheet 3)

### Exercise 6
Let V=1/1.1 
Let the 4-year bond have PV A and the 7-year bond have PV Bse conditions 1 and 2 to find the portfolio
A+B=24,487.55
4A+7B=111,107.75
Through solving simultaenous eqautions, A=20,101.70 and B=4,385.85. As face values, that is about £29,431 of the 4-year zero and £8,547 of the 7-year bond. This is the only portfolio of the 2 bonds that satisfies both conditions 1 and 2. 

Assets: 16A + 49B = 16(20,101.70) + 49(4,385.85) = 321,627.2 + 214,906.7 = 536,533.9

Liabilities: 541,285.1
Only one portfolio of 4-year and 7-year zero coupon bonds matches both the PV and the duration of the liabilities, and that portfolio has lower convexity than the liabilities. Therefore, we cannot achieve Redington immunisation.
 every year. The effective annual interest rate is 
4%. Calculate its present value if the first payment is in one year's time
As the first payment is received at the end of the first year, it's an ordinary perpetuity. The present value is calculated by dividing the annual payment by the effective annual interest rate through PV=C/R= £2500/0.04=£62,500. 
### Exercise 
Calculate its present value if the first payment is today
If the first payment is today, it is received immediately. Therefore, there's an extra payment today which is immediately payed (£2500)+62,500 from 4a. So, the present value=£65000.
### Exercise 4c
Calculate its present value if the first payment is in 10 year's time
In 10 year's time, the perpetuity has the same value as in 4a when calculated at the end of the 9th year. C/r always values a perpetuity one year before its first payment. This is due to the first pyament being received one year later so it must be discoutned 9 years back. So, PV= 62500/((1.04)^9)= £43,911.67
## Spreadsheet

[03-Immunisation.xlsx](): With Example 2.15, you need to buy £12,840 of the 2-year bond and £25,769 of the 7-year bond to match the PV and duration of the liabilities. The bonds' convexity is bigger than the liabilities', so they're immunised. Step 5 shows the surplus is zero at 8% and stays positive if the rate moves either way. what it
does, which cells to change and what to look at. https://qmulprod-my.sharepoint.com/:x:/r/personal/te24740_qmul_ac_uk/_layouts/15/Doc.aspx?sourcedoc=%7B77ECFA2C-88EE-4872-81C7-6C7BFAB24483%7D&file=03-Immunisation%20(2)%20(3).xlsx&action=default&mobileredirect=true&wdslf=myfiles-c&wdwpf=t

