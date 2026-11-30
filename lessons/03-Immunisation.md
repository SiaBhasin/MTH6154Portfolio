# 3. Immunisation of Assets and Liabilities 

[Back to contents](../README.md)

## Summary

In the previous topic, looked at how present value allows us to compare cash flows occurring at different points in time. However, these calculations generally assumed that the interest rate was known.

In reality, interest rates can change, affecting the present value of both assets and liabilities. This creates uncertainty for individuals, businesses, banks and pension funds that need to meet future financial obligations.

This lecture introduces immunisation, a risk management technique that involves selecting assets in such a way that changes in interest rates have a limited effect on an organisation's ability to meet its liabilities.

### 3.1 Interest rate risk and immunisation

Interest rate risk 

Interest rate risk refers to the possibility that changes in interest rates affect the value of financial assets and liabilities. There is an inverse relationship between interest rates and the present value of positive future payments.

When interest rates increase, future payments have a lower present value because they are discounted more heavily. Conversely, when interest rates decrease, future payments become more valuable today.

Assets and liabilities
In financial mathematics, assets and liabilities can be represented as cash-flow streams.
- Assets represent financial resources or incoming payments, such as income from investments and bonds.
- Liabilities represent financial obligations or outgoing payments, such as loan repayments and pension payments.

Immunisation and hedging

Even when the present value of assets equals the present value of liabilities, this does not necessarily mean that an organisation is protected against financial risk.

Suppose a pension fund has assets and liabilities worth £100,000 each. Following an interest rate change, the value of its assets falls to £90,000, while its liabilities fall to £95,000. The pension fund now faces a funding shortfall of £5,000.

Immunisation aims to prevent this situation by selecting assets that respond to interest rate changes in a similar way to liabilities. It is a form of hedging, which involves reducing exposure to financial risk rather than attempting to predict future market movements.

Present value as a function of interest rates

Since present value depends on the interest rate, we can express it as a function of \(r\). For a cash-flow stream containing \(m\) payments:

$$V(r)=\sum_{i=1}^{m}C_iD(t_i;r)$$

Where:
- \(V(r)\) is the present value of the cash-flow stream.
- \(C_i\) is the amount of the individual payment.
- \(t_i\) is the time at which the payment occurs.
- \(D(t_i;r)\) is the corresponding discount factor.
- \(r\) is the interest rate.

For continuously compounded interest, the discount factor is \(e^{-rt_i}\): 

$$V(r)=\sum_{i=1}^{m}C_ie^{-rt_i}$$

For positive future cash flows, the derivative is negative. This confirms mathematically that present value decreases as interest rates increase.

### 3.2 Duration and effective duration 

Two investments may have the same present value but generate payments at very different points in time. An investment that generates payments further into the future is generally more sensitive to interest rate changes. Duration and effective duration help us measure and understand this sensitivity.

Duration 
Duration is the weighted average time at which payments in a cash-flow stream occur, where the weights are determined by the present values of the individual payments: 

$$\tau=\frac{\sum_{i=1}^{m}t_iC_iD(t_i)}{V(r)}$$

Rather than treating every payment equally, duration gives greater importance to payments with larger present values. For positive cash flows, duration always lies between the earliest and latest payment times.

Effective duration 

Effective duration measures the sensitivity of present value to small changes in interest rates: 

$$\nu=-\frac{V'(r)}{V(r)}$$

The derivative \(V'(r)\) measures how quickly present value changes as the interest rate changes. Dividing by \(V(r)\) expresses this change relative to the original present value. The negative sign ensures that effective duration is positive for positive future cash flows.

A higher effective duration indicates greater exposure to interest rate risk.

Relationship between duration and effective duration
Although duration and effective duration measure different things, they are mathematically related through the compounding method.

Continuous compounding: $$\nu=\tau$$

Annual compounding: $$\nu=\frac{\tau}{1+r}$$

Compounding n times per year: $$\nu=\frac{\tau}{1+\frac{r}{n}}$$

When interest is compounded continuously, duration and effective duration are equal. Under other compounding methods, an adjustment is required.

First-order approximation

Effective duration can be used to estimate how much an investment's present value changes following a small change in interest rates.

Let \(\epsilon\) represent the change in the interest rate.

Using a first-order Taylor approximation:

$$V(r+\epsilon)\approx V(r)+V'(r)\epsilon$$

$$V'(r)=-\nu V(r)$$

Substituting and simplifying gives: $$V(r+\epsilon)\approx V(r)(1-\nu\epsilon)$$

This formula allows us to estimate the new present value without recalculating the entire cash-flow stream.

### 3.3 Convexity 

Effective duration provides a linear approximation of how present value changes when interest rates change. However, the relationship between present value and interest rates is not linear.

Convexity measures the curvature of the present value function and accounts for changes in its slope. Including convexity allows us to obtain a more accurate estimate of present value following an interest rate change.

Convexity is defined as:

$$c=\frac{V''(r)}{V(r)}$$

Where \(V''(r)\) is the second derivative of present value with respect to the interest rate.

Convexity under continuous compounding
For continuously compounded interest:
$$V''(r)=\sum_{i=1}^{m}t_i^2C_ie^{-rt_i}$$

Substituting into the convexity formula:

$$c=\frac{\sum_{i=1}^{m}t_i^2C_ie^{-rt_i}}{\sum_{i=1}^{m}C_ie^{-rt_i}}$$

Second-order approximation

By including the second derivative in the Taylor approximation, we obtain

$$V(r+\epsilon)\approx V(r)(1-\nu\epsilon+\frac{1}{2}c\epsilon^2)$$

The first-order term accounts for effective duration, while the second-order term accounts for convexity.

### 3.4 Redington immunisation 

Redington immunisation is a technique used to construct an asset portfolio that protects an organisation's ability to meet its liabilities following small changes in interest rates.

Let \(V_A(r)\) represent the present value of assets and \(V_L(r)\) represent the present value of liabilities. The difference between these values is known as the surplus: 
$$S(r)=V_A(r)-V_L(r)$$

A positive surplus means that assets exceed liabilities, while a negative surplus indicates a funding shortfall. Redington immunisation involves three conditions. 

The first condition requires the present value of assets to equal the present value of liabilities at the current interest rate \(r_0\), zero-order immunisation: 

$$V_A(r_0)=V_L(r_0)$$

So, \[S(r_0)=0\], this ensures that the organisation currently has enough assets to cover its liabilities. However, it does not guarantee that the organisation will remain fully funded if interest rates change.

The second condition requires the effective durations of assets and liabilities to be equal, in addition to satisfying zero-order immunisation, first-order immunisation: 

$$\nu_A=\nu_L$$

Since effective duration measures interest rate sensitivity, matching effective durations ensures that assets and liabilities respond approximately equally to small changes in interest rates. Mathematically, when present values are equal, 
\[V_A'(r_0)=V_L'(r_0)\]. \[S'(r_0)=0\], removes first-order effect of interest rate changes on surplus. 

The final condition considers the convexities of assets and liabilities: 

$$c_A\geq c_L$$

When asset convexity is strictly greater than liability convexity, the value of assets remains above the value of liabilities following sufficiently small increases or decreases in interest rates.

### 3.5 Immunisation in practice

Using zero-coupon bonds

Financial institutions such as pension funds and insurance companies can use zero-coupon bonds to immunise their liabilities. A zero-coupon bond is a financial asset that does not make regular interest payments. Instead, it provides a single payment at a specified maturity date. Since there is only one payment, its duration is equal to its maturity. For a zero-coupon bond paying \(C\) after \(T\) years under continuous compounding:

$$V(r)=Ce^{-rT}$$

$$\tau=\nu=T$$

$$c=T^2$$

They are useful for constructing portfolios with specific durations and convexities.

Constructing an immunised portfolio process 

1. Calculate the present value, effective duration and convexity of liabilities.
2. Select assets with suitable maturity dates.
3. Equate the present values of assets and liabilities.
4. Equate the effective durations and solve the simultaneous equations to determine the required asset holdings.
5. Compare asset and liability convexities to establish whether Redington immunisation has been achieved.

Immunisation under annual compounding

When interest is compounded annually, we can simplify the calculations by introducing the discount factor:

$$\beta=\frac{1}{1+r}$$

So the present value is: $$V(r)=\sum_{i=1}^{n}C_i\beta^{t_i}$$

First derivative: 

$$V'(r)=-\sum_{i=1}^{n}t_iC_i\beta^{t_i+1}$$

Second derivative: 

$$V''(r)=\sum_{i=1}^{n}t_i(t_i+1)C_i\beta^{t_i+2}$$

Limitations of immunisation
Immunisation reduces interest rate risk but does not eliminate every type of financial risk.

Redington immunisation is used to protect against small changes in a common interest rate. Larger changes or changes affecting different maturities differently may reduce its effectiveness.

Portfolios may also need to be rebalanced over time because durations and present values change as payment dates approach.

## My example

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

