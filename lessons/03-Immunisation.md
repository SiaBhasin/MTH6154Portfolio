# 3. Immunisation of Assets and Liabilities 

[Back to contents](../README.md)

## Summary

Previously, we looked at how present value allows us to compare cash flows occurring at different points in time. However, we assumed that the interest rate was known. In reality, interest rates can change, affecting the present value of both assets and liabilities, creating interest rate risk. This lesson introduces duration and convexity as measures of interest rate sensitivity, and Redington immunisation as a method of protecting the surplus of assets over liabilities against small changes in interest rates.

### 3.1 Interest rate risk and present value

#### Interest rate risk 

Interest rate risk refers to the possibility that changes in interest rates affect the value of financial assets and liabilities. There is an inverse relationship between interest rates and the present value of positive future payments. When interest rates increase, future payments have a lower present value because they are discounted more heavily. When interest rates decrease, future payments become more valuable today.

#### Present value as a function of interest rates

For cash flows $C_i$ at times $t_i$, the present value is:

$$V(r)=\sum_{i=1}^{m}C_iD(t_i;r)$$

Under continuous compounding: 

$$V(r)=\sum_{i=1}^{m}C_ie^{-rt_i}$$

Differentiating with respect to the interest rate gives:

$$V'(r)=-\sum_{i=1}^{m}t_iC_ie^{-rt_i}$$

For positive future cash flows, $V'(r)<0$. Therefore, present value decreases as the interest rate increases.

GRAPH - EXCEL

#### Immunisation and hedging

Even when the present value of assets equals the present value of liabilities, this does not necessarily mean that an organisation is protected against financial risk.

Suppose a pension fund has assets and liabilities worth £100,000 each. Following an interest rate change, the value of its assets falls to £90,000, while its liabilities fall to £95,000. The pension fund now faces a funding shortfall of £5,000.

Even when the present value of assets equals the present value of liabilities, this does not necessarily mean that an organisation is protected against financial risk.

### 3.2 Duration and effective duration 

#### Duration 
Duration is the weighted average time at which payments in a cash-flow stream occur, where the weights are determined by the present values of the individual payments. Payments with larger present values receive greater weights. For positive cash flows, duration lies between the earliest and latest payment times.

$$\tau=\frac{\sum_{i=1}^{m}t_iC_iD(t_i;r)}{V(r)}$$

Under continuous compounding: 

$$\tau=\frac{\sum_{i=1}^{m}t_iC_ie^{-rt_i}}{\sum_{i=1}^{m}C_ie^{-rt_i}}$$

#### Effective duration 

Effective duration measures the relative sensitivity of present value to small changes in interest rates: 

$$\nu=-\frac{V'(r)}{V(r)}$$

Dividing the derivative by the present value expresses the sensitivity relative to the original investment value. The negative sign ensures that effective duration is positive for positive future cash flows. A higher effective duration indicates a greater proportional change in present value for a given change in the interest rate.

#### Relationship between duration and effective duration
Although duration and effective duration measure different things, they are mathematically related through compounding:

Continuous compounding

$$\nu=\tau$$

Annual compounding

$$\nu=\frac{\tau}{1+r}$$

Compounding $n$ times per year

$$\nu=\frac{\tau}{1+\frac{r}{n}}$$

When interest is compounded continuously, duration and effective duration are equal. Under other compounding methods, an adjustment is required.

#### First-order approximation of present value

Effective duration can be used to estimate how much an investment's present value changes following a small change in interest rates.

Let $\epsilon$ represent the change in the interest rate.

Using a first-order Taylor approximation:

$$V(r+\epsilon)\approx V(r)+V'(r)\epsilon$$

From the definition of effective duration:

$$V'(r)=-\nu V(r)$$

Substituting and simplifying gives:

$$V(r+\epsilon)\approx V(r)(1-\nu\epsilon)$$

This formula allows us to estimate the new present value without recalculating the entire cash-flow stream.

### 3.3 Convexity 

Effective duration provides a linear approximation of the relationship between present value and interest rates. However, the actual relationship is curved, meaning that the approximation becomes less accurate as the interest rate change increases. Convexity measures the curvature of the present value function and accounts for changes in its slope. It helps to obtain a more accurate estimate of present value following an interest rate change.

$$c=\frac{V''(r)}{V(r)}$$

Where \(V''(r)\) is the second derivative of present value with respect to the interest rate.

For continuously compounded interest:

$$V''(r)=\sum_{i=1}^{m}t_i^2C_ie^{-rt_i}$$

Substituting into the convexity formula:

$$c=\frac{\sum_{i=1}^{m}t_i^2C_ie^{-rt_i}}{\sum_{i=1}^{m}C_ie^{-rt_i}}$$

Under continuous compounding, convexity can therefore be interpreted as the present value weighted average of the squared payment times.

#### Second-order approximation of present value

Second derivative in the Taylor approximation gives:

$$V(r+\epsilon)\approx V(r)+V'(r)\epsilon+\frac{1}{2}V''(r)\epsilon^2$$

Using the definitions of effective duration and convexity:

$$V(r+\epsilon)\approx V(r)(1-\nu\epsilon+\frac{1}{2}c\epsilon^2)$$

The first-order term accounts for the effect of effective duration, while the second-order term accounts for convexity. Including convexity provides a more accurate approximation of present value for small interest rate changes.

CHART - EXCEL

### 3.4 Redington immunisation 

Redington immunisation involves constructing an asset portfolio that protects an organisation's ability to meet its liabilities following small changes in interest rates.

Let $V_A(r)$ and $V_L(r)$ represent the present values of assets and liabilities respectively. The surplus is:

$$S(r)=V_A(r)-V_L(r)$$

A positive surplus means that assets exceed liabilities, while a negative surplus indicates a funding shortfall. 

#### Conditions for Redington immunisation

| Condition | Requirement | Purpose |
|---|---|---|
| Zero-order | Equal present values | Ensures the liabilities are fully funded initially. |
| First-order | Equal effective durations | Matches interest rate sensitivity at the initial rate. |
| Convexity | Asset convexity exceeds liability convexity | Establishes a local minimum of the surplus function. |

CHART - EXCEL

### 3.5 Immunisation in practice

Using zero-coupon bonds

Financial institutions such as pension funds and insurance companies can use zero-coupon bonds to immunise their liabilities. A zero-coupon bond is a financial asset that does not make regular interest payments. Instead, it provides a single payment at a specified maturity date. Since there is only one payment, its duration is equal to its maturity. For a zero-coupon bond paying \(C\) after \(T\) years under continuous compounding:

$$V(r)=Ce^{-rT}$$

$$\tau=\nu=T$$

$$c=T^2$$

They are useful for constructing portfolios with specific durations and convexities.

Immunisation under annual compounding

When interest is compounded annually, we can simplify the calculations by introducing the discount factor:

$$\beta=\frac{1}{1+r}$$

So the present value is: $$V(r)=\sum_{i=1}^{n}C_i\beta^{t_i}$$

First derivative: 

$$V'(r)=-\sum_{i=1}^{n}t_iC_i\beta^{t_i+1}$$

Second derivative: 

$$V''(r)=\sum_{i=1}^{n}t_i(t_i+1)C_i\beta^{t_i+2}$$

## My example

Immunising a future pension liability



### Exercise 3.2 

## Question ##

Suppose the nominal interest rate is 4% and is continuously compounded. Compute the present value, duration, effective duration and convexity of the following cash-flow streams.

(a) An investment that pays you £1,000 at the end of year 2 and £500 at the end of year 3.

(b) A liability that requires you to pay £1,500 at the end of years 3 and 4.

## Answer ##

(a) An investment that pays you £1,000 at the end of year 2 and £500 at the end of year 3.

Present value 

Using the continuous compounding discount formula:

$$V(r)=1000e^{-0.04(2)}+500e^{-0.04(3)}$$

$$V(r)\approx1366.58$$

The present value is approximately £1,366.58.

Durations 

$$\tau=\frac{2(1000)e^{-0.08}+3(500)e^{-0.12}}{1366.57656}$$

$$\tau\approx2.3245$$

The weighted average payment time is approximately 2.32 years.

Effective duration

Since interest is compounded continuously:

$$\nu=\tau$$

$$\nu\approx2.3245$$

Convexity

$$c=\frac{2^2(1000)e^{-0.08}+3^2(500)e^{-0.12}}{1366.57656}$$

$$c\approx5.6225$$

(b) A liability that requires you to pay £1,500 at the end of years 3 and 4.

We treat the liability payments as positive amounts when calculating their present value, duration and convexity.

Present value 
$$V(r)=1500e^{-0.04(3)}+1500e^{-0.04(4)}$$

$$V(r)\approx2608.60$$

Duration 

$$\tau=\frac{3(1500)e^{-0.12}+4(1500)e^{-0.16}}{2608.59634}$$

$$\tau\approx3.4900$$

Effective duration 

Since interest is compounded continuously:

$$\nu=\tau$$

$$\nu\approx3.4900$$

Convexity 

$$c=\frac{3^2(1500)e^{-0.12}+4^2(1500)e^{-0.16}}{2608.59634}$$

$$c\approx12.4300$$

The liability has a higher effective duration and convexity than the investment. Its present value is therefore more sensitive to small changes in interest rates.

### Exercise 3.3

## Question ##

A pension fund has liabilities of £20 million due in 10 years' time and £40 million due in 15 years' time. Its assets consist of 25-year zero-coupon bonds paying £P million at maturity and £Q million held in the bank. Suppose the interest rate is 7% and is continuously compounded.

(a) By calculating present values and durations, find the values of $P$ and $Q$ that achieve first-order immunisation.

(b) By calculating convexities, decide whether these values of $P$ and $Q$ also achieve Redington immunisation.

## Answer ##

All monetary values are expressed in millions of pounds.

(a) PV of liabilities: 
$$V_L=20e^{-0.07(10)}+40e^{-0.07(15)}$$

$$V_L=20e^{-0.7}+40e^{-1.05}$$

$$V_L\approx23.9292$$

PV of assets:
The money held in the bank is available today and so does not need to be discounted.

$$V_A=Pe^{-0.07(25)}+Q$$

$$V_A=Pe^{-1.75}+Q$$

For zero-order immunisation, $$V_A=V_L$$

$$Pe^{-1.75}+Q=23.9292$$

Duration of liabilities:

$$\tau_L=\frac{10(20)e^{-0.7}+15(40)e^{-1.05}}{23.929216}$$

$$\tau_L\approx12.9248$$

Duration of assets:

The money held in the bank has a payment time of zero.

$$\tau_A=\frac{25Pe^{-1.75}+0Q}{23.929216}$$

$$\tau_A=\frac{25Pe^{-1.75}}{23.929216}$$

Since interest is compounded continuously, duration and effective duration are equal.

For first-order immunisation:

$$\tau_A=\tau_L$$

$$\frac{25Pe^{-1.75}}{23.929216}\approx12.924774$$

Rearranging to calculate $P$:

$$P=\frac{23.929216(12.924774)}{25e^{-1.75}}$$

$$P\approx71.1913$$

Calculating Q

Substituting into the present value equation:

$$Pe^{-1.75}+Q=23.929216$$

$$Q=23.929216-71.191274e^{-1.75}$$

$$Q\approx11.5580$$

Therefore, first-order immunisation is achieved by holding zero-coupon bonds with a maturity payment of approximately £71.19 million and approximately £11.56 million in the bank.

(b) Convexity of liabilities

$$c_L=\frac{10^2(20)e^{-0.7}+15^2(40)e^{-1.05}}{23.929216}$$

$$c_L\approx173.1194$$

Convexity of assets

$$c_A=\frac{25^2Pe^{-1.75}+0^2Q}{23.929216}$$

Substituting the value of $P$:

$$c_A=\frac{25^2(71.191274)e^{-1.75}}{23.929216}$$

$$c_A\approx323.1194$$

Comparing convexities:

$$323.1194>173.1194$$

$$c_A>c_L$$

Conclusion: 

All three conditions are satisfied:

- The present values of assets and liabilities are equal.
- The effective durations of assets and liabilities are equal.
- The convexity of assets is greater than the convexity of liabilities.

Therefore, the pension fund achieves Redington immunisation and is protected against sufficiently small changes in interest rates under the assumed interest rate model.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

