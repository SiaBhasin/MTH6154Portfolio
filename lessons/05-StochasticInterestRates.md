# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary

In previous lectures, interest rates were assumed to be deterministic, meaning that they were known in advance. However, this assumption is often unrealistic for long term financial contracts, such as mortgages, savings accounts and investments, where future interest rates may change. Stochastic interest rate models account for this uncertainty by treating interest rates as random variables. Rather than calculating a single future value, these models allow us to estimate the expected value and measure the uncertainty surrounding its outcome.

### 5.1 A fixed interest rate model 

What are stochastic interest rates?

A stochastic interest rate is an interest rate whose future value is uncertain. Instead of assuming one known rate, we assign probabilities to possible rates using a random variable.

Suppose a bank is going to offer either 2% or 6% interest next year, each with a probability of 0.5. The expected interest rate would be the average of the possible rates weighted by their probabilities:  \\mathbb{E}(R)=0.5(0.02)+0.5(0.06)\)=0.04=4\%\

Calculating the accumulated value

In the fixed interest rate model, we do not know the rate in advance, but once it is selected, it remains the same throughout the investment period. If interest is compounded annually, the accumulated value after $n$ years is:

$$A_n=P(1+R)^n\$$

where $P$ is the initial investment, $R$ is the random annual effective rate and $n$ is the investment period in years.

The expected accumulated value is the average final balance we would obtain over many hypothetical repetitions of the investment. It does not guarantee that this amount will actually be received:

$$\mathbb{E}(A_n)=P\mathbb{E}((1+R)^n)$$

If there are $m$ possible interest rates, with $r_i$ representing each rate and $p_i$ its probability:

$$\mathbb{E}(A_n)=P\sum_{i=1}^{m}p_i(1+r_i)^n$$

Expected growth and Jensen’s inequality

For example, investing £100 for two years at the possible rates of 2% and 6% gives:
- At 2%, the balance is £104.04.
- At 6%, the balance is £112.36.

$$\mathbb{E}(A_2)=0.5(104.04)+0.5(112.36)=108.20\$$

The expected balance is £108.20. However, investing £100 at the expected rate of 4% would give £108.16. The results differ because compound interest is nonlinear. 

For $n\geq2$ and $R>-1$, Jensen's inequality gives:

$$\mathbb{E}((1+R)^n)\geq(1+\mathbb{E}(R))^n$$

The same idea applies to continuous compounding. The accumulated value is $A_n=Pe^{nR}$, and we need to calculate the expected exponential growth factor rather than simply substituting the mean rate.

Measuring uncertainty
Variance and standard deviation tell us how uncertain the final amount is:

$$Var(A_n)=\mathbb{E}(A_n^2)-\mathbb{E}(A_n)^2$$

$$SD(A_n)=\sqrt{Var(A_n)}$$

A higher standard deviation means the final balance is more spread out around its mean. If the balance is measured in pounds, variance is measured in pounds squared, whereas standard deviation is measured in pounds.

### 5.2 Varying interest rate model 

How the interest rate changes over time

Unlike the fixed rate model, the varying interest rate model allows a different rate to apply each year. For example, an investment may earn 2% in its first year, 6% in its second year and 3% in its third year.

Let $R_i$ represent the effective interest rate in year $i$. The balance at the end of $n$ years is:

$$A_n=P\prod_{i=1}^{n}(1+R_i)$$

The symbol $\prod$ means multiply the growth factors for all years.

Independent and identically distributed rates

To make the calculations simpler, we assume that interest rates are independent and identically distributed (i.i.d.).
- Independent: knowing the interest rate in one year tells us nothing about the interest rate in another year.
- Identically distributed: the rates follow the same probability distribution each year, with the same mean $\mu$ and variance $\sigma^2$.
In reality, interest rates tend to be influenced by previous rates and wider economic conditions. Therefore, the i.i.d. assumption makes the model easier to use, but is not realistic.

Expected value and variance of accumulated wealth
Since the rates are independent, the expectation of their product is equal to the product of their expectations:

$$\mathbb{E}(A_n)=P\prod_{i=1}^{n}\mathbb{E}(1+R_i)$$

$$\mathbb{E}(A_n)=P(1+\mu)^n$$

Unlike the fixed random-rate model, we can use the mean effective rate to calculate the expected balance in this case. The reason is that a new independent interest rate applies each year. The variance is:

$$Var(A_n)=P^2[((1+\mu)^2+\sigma^2)^n-(1+\mu)^{2n}]$$

The formula gives the variance of the final balance, not the variance of the interest rate itself.

### 5.3 The growth of regular deposits

Adding a contribution at the start of each year

So far, we have considered a single initial investment. However, someone saving for a house or retirement may deposit money regularly.

Suppose $P_{i-1}$ is the contribution made at the beginning of year $i$, and $A_{i-1}$ is the balance already held. The contribution is added before interest is earned:

$$A_i=(A_{i-1}+P_{i-1})(1+R_i)$$ where $A_0=0$ when the account is initially empty. 

Calculating the expected balance

If annual rates are independent with mean $\mu$, taking expectations gives:

$$\mathbb{E}(A_i)=(\mathbb{E}(A_{i-1})+P_{i-1})(1+\mu)$$

For equal annual contributions of $P$:

$$\mathbb{E}(A_n)=P\sum_{j=1}^{n}(1+\mu)^j$$

The first contribution earns interest for $n$ years, whereas the last contribution earns interest for only one year. This explains why the growth factors have different powers.

### 5.4 Log-normally distributed interest rates

What is a log-normal distribution? 
A variable $X$ follows a log-normal distribution when its natural logarithm follows a normal distribution.

$$X\sim LogNormal(\mu,\sigma^2)$$

$$\ln(X)\sim N(\mu,\sigma^2)$$

Equivalently,

$$Y=e^X$$

where $$X\sim N(\mu,\sigma^2)$$

A normal random variable may take negative values. However, since the exponential function is always positive, a log-normally distributed variable can only take positive values. This is useful in financial mathematics when modelling investment growth factors and asset prices, for example, the balance of a savings account should not become negative because of compounding.

The probability density function (PDF) describes how the probability of a continuous random variable is distributed across its possible values. For a log-normally distributed variable:

$$f_Y(y)=\frac{1}{\sqrt{2\pi}\sigma y}e^{-\frac{(\ln(y)-\mu)^2}{2\sigma^2}}$$

for $y>0$.

For $y\leq 0$:

$$f_Y(y)=0$$ because a log-normal variable cannot take negative or zero values.

Multiplication of independent log-normal variables

An important property of the log-normal distribution is that the product of independent log-normally distributed variables also follows a log-normal distribution.

Suppose there are two independent random variables:

$$Y_1\sim LogNormal(\mu_1,\sigma_1^2)$$

$$Y_2\sim LogNormal(\mu_2,\sigma_2^2)$$

These can be expressed as:

$$Y_1=e^{X_1}$$ and $$Y_2=e^{X_2}$$

where:

$$X_1\sim N(\mu_1,\sigma_1^2)$$ and $$X_2\sim N(\mu_2,\sigma_2^2)$$

Multiplying the two log-normal variables:

$$Y_1Y_2=e^{X_1}e^{X_2}$$

$$Y_1Y_2=e^{X_1+X_2}$$

Since the two normal random variables are independent, their means and variances can be added:

$$X_1+X_2\sim N(\mu_1+\mu_2,\sigma_1^2+\sigma_2^2)$$

$$Y_1Y_2\sim LogNormal(\mu_1+\mu_2,\sigma_1^2+\sigma_2^2)$$

This property is particularly useful when calculating the accumulated value of an investment, as compound interest involves multiplying growth factors across different time periods.

The log-normal interest rate model

The cumulative distribution function allows us to calculate the probability that a random variable is less than or equal to a particular value.

$$S_n\sim LogNormal(n\mu,n\sigma^2)$$

$$S_n=e^X$$

where $$X\sim N(n\mu,n\sigma^2)$$

To calculate the probability that the accumulated growth factor is below a positive value $x$:

$$\mathbb{P}(S_n\leq x)=\mathbb{P}(e^X\leq x)$$

Taking natural logarithms:

$$\mathbb{P}(S_n\leq x)=\mathbb{P}(X\leq\ln(x))$$

Standardising using the mean and standard deviation:

$$\mathbb{P}(S_n\leq x)=\Phi(\frac{\ln(x)-n\mu}{\sqrt{n}\sigma})$$

where $\Phi$ is the cumulative distribution function of the standard normal distribution.

This formula allows investors to calculate the probability of their investment growing by a certain amount, making it useful when assessing financial uncertainty and investment risk.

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

Assume now instead that $R_i$ is the annually compounded (effective) rate (so that your cash grows by a factor of $1+R_i$ from year $i-1$ to year $i$), with $1+R_i\sim\LogNormal(0.057,0.0008)$.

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

Since $1+R_i\sim LogNormal(0.057,0.0008)$, taking logarithms gives independent normal variables with same parameters as in part (b):

\(\ln(A_{10}/100)=\sum_{i=1}^{10}\ln(1+R_i)\sim N(0.57,0.008)\)

Independence is used to add the variances of the logarithms and obtain their joint sum distribution. The two models give identical distributions for final wealth:

\(\mathbb{E}(A_{10})\approx177.54\)

(e) Since the final balance has the same distribution as in part (c), the probability is also identical.

\(\mathbb{P}(A_{10}>1.1\mathbb{E}(A_{10}))\approx13.34\%\)

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

