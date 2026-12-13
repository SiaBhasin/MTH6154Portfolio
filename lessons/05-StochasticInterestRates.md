# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary

In previous lectures, interest rates were assumed to be deterministic, they were known in advance.  Stochastic interest rate models account for uncertainty by treating interest rates as random variables. Rather than calculating a single future balance, these models allow us to calculate expected investment values.

### 5.1 A fixed interest rate model 

In the fixed interest rate model, the interest rate is initially uncertain but remains constant once selected. For an initial investment of $P$, a random annual effective interest rate $R$ and an investment period of $n$ years:

$$A_n=P(1+R)^n$$

The expected accumulated value is:

$$\mathbb{E}(A_n)=P\mathbb{E}((1+R)^n)$$

If the possible interest rates are $r_i$, with corresponding probabilities $p_i$:

$$\mathbb{E}(A_n)=P\sum_{i=1}^{m}p_i(1+r_i)^n$$

#### Jensen's inequality 

The expected accumulated value cannot be calculated by substituting the expected interest rate into the accumulation formula. For $n\geq2$ and $R>-1$, Jensen's inequality gives:

$$\mathbb{E}((1+R)^n)\geq(1+\mathbb{E}(R))^n$$

This is because compound growth is a convex function of the interest rate. Under continuous compounding:

$$\mathbb{E}(e^{nR})\geq e^{n\mathbb{E}(R)}$$

#### Measuring uncertainty
Variance and standard deviation tell us how uncertain the accumulated investment value is:

$$Var(A_n)=\mathbb{E}(A_n^2)-\mathbb{E}(A_n)^2$$

$$SD(A_n)=\sqrt{Var(A_n)}$$

A higher standard deviation indicates greater uncertainty surrounding the final investment balance.

### 5.2 Varying interest rate model 

Unlike the fixed model, the varying interest rate model allows the interest rate to change each year.

Let $R_i$ represent the annual effective interest rate during year $i$. The accumulated investment value is:

$$A_n=P\prod_{i=1}^{n}(1+R_i)$$

For simplicity, interest rates are assumed to be independent and identically distributed (i.i.d.), with common mean $\mu$ and variance $\sigma^2$.
- Independent: knowing the interest rate in one year tells us nothing about the interest rate in another year.
- Identically distributed: the rates follow the same probability distribution each year.

In reality, interest rates tend to be influenced by previous rates and wider economic conditions. The i.i.d. assumption makes the model easier to use, but is not realistic.

Independence allows us to multiply the expectations of individual growth factors:

$$\mathbb{E}(A_n)=P\prod_{i=1}^{n}\mathbb{E}(1+R_i)$$

$$\mathbb{E}(A_n)=P(1+\mu)^n$$

Using the second moment of the growth factors, the variance is:

$$Var(A_n)=P^2[((1+\mu)^2+\sigma^2)^n-(1+\mu)^{2n}]$$

Unlike the fixed random-rate model, the expected balance can be calculated using the mean effective interest rate.

### 5.3 The growth of regular deposits

Suppose contributions are made at the beginning of each year. Let $P_{i-1}$ denote the contribution made at the beginning of year $i$.

The accumulated balance satisfies the recurrence relation:

$$A_i=(A_{i-1}+P_{i-1})(1+R_i)$$

where $A_0=0$.

Assuming independent annual rates with common mean $\mu$:

$$\mathbb{E}(A_i)=(\mathbb{E}(A_{i-1})+P_{i-1})(1+\mu)$$

For equal annual contributions of $P$:

$$\mathbb{E}(A_n)=P\sum_{j=1}^{n}(1+\mu)^j$$

The first contribution earns interest for $n$ years, whereas the final contribution earns interest for one year.

### 5.4 Log-normally distributed interest rates

#### The log-normal distribution

A random variable $Y$ follows a log-normal distribution if its natural logarithm follows a normal distribution:

$$Y\sim\text{LogNormal}(\mu,\sigma^2)$$

$$\ln(Y)\sim N(\mu,\sigma^2)$$

Equivalently, $Y=e^X$, where $X\sim N(\mu,\sigma^2)$.

The probability density function is:

$$f_Y(y)=\frac{1}{\sqrt{2\pi}\sigma y}e^{-\frac{(\ln(y)-\mu)^2}{2\sigma^2}}$$

for $y>0$, and zero otherwise.

Since log-normal variables are strictly positive, this distribution is useful for modelling investment growth factors.

#### Accumulation under log-normal growth

Suppose the annual growth factors are independent and identically distributed:

$$1+R_i\sim\text{LogNormal}(\mu,\sigma^2)$$

The product of independent log-normal variables is also log-normally distributed. The accumulated growth factor satisfies:

$$S_n=\prod_{i=1}^{n}(1+R_i)\sim\text{LogNormal}(n\mu,n\sigma^2)$$

For an initial investment of $P$:

$$A_n=PS_n$$

The expected accumulated investment value is:

$$\mathbb{E}(A_n)=Pe^{n\mu+\frac{n\sigma^2}{2}}$$

## My example

Comparing savings investments under uncertain interest rates

An investor deposits £5,000 into a savings account for five years. The possible annual effective interest rates are:

| Annual interest rate | Probability |
|---:|---:|
| 1% | 0.45 |
| 9% | 0.55 |

Two interest rate models are considered:

- Model A: An interest rate is randomly selected at the beginning of the investment and remains fixed for five years.
- Model B: A new independent interest rate is randomly selected at the beginning of each year, following the same probability distribution.

(a) Calculate the expected annual interest rate and its variance.

The expected annual effective interest rate is:

$$\mu=\mathbb{E}(R)=0.45(0.01)+0.55(0.09)$$

$$\mu=0.054=5.40\%$$

The variance of the annual interest rate is:

$$\sigma^2=\mathbb{E}(R^2)-\mathbb{E}(R)^2$$

$$\sigma^2=0.45(0.01)^2+0.55(0.09)^2-(0.054)^2$$

$$\sigma^2=0.001584$$

(b) Calculate the expected accumulated investment value and standard deviation under Model A.

If the lower interest rate is selected:

$$A_5=5000(1.01)^5=£5,255.05$$

If the higher interest rate is selected:

$$A_5=5000(1.09)^5=£7,693.12$$

The expected accumulated value is:

$$\mathbb{E}(A_5)=5000[0.45(1.01)^5+0.55(1.09)^5]$$

$$\mathbb{E}(A_5)=£6,595.99$$

The variance is:

$$Var(A_5)=\mathbb{E}(A_5^2)-\mathbb{E}(A_5)^2$$

$$Var(A_5)=5000^2[0.45(1.01)^{10}+0.55(1.09)^{10}]-\mathbb{E}(A_5)^2$$

$$Var(A_5)\approx1,471,185.29$$

The standard deviation is:

$$SD(A_5)=\sqrt{1,471,185.29}=£1,212.92$$

(c) Calculate the expected accumulated investment value and standard deviation under Model B.

Since the interest rates are i.i.d:

$$\mathbb{E}(A_5)=P(1+\mu)^5$$

$$\mathbb{E}(A_5)=5000(1.054)^5$$

$$\mathbb{E}(A_5)=£6,503.89$$

The variance of accumulated wealth is:

$$Var(A_5)=P^2[((1+\mu)^2+\sigma^2)^5-(1+\mu)^{10}]$$

Substituting the values:

$$Var(A_5)=5000^2[((1.054)^2+0.001584)^5-(1.054)^{10}]$$

$$Var(A_5)\approx302,432.57$$

And so:

$$SD(A_5)=\sqrt{302,432.57}=£549.94$$

(d) Compare the expected returns and uncertainty under both models.

| Performance metric | Model A: Fixed | Model B: Varying |
|---|---:|---:|
| Expected annual rate | 5.40% | 5.40% |
| Expected accumulated value | £6,595.99 | £6,503.89 |
| Standard deviation | £1,212.92 | £549.94 |

Although both models have the same expected annual interest rate of 5.40%, Model A produces a higher expected final balance by £92.10, consistent with Jensen's inequality.

However, its standard deviation is more than twice that of Model B. This is because, under Model A, the investor is exposed to the same interest rate for all five years, whereas under Model B, years of lower interest rates may be offset by years of higher rates.

Model A therefore offers a slightly higher expected return, while Model B provides a more predictable investment outcome.

(e) Under Model B, suppose the investor instead starts with an empty account and deposits £800 at the beginning of each year. Calculate the expected balance after five years.

For initial contributions of £800:

$$\mathbb{E}(A_n)=P\sum_{j=1}^{n}(1+\mu)^j$$

Substituting:

$$\mathbb{E}(A_5)=800\sum_{j=1}^{5}(1.054)^j$$

$$\mathbb{E}(A_5)=800[(1.054)+(1.054)^2+(1.054)^3+(1.054)^4+(1.054)^5]$$

$$\mathbb{E}(A_5)=£4,696.59$$

Total contributions are:

$$800(5)=£4,000$$

The expected interest earned is:

$$4696.59-4000=£696.59$$

The first contribution earns interest for five years, while the final contribution earns interest for only one year.

(f) Consider an alternative model in which annual growth factors are independently log-normally distributed, with parameters $\mu=0.05$ and $\sigma=0.03$. Calculate the probability that the original £5,000 investment exceeds £6,500 after five years, together with the lower and upper quartiles of accumulated wealth.

Under the alternative log-normal model:

$$1+R_i\sim\text{LogNormal}(0.05,0.0009)$$

Since the annual growth factors are independent:

$$S_5\sim\text{LogNormal}(5(0.05),5(0.0009))$$

$$S_5\sim\text{LogNormal}(0.25,0.0045)$$

The accumulated investment value is:

$$A_5=5000S_5$$

The probability of exceeding £6,500 is:

$$\mathbb{P}(A_5>6500)=\mathbb{P}(S_5>1.3)$$

Standardising:

$$z=\frac{\ln(1.3)-0.25}{\sqrt{0.0045}}$$

$$z\approx0.1843$$

Therefore:

$$\mathbb{P}(A_5>6500)=1-\Phi(0.1843)$$

$$\mathbb{P}(A_5>6500)\approx42.69\%$$

The lower quartile is:

$$Q_1=5000e^{0.25-0.6745\sqrt{0.0045}}$$

$$Q_1\approx£6,136.11$$

The upper quartile is:

$$Q_3=5000e^{0.25+0.6745\sqrt{0.0045}}$$

$$Q_3\approx£6,717.29$$

Under these assumptions, the probability of exceeding the savings target is approximately 42.69%, while the middle 50% of investment outcomes falls between £6,136.11 and £6,717.29.

## Solved exercises

### Exercise 5.2

## Question ##

Suppose the continuously compounded annual interest rate $R$ has the following probability distribution:

| Interest rate | Probability |
| ---: | ---: |
| 3.0% | 0.3 |
| 3.5% | 0.7 |

Over one year, a deposit grows by a factor of $e^R$.

(a) Find the expected interest rate, $E(R)$.

(b) Calculate $e^{E(R)}$, the growth factor obtained using the expected interest rate.

(c) Calculate $E(e^R)$, the expected growth factor.

(d) Explain whether the expected growth factor should equal the growth factor calculated using the expected interest rate.

## Answer ##

(a) The expected interest rate is the probability-weighted average of the possible interest rates:

$$\mathbb{E}(R)=\sum_{i=1}^{2}p_ir_i$$

$$\mathbb{E}(R)=0.3(0.03)+0.7(0.035)$$

$$\mathbb{E}(R)=0.0335=3.35\%$$

b) Substituting the expected interest rate into the continuous accumulation formula:

$$e^{\mathbb{E}(R)}=e^{0.0335}$$

$$e^{\mathbb{E}(R)}\approx1.034067444$$

(c) To find the expected growth factor, we first calculate the growth factor in each scenario and then weigh these by their probabilities

$$\mathbb{E}(e^R)=0.3e^{0.03}+0.7e^{0.035}$$

$$\mathbb{E}(e^R)\approx1.034070156$$

The expected effective annual return is:

$$\mathbb{E}(e^R)-1\approx3.4070\%$$

(d) The expected growth factor is slightly higher than the growth factor calculated using the expected interest rate:

$$1.034070156>1.034067444$$

This is consistent with Jensen's inequality, since the exponential function is strictly convex:

$$\mathbb{E}(e^R)>e^{\mathbb{E}(R)}$$

Although the difference is small because the two interest rates are close together, using the expected interest rate slightly underestimates the expected growth.

### Exercise 5.6

## Question ##

Suppose you deposit £100 in a bank account for 10 years. You model the annual interest rates $R_i$ (applying from $t=i-1$ to $t=i$) as an i.i.d. sequence of random variables.

(a) Why do we assume that interest rates are i.i.d.? Is this realistic?

Assume now that $R_i$ is the continuously compounded rate (so that your cash grows by a factor of $\exp(R_i)$ from year $i-1$ to year $i$), with $R_i\sim\mathcal{N}(0.057,0.0008)$. Equivalently, the one-year growth factor $\exp(R_i)\sim\mathrm{LogNormal}(0.057,0.0008)$

(b) Calculate the mean of the accumulated value after 10 years. Indicate if and where you need to use the fact that the $R_i$ are independent.

(c) Find the probability that the accumulated value will be greater than 110% of its mean.

Assume now instead that $R_i$ is the annually compounded (effective) rate (so that your cash grows by a factor of $1+R_i$ from year $i-1$ to year $i$), with $1+R_i\sim\mathrm{LogNormal}(0.057,0.0008)$.

(d) Calculate the mean of the accumulated value after 10 years. Indicate if and where you need to use the fact that the $R_i$ are independent.

(e) Find the probability that the accumulated value will be greater than 110% of its mean.

## Answer ##

(a) The i.i.d. assumption means that the rates are independent and have the same underlying probability distribution. It allows us to calculate the distribution of the sum of normal rates and to multiply expectations of independent growth factors. In reality, rates are influenced by past monetary policy and economic conditions, so consecutive annual rates are unlikely to be completely independent. This assumption is made to simplify the model.

(b) Under continuous compounding, the investment grows according to:

$$A_{10}=100e^{R_1+R_2+\cdots+R_{10}}$$

Let $$X=\sum_{i=1}^{10}R_i$$

Since the annual interest rates are independent and normally distributed:

$$X\sim N(10(0.057),10(0.0008))$$

$$X\sim N(0.57,0.008)$$

The accumulated growth factor satisfies:

$$e^X\sim\text{LogNormal}(0.57,0.008)$$

Using the expected value of a log-normal random variable:

$$\mathbb{E}(e^X)=e^{\mu+\frac{\sigma^2}{2}}$$

The expected accumulated investment value is:

$$\mathbb{E}(A_{10})=100e^{0.57+\frac{0.008}{2}}$$

$$\mathbb{E}(A_{10})=100e^{0.574}$$

$$\mathbb{E}(A_{10})\approx £177.54$$

Independence is required to establish the distribution of the sum of the annual normally distributed rates and to calculate its variance as the sum of the individual variances, it allows us to write the expectation of the product of growth factors as a product of expectations.

(c) The target accumulated investment value is:

$$B=1.1\mathbb{E}(A_{10})$$

$$B=110e^{0.574}$$

$$B\approx £195.29$$

Need to calculate:

$$\mathbb{P}(A_{10}>B)$$

Substituting the accumulation formula:

$$\mathbb{P}(100e^X>B)=\mathbb{P}(X>\ln(B/100))$$

Since $X\sim N(0.57,0.008)$, the standardised value is:

$$z=\frac{\ln(B/100)-0.57}{\sqrt{0.008}}$$

$$z=\frac{\ln(1.1)+0.574-0.57}{\sqrt{0.008}}$$

$$z\approx1.1103$$

And so:

$$\mathbb{P}(A_{10}>B)=1-\Phi(1.1103)$$

$$\mathbb{P}(A_{10}>B)\approx0.1334=13.34\%$$

There is approximately a 13.34% probability that the accumulated investment value exceeds 110% of its expected value.

(d) Under effective annual compounding, the accumulated investment value is:

$$A_{10}=100\prod_{i=1}^{10}(1+R_i)$$

Each annual growth factor follows a log-normal distribution:

$$1+R_i\sim\text{LogNormal}(0.057,0.0008)$$

Since the growth factors are independent, their product is also log-normally distributed. Independence is used to add the variances of the logarithms and obtain their joint sum distribution. 

Let:

$$S_{10}=\prod_{i=1}^{10}(1+R_i)$$

$$S_{10}\sim\text{LogNormal}(10(0.057),10(0.0008))$$

$$S_{10}\sim\text{LogNormal}(0.57,0.008)$$

The expected accumulated investment value is:

$$\mathbb{E}(A_{10})=100\mathbb{E}(S_{10})$$

$$\mathbb{E}(A_{10})=100e^{0.57+\frac{0.008}{2}}$$

$$\mathbb{E}(A_{10})\approx £177.54$$

(e) The final investment value has the same probability distribution as in part (b). Therefore, the expected value, target balance and standardised value remain unchanged.

$$\mathbb{P}(A_{10}>1.1\mathbb{E}(A_{10}))=1-\Phi(1.1103)$$

$$\mathbb{P}(A_{10}>1.1\mathbb{E}(A_{10}))\approx13.34\%$$

## Spreadsheet

[05-StochasticInterestRates.xlsx](../spreadsheets/05-StochasticInterestRates.xlsx)

- What it does: Compares fixed and independently varying interest rate models, simulates 200 investment outcomes and applies the log-normal distribution to calculate savings target probabilities, expected accumulated values and quartiles.

- Which cells to change: Adjust cells C5:C8 in the Investment Model to change the initial investment, possible interest rates and associated probability. In the Lognormal Model, change C7:C9 to adjust the mean annual log-growth, its standard deviation and the savings target.

- What to look at: Compare the expected accumulated values and standard deviations under both models.
Examine the distribution of simulated outcomes and use the log-normal model to assess the probability of achieving different savings targets and the range of potential investment outcomes.

The expected accumulation chart compares how the expected investment value evolves over time under fixed and independently varying stochastic interest rates.

![Expected Accumulation Under Stochastic Interest Rates](../images/05-ExpectedAccumulation.png)

The simulated results update whenever the workbook recalculates, while the corresponding theoretical results remain unchanged unless the model assumptions are altered.

![Distribution of Simulated Investment Outcomes](../images/05-SimulatedOutcomes.png)

The log-normal model provides another way of examining investment uncertainty by calculating the probability of achieving different savings targets.

![Savings Target Probabilities and Quartiles](../images/05-LognormalQuartiles.png)
