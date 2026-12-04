# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary

In previous lectures, interest rates were assumed to be deterministic, meaning that they were known in advance. However, this assumption is often unrealistic for long term financial contracts, such as mortgages, savings accounts and investments, where future interest rates may change. Stochastic interest rate models account for this uncertainty by treating interest rates as random variables. Rather than calculating a single guaranteed future value, these models allow us to estimate the expected value of an investment and measure the uncertainty surrounding its outcome.

### 5.1 A fixed interest rate model 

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

