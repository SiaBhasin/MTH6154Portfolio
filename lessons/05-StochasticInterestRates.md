# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary

In previous lectures, interest rates were assumed to be deterministic, meaning that they were known in advance. However, this assumption is often unrealistic for long term financial contracts, such as mortgages, savings accounts and investments, where future interest rates may change. Stochastic interest rate models account for this uncertainty by treating interest rates as random variables. Rather than calculating a single guaranteed future value, these models allow us to estimate the expected value of an investment and measure the uncertainty surrounding its outcome.

### 5.1 A fixed interest rate model 

### 5.2 Varying interest rate model 

### 5.3 The growth of regular deposits

### 5.4 Log-normally distributed interest rates

## My example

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

(a) The expected interest rate is the probability-weighted average of the two possible rates:

\(\mathbb{E}(R)=0.3(0.03)+0.7(0.035)=0.0335=3.35\%\)

b) The growth factor using the expected rate is:

\(e^{\mathbb{E}(R)}=e^{0.0335}\approx1.034067444\)

(c) To find the expected growth factor, we first calculate the growth factor in each scenario and then weigh these by their probabilities

\(\mathbb{E}(e^R)=0.3e^{0.03}+0.7e^{0.035}\)

\(\mathbb{E}(e^R)\approx1.034070156\)

(d) The two results are close, but they are not equal. The exponential function is nonlinear and strictly convex, meaning that Jensen's inequality gives:

\(\mathbb{E}(e^R)>e^{\mathbb{E}(R)}\) 
The inequality is strict because the interest rate has two distinct possible values with positive probabilities. The expected rate is 3.35%, whereas the expected effective one-year return is approximately 3.4070%

### Exercise 5.6

## Question ##

Suppose you deposit £100 in a bank account for 10 years. You model the annual interest rates $R_i$ (applying from $t=i-1$ to $t=i$) as an i.i.d. sequence of random variables.

(a) Why do we assume that interest rates are i.i.d.? Is this realistic?

Assume now that $R_i$ is the continuously compounded rate (so that your cash grows by a factor of $\exp(R_i)$ from year $i-1$ to year $i$), with $R_i\sim\mathcal{N}(0.057,0.0008)$. Equivalently, the one-year growth factor $\exp(R_i)\sim\operatorname{LogNormal}(0.057,0.0008)$.

(b) Calculate the mean of the accumulated value after 10 years. Indicate if and where you need to use the fact that the $R_i$ are independent.

(c) Find the probability that the accumulated value will be greater than 110% of its mean.

Assume now instead that $R_i$ is the annually compounded (effective) rate (so that your cash grows by a factor of $1+R_i$ from year $i-1$ to year $i$), with $1+R_i\sim\operatorname{LogNormal}(0.057,0.0008)$.

(d) Calculate the mean of the accumulated value after 10 years. Indicate if and where you need to use the fact that the $R_i$ are independent.

(e) Find the probability that the accumulated value will be greater than 110% of its mean.

## Answer ##

(a) The i.i.d. assumption means that the rates are independent and have the same underlying probability distribution. It allows us to calculate the distribution of the sum of normal rates and to multiply expectations of independent growth factors. In reality, rates are influenced by past monetary policy and economic conditions, so consecutive annual rates are unlikely to be completely independent. This assumption is made to simplify the model.

(b) Under continuous compounding, the final balance is:

\(A_{10}=100e^{R_1+\cdots+R_{10}}\)

Let $Y=R_1+\cdots+R_{10}$. Since the rates are independent normal variables, their sum is normal:

\(Y\sim N(10(0.057),10(0.0008))=N(0.57,0.008)\)

The expected accumulated value is:

\(\mathbb{E}(A_{10})=100e^{0.57+0.008/2}=100e^{0.574}\approx177.54\)

Independence is used when determining the variance of $Y$ and its normal distribution, it allows us to write the expectation of the product of growth factors as a product of expectations.

(c) The target is 110% of the unrounded mean:

\(B=1.1(100e^{0.574})\approx195.29\)

\(\mathbb{P}(A_{10}>B)=\mathbb{P}(Y>\ln(B/100))\)

Standardising the normal variable:

\(z=\frac{\ln(1.1)+0.574-0.57}{\sqrt{0.008}}\approx1.1103\)

\(\mathbb{P}(A_{10}>B)=1-\Phi(1.1103)\approx0.1334\)

There is approximately a 13.34% probability that the final balance exceeds 110% of expected value.

(d) Under effective annual compounding:

\(A_{10}=100\prod_{i=1}^{10}(1+R_i)\)

Since $1+R_i\sim\operatorname{LogNormal}(0.057,0.0008)$, taking logarithms gives independent normal variables with same parameters as in part (b):

\(\ln(A_{10}/100)=\sum_{i=1}^{10}\ln(1+R_i)\sim N(0.57,0.008)\)

Independence is used to add the variances of the logarithms and obtain their joint sum distribution. The two models give identical distributions for final wealth:

\(\mathbb{E}(A_{10})\approx177.54\)

(e) Since the final balance has the same distribution as in part (c), the probability is also identical.

\(\mathbb{P}(A_{10}>1.1\mathbb{E}(A_{10}))\approx13.34\%\)

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

