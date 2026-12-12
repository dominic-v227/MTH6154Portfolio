6. Equities and their derivatives
[Back to contents](../README.md)

## Summary
A share (or stock) represents a unit of ownership in a company. Shareholders own a proportion of the company and may receive dividends.

The total market value of a company's shares is its
Forward contracts are agreements between two parties to buy or sell an asset at a specified future date \(T\), for an agreed price \(F\). They are used to:
**Hedge:** reduce exposure to future price changes.
**Speculate:** take a position (long or short) based on expected future price movements.
A derivative gets its value from an underlying asset. An option gives the buyer the right, but not the obligation, to trade at a fixed strike price \(K\).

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
  £P0=3.01
  


## Solved exercises

### Exercise 1 (from Exercise Sheet 6)
Explain briefly what is meant by:
a) A forward contract: it's an agreement between to parties to buy or seell and underlying asset at a predetermined price (called the strike price) on a future date.
b) A European call option: European call option gives the buyer the right, but not the obligation, to buy an underlying asset at a predetermined price on a specified expiration date. The buyer pays a premium to purchase the option. It can only be exercised on the expiry date 
c) An American put option: gives the buyer the right, but not the obligation, to sell an underlying asset at a predetermined price at any time up to and including the expiration date.

### Exercise 3
Write down an expression of ‘put-call parity’ if interest is continuously-compounded.
'Put-call parity' is C-P=S(0)-D(T)K
For continuously compounded interest, D(T)=e^-rT so C-P=S(0)-Ke^-rT

## Spreadsheet

[06-Equitiesandtheirderivatives.xlsx](): With a strike price of £50, the call only makes a profit if the share ends above £56, and the put only if it ends below £46. The most you can lose on either option is the premium you paid. what it
does, which cells to change and what to look at. https://qmulprod-my.sharepoint.com/:x:/r/personal/te24740_qmul_ac_uk/_layouts/15/Doc.aspx?sourcedoc=%7BEFF74861-7D19-4533-B5D7-822FDB7A77B4%7D&file=06-EquitiesDerivatives%20(1).xlsx&action=default&mobileredirect=true&wdslf=myfiles-c&wdwpf=t
