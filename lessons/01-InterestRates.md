# 1. Interest rates

[Back to contents](../README.md)

## Summary

### 1.1 Interest rates and compounding
An interest rate tells us how much money is earned from saving or investing, or how much extra money someone must pay when borrowing.

Compound interest allows an investment to grow over time, as interest is calculated on both the initial amount known as the principal and interest accumulated in previous periods. The frequency of compounding affects the final value of the investment, the investment grows at an increasing rate over time, assuming a constant positive interest rate. Compounding can occur annually ($m=1$), semi-annually ($m=2$), quarterly ($m=4$) or monthly ($m=12$).

For example, suppose you invest £1,000 at 5% interest compounded annually.
- After the first year, you have £1,050.
- In the second year, interest is calculated on £1,050 rather than the original £1,000.

This means the balance grows faster over time because previously earned interest also earns interest.

The accumulated value of an investment can be calculated using:

$$A=P(1+\frac{r}{m})^{mt}$$

where $P$ is the principal, $r$ is the annual interest rate, $m$ is the number of compounding periods per year, and $t$ is the time in years.

Continuous compounding takes this a step further by considering what happens when interest is added increasingly frequently. As the number of compounding periods approaches infinity, the accumulated value approaches a limit given by:

$$A = Pe^{rt}$$

where $e$ is Euler's number (approximately 2.71828), while $P$, $r$ and $t$ have the same meanings as before. For a fixed positive nominal interest rate, continuous compounding gives the highest accumulated value in the limit, compared with compounding at a finite number of intervals.

### 1.2 Nominal, effective and equivalent interest rates
A nominal interest rate is the annual rate advertised by a bank or lender. However, it does not fully account for how often interest is added. The effective rate takes compounding into account, giving a more accurate measure of the actual return earned over one year. This makes effective rates particularly useful when comparing investments with different compounding frequencies.

The effective annual interest rate is calculated using:

$$r_{eff}=(1+\frac{r}{m})^m-1$$

where $r$ is the nominal interest rate and $m$ is the number of compounding periods per year.

For continuous compounding:

$$r_{eff}=e^r-1$$

Equivalent interest rates are rates quoted using different compounding frequencies that produce the same effective annual return.
Two nominal rates r1 and r2, with compounding frequencies {m_1} and {m_2}, are equivalent when:

$$(1+\frac{r_1}{m_1})^{m_1}=(1+\frac{r_2}{m_2})^{m_2}$$

### 1.3 Variable interest rates and the yield curve 

So far, we have assumed that interest rates remain constant throughout an investment period. However, in reality, interest rates can increase or decrease over time due to changes in inflation, monetary policy and economic conditions.

A variable interest rate is an interest rate that changes over time.

The instantaneous interest rate, denoted by \(r(t)\), is the continuously compounded interest rate at a particular moment in time, \(t\).

The rate at which an investment grows depends on both its current value, \(P(t)\) and the instantaneous interest rate, \(r(t)\). This relationship can be expressed using the differential equation: 

$$P'(t)=P(t)r(t)$$

The accumulated value formula allows us to calculate the future value of an investment when the interest rate changes over time and interest is compounded continuously.
$$P(t)=P(0)e^{\int_0^t r(u)du}$$
The variable \(u\) is simply a dummy variable of integration. It allows us to distinguish between the time being integrated over and the final time \(t\). The integral represents the accumulated continuously compounded interest rate over the entire investment period. Graphically, it represents the area under the instantaneous interest rate curve.

In the special case that the interest rate is constant, \[r(t)=r\], r does not change with time. Substituting this into the accumulated value formula gives the standard continuous compounding formula introduced in Section 1.1. 

With interest rates changing over time, it can be useful to calculate a single average interest rate for the entire investment period. In this model, the yield curve describes the average continuously compounded instantaneous interest rate from the present to each possible investment maturity, denoted by \(\bar r(t)\). It is calculated by integrating the instantaneous interest rate and dividing by the length of the investment period:

$$\bar{r}(t)=\frac{1}{t}\int_0^t r(u)du$$ 

The yield is the constant continuously compounded interest rate that would produce exactly the same final investment value as the variable interest rate.

Using the yield curve, the accumulated value can also be expressed as:

$$P(t)=P(0)e^{\bar{r}(t)t}$$

Effective annual interest rate
The effective annual interest rate measures the equivalent percentage return earned per year after accounting for compounding.

For an investment period of \(T\) years: 

$$r_{eff}(T)=e^{\bar{r}(T)}-1$$

Unlike the case of a constant interest rate, the effective annual rate depends on the length of the investment period.

### 1.4 Inflation and real interest rates 

## My example

A university student plans to move out after finishing their degree of three years and wants to invest their current savings to help cover the rent. They are considering two savings accounts:
|                        | Account A | Account B |
|------------------------|-----------|-----------|
| Initial investment     | £5,000    | £5,000    |
| Nominal annual interest rate | 4.6% | 4.5%    |
| Compounding frequency  | Quarterly | Continuously |
| Investment period      | 4 years   |

The student has a savings target of £6,500, and annual inflation is assumed to remain constant at 2.5%.

Questions to investigate:

(a) Calculate the accumulated value of each investment after three years.
Using the compound interest formula:

$$A=P\left(1+\frac{r}{m}\right)^{mt}$$

Where:
- $P=5000$ (initial investment)
- $r=0.046$ (nominal annual interest rate)
- $m=4$ (quarterly compounding)
- $t=3$ (investment period in years)

Substituting these values into the formula:

$$A=5000\left(1+\frac{0.046}{4}\right)^{4\times3}$$

$$A=5000(1.0115)^{12}$$

$$A=\text{£...}$$

(b) Calculate the effective annual interest rate for both accounts and determine which offers the higher return.

(c) Calculate the nominal annual interest rate Account A would need to offer to be equivalent to Account B.

(d) Determine how long it would take to reach the savings target of £6,500 using each account.

(e) Calculate the real effective annual interest rate for both accounts after accounting for inflation.

(f) Based on the calculations, which account should the student choose and why?
## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
