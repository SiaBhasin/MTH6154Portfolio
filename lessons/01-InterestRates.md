# 1. Interest rates

[Back to contents](../README.md)

## Summary
Interest rates describe how the value of money changes over time. This lesson looks at how different compounding frequencies affect investment growth, how interest rates can be compared on an equivalent basis, how variable rates influence accumulation, and how inflation affects the purchasing power of money.

### 1.1 Interest rates and compounding
Under simple interest, interest is calculated only on the original principal, causing the accumulated investment value to increase linearly over time. 

$$A=P(1+rt)$$

where $P$ is the principal, $r$ is the annual interest rate, and $t$ is the investment period in years.

Unlike simple interest, compound interest is calculated on both the initial principal and previously accumulated interest.

$$A=P(1+\frac{r}{m})^{mt}$$

where $P$ is the principal, $r$ is the annual interest rate, $m$ is the number of compounding periods per year, and $t$ is the time in years.

#### Continuous compounding

As the frequency of compounding approaches infinity, accumulated investment value converges to:

$$\lim_{m\to\infty}P(1+\frac{r}{m})^{mt}=Pe^{rt}$$

Under continuous compounding:

$$A = Pe^{rt}$$

Continuous compounding represents the limiting case of increasingly frequent discrete compounding.

### 1.2 Nominal, effective and equivalent interest rates

#### Nominal and effective interest rates

The nominal annual interest rate is a quoted annual rate that does not incorporate the additional effect of compounding within the year. The effective rate takes compounding into account, giving a more accurate measure of the actual return earned over one year. 

The effective annual interest rate is calculated using:

$$r_{eff}=(1+\frac{r}{m})^m-1$$

For continuous compounding:

$$r_{eff}=e^r-1$$

For example, a nominal annual interest rate of 5% compounded monthly produces an effective annual rate of approximately 5.1162%. Effective rates therefore provide a consistent basis for comparing investments with different compounding frequencies.

#### Equivalent interest rates

Two nominal interest rates $r_1$ and $r_2$, with compounding frequencies $m_1$ and $m_2$, are equivalent if they generate the same effective annual return:

$$(1+\frac{r_1}{m_1})^{m_1}=(1+\frac{r_2}{m_2})^{m_2}$$

Rearranging to calculate the equivalent nominal interest rate:

$$r_2=m_2[(1+\frac{r_1}{m_1})^{\frac{m_1}{m_2}}-1]$$

Equivalent interest rates produce identical annual accumulation factors, despite differences in quoted rates and compounding frequencies.

### 1.3 Variable interest rates and the yield curve 

#### Instantaneous interest rates

Interest rates can increase or decrease over time due to changes in inflation, monetary policy and economic conditions. A variable interest rate is an interest rate that changes over time. The instantaneous interest rate, denoted by \(r(t)\), is the continuously compounded interest rate at a particular moment in time, \(t\).

The investment value evolves according to:

$$P'(t)=P(t)r(t)$$

Solving this differential equation gives:

$$P(t)=P(0)e^{\int_0^t r(u)\,du}$$

The accumulated value formula allows us to calculate the future value of an investment when the interest rate changes over time and interest is compounded continuously.

The integral captures the cumulative effect of the instantaneous interest rate over the investment period. Graphically, it represents the area under the instantaneous interest rate curve. When the rate is constant, this expression reduces to the standard continuous compounding formula.

#### The yield curve

The yield curve describes the average continuously compounded instantaneous interest rate from the present to each possible investment maturity, denoted by \(\bar r(t)\): 

$$\bar{r}(t)=\frac{1}{t}\int_0^t r(u)\,du$$

Using the yield curve, the accumulated value can also be expressed as:

$$P(t)=P(0)e^{\bar{r}(t)t}$$

The corresponding effective annual interest rate is:

$$r_{eff}(t)=e^{\bar{r}(t)}-1$$

For example, if the instantaneous rate is 3% during the first year and 5% during the second year, $$\bar{r}(2)=\frac{0.03+0.05}{2}=4\%$$, the equivalent two year continuously compounded yield is 4%.

Unlike constant interest rates, the equivalent yield may differ across investment maturities.

### 1.4 Inflation and real interest rates 

#### Inflation 

Inflation reduces the purchasing power of money. For example, suppose your savings increase from £100 to £105, but the price of a basket of goods increases from £100 to £108. Although you have more money than before, you can no longer afford the same basket of goods. Therefore, your nominal wealth has increased, but your real wealth has decreased.

#### Real interest rate 

The real interest rate measures the percentage change in the purchasing power of an investment after accounting for inflation.

Let \(r_{eff}\) represent the effective annual interest rate and \(r_{inf}\) represent the annual inflation rate:

$$1+r_a=\frac{1+r_{eff}}{1+r_{inf}}$$

Rearranging: 

$$r_a=\frac{r_{eff}-r_{inf}}{1+r_{inf}}$$

For relatively low inflation rates:

$$r_a\approx r_{eff}-r_{inf}$$

## My example

A university student plans to move out after finishing their degree of three years and wants to invest their current savings to help cover the rent. They are considering two savings accounts:
|                        | Account A | Account B |
|------------------------|-----------|-----------|
| Initial investment     | £5,000    | £5,000    |
| Nominal annual interest rate | 4.60% | 4.50%    |
| Compounding frequency  | Quarterly | Continuously |
| Investment period      | 3 years   | 3 years   |

The student has a savings target of £6,500, and annual inflation is assumed to remain constant at 2.5%.

Questions to investigate:

(a) Calculate the accumulated value of each investment after three years.

Account A

Using the discrete compound interest formula:
$$A=P(1+\frac{r}{m})^{mt}$$

Where:
- $P=5000$ (initial investment)
- $r=0.046$ (nominal annual interest rate)
- $m=4$ (quarterly compounding)
- $t=3$ (investment period in years)

Substituting these values into the formula:

$$A_A=5000(1+\frac{0.046}{4})^{4\times3}$$

$$A_A=5000(1.0115)^{12}$$

$$A_A\approx\text{£}5,735.36$$

Account B

Using the continuous compounding formula:

$$A=Pe^{rt}$$

$$A_B=5000e^{0.045\times3}$$

$$A_B=5000e^{0.135}$$

$$A_B\approx\text{£}5,722.68$$

The difference in accumulated investment value is:
$$A_A-A_B=5735.36-5722.68=\text{£}12.68$$

Account A generates approximately £12.68 more accumulated wealth over the three years.

(b) Calculate the effective annual interest rate for both accounts and determine which offers the higher return.

Account A

$$r_{eff,A}=(1+\frac{0.046}{4})^4-1$$

$$r_{eff,A}=(1.0115)^4-1$$

$$r_{eff,A}\approx0.0467996$$

$$r_{eff,A}\approx4.6800\%$$

Account B

$$r_{eff,B}=e^{0.045}-1$$

$$r_{eff,B}\approx0.0460279$$

$$r_{eff,B}\approx4.6028\%$$

Account A provides a higher effective annual interest rate despite compounding less frequently.

(c) Calculate the equivalent nominal interest rate.

To calculate the nominal annual interest rate Account A would need to offer to match Account B, need to equal their annual accumulation factors: 

$$(1+\frac{r_A}{4})^4=e^{0.045}$$

$$1+\frac{r_A}{4}=e^{\frac{0.045}{4}}$$

$$\frac{r_A}{4}=e^{\frac{0.045}{4}}-1$$

$$\frac{r_A}{4}=e^{\frac{0.045}{4}}-1$$

$$r_A\approx0.0452541$$

Account A would need to offer a nominal annual interest rate of approximately 4.5254%, compounded quarterly, to generate the same effective annual return as Account B.

(d) Calculate the time required to reach the savings target.
Account A

$$6500=5000(1+\frac{0.046}{4})^{4t}$$

$$1.3=(1.0115)^{4t}$$

$$\ln(1.3)=4t\ln(1.0115)$$

$$t=\frac{\ln(1.3)}{4\ln(1.0115)}$$

$$t\approx5.7363\text{ years}$$

Account B 

$$6500=5000e^{0.045t}$$

$$1.3=e^{0.045t}$$

$$\ln(1.3)=0.045t$$

$$t=\frac{\ln(1.3)}{0.045}$$

$$t\approx5.8303\text{ years}$$

Neither account achieves the £6,500 savings target within three years. However, Account A reaches the target sooner in 5.74 years.

(e) Calculate the real effective annual interest rate.

Using this formula: $$r_a=\frac{r_{eff}-r_{inf}}{1+r_{inf}}$$

Account A

$$r_{a,A}=\frac{0.0467996-0.025}{1+0.025}$$

$$r_{a,A}=\frac{0.0217996}{1.025}$$

$$r_{a,A}\approx2.1268\%$$

Account B

$$r_{a,B}=\frac{0.04602786-0.025}{1+0.025}$$

$$r_{a,B}=\frac{0.02102786}{1.025}$$

$$r_{a,B}\approx2.0515\%$$

Both accounts have positive real effective annual interest rates, indicating an increase in purchasing power.

(f) Based on the calculations, which account should the student choose and why?

Account A is the better option as it offers a higher effective annual interest rate, resulting in a greater final investment value and real return. Although Account B compounds continuously, its lower quoted interest rate makes it less competitive. Both accounts earn returns above inflation, increasing the purchasing power of the student's savings. However, neither reaches the £6,500 target within three years, so the student would need to save more or invest for longer.

## Solved exercises

### Exercise 1.6 

**Question**

Credit card company A charges a 23.4% nominal rate compounded daily, credit card company B charges a 23.5% nominal rate compounded monthly, and credit card company C charges a 24.2% nominal rate compounded annually. Which company offers the best deal?

**Solution**

Although company A has the lowest nominal interest rate, it compounds interest more frequently. Just comparing nominal interest rates can be misleading and is insufficient.

To compare,calculate the effective annual interest rate using:

$$r_{eff}=(1+\frac{r}{m})^m-1$$

Company A with daily compounding:

Using $r=0.234$ and $m=365$:

$$r_{eff,B}=(1+\frac{0.235}{12})^{12}-1$$

$$r_{eff,B}\approx0.26203887$$

$$r_{eff,B}\approx26.2039\%$$

Company B with monthly compounding

Using $r=0.235$ and $m=12$:

$$r_{eff}=(1+\frac{0.235}{12})^{12}-1$$

$$r_{eff}\=0.26202887$$

$$r_{eff}\approx26.20\%$$

Company C with annual compounding

Using $r=0.242$ and $m=1$:

$$r_{eff,C}=(1+\frac{0.242}{1})^1-1$$

$$r_{eff,C}=0.242$$

$$r_{eff,C}=24.2000\%$$

Since interest is compounded only once per year, the nominal interest rate and the effective annual interest rate are equal.

- Company A: 26.35%
- Company B: 26.21%
- Company C: 24.20%

Company C offers the best deal because it has the lowest effective annual interest rate of 24.20%. Despite having the highest nominal interest rate, company C has the lowest borrowing cost as interest is compounded less frequently.

### Exercise 1.10 

**Question**

Derive a formula that expresses a nominal interest rate $r_n$ compounded $n$ times a year in terms of a nominal interest rate $r_m$ compounded $m$ times a year, assuming that both give rise to the same effective interest rate.

**Solution**

Since the two nominal rates are equivalent, they must produce the same effective annual accumulation factor. 
$$(1+\frac{r_n}{n})^n-1=(1+\frac{r_m}{m})^m-1$$

Adding 1 to both sides:

$$(1+\frac{r_n}{n})^n=(1+\frac{r_m}{m})^m$$

Taking the nth root of both sides:

$$((1+\frac{r_n}{n})^n)^{\frac{1}{n}}=((1+\frac{r_m}{m})^m)^{\frac{1}{n}}$$

Simplifying:

$$1+\frac{r_n}{n}=(1+\frac{r_m}{m})^{\frac{m}{n}}$$

Subtracting 1 from both sides:

$$\frac{r_n}{n}=(1+\frac{r_m}{m})^{\frac{m}{n}}-1$$

Multiplying both sides by $n$ to make $r_n$ the subject:

$$r_n=n [(1+\frac{r_m}{m})^{\frac{m}{n}}-1]$$

Therefore, the equivalent nominal interest rate compounded $n$ times per year is given by: 

$$r_n=n[(1+\frac{r_m}{m})^{\frac{m}{n}}-1]$$

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx)

- **What it does:** Compares savings accounts, calculates nominal, effective and real interest rates, and shows investment growth under different compounding methods and variable interest rates.
- **Which cells to change:** Edit the blue input cells to adjust the initial investment, interest rates, compounding frequency, investment period, inflation rate and savings target.
- **What to look at:** Compare the final investment values, effective annual returns, purchasing power and time required to reach the savings target. The charts illustrate the effects of compounding and changing interest rates, the validation checks confirm the accuracy of the calculations.
