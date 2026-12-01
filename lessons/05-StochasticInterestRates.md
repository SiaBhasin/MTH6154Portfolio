# 5. Bonds and the Term Structure of Interest Rates

[Back to contents](../README.md)

## Summary

In previous lectures, interest rates were assumed to be deterministic, meaning that they were known in advance. However, this assumption is often unrealistic for long term financial contracts, such as mortgages, savings accounts and investments, where future interest rates may change. Stochastic interest rate models account for this uncertainty by treating interest rates as random variables. Rather than calculating a single guaranteed future value, these models allow us to estimate the expected value of an investment and measure the uncertainty surrounding its outcome.

### 5.1 A fixed interest rate model 

The simplest stochastic interest rate model assumes that the interest rate, $R$, is initially unknown but remains constant throughout the investment period once realised.

An initial investment of $P$ accumulated over $n$ years has a future value of:

$$A_n=P(1+R)^n$$

Since the interest rate is random, the accumulated value is also a random variable. Its expected value is:

$$E(A_n)=P E((1+R)^n)$$

If the interest rate has a discrete probability distribution with possible rates $r_i$ and corresponding probabilities $p_i$, then:

$$E(A_n)=P\sum_i p_i(1+r_i)^n$$

The variance and standard deviation of the accumulated value measure the uncertainty associated with the investment:

$$Var(A_n)=E(A_n^2)-[E(A_n)]^2$$

$$SD(A_n)=\sqrt{Var(A_n)}$$

However, calculating the future value using the expected interest rate does not generally produce the same result as calculating the expected future value.

$$E((1+R)^n)\neq(1+E(R))^n$$

For positive investments, interest rates above -100% and investment horizons of at least one year:

$$
P E((1+R)^n)\geq P(1+E(R))^n
$$

This occurs because compound growth is a convex function of the interest rate when $n>1$. Higher interest rates increase the accumulated value disproportionately, meaning that averaging the possible outcomes is not equivalent to compounding at the average rate.

Another application of this model is calculating the time required for an investment to double. Assuming a positive interest rate:

$$
P(1+R)^T=2P
$$

Rearranging gives:

$$
T=\frac{\ln 2}{\ln(1+R)}
$$

Therefore, the expected doubling time is:

$$
E(T)=\ln 2 \times E(\frac{1}{\ln(1+R)})
$$

This is generally different from the doubling time calculated using the expected interest rate.

### 4.2 Present value of a bond

### 4.3 The no-arbitrage principle and fair pricing

### 4.4 Bond yield

### 4.5 Term structure of interest rates and spot rates

### 4.6 Forward rates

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

(a) The expected interest rate is calculated by weighting each possible rate by its probability: 

$$E(R)=\sum_i p_i r_i$$

$$
E(R)=0.3(0.03)+0.7(0.035)
$$

$$
E(R)=0.009+0.0245
$$

$$
E(R)=0.0335
$$

Therefore:

$$
\boxed{E(R)=3.35\%}
$$


### Exercise 5.6

## Question ##

## Answer ##

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

