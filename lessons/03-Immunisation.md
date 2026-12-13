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

where $D(t_i;r)$ is the discount factor associated with payment time $t_i$ and interest rate $r$.

Under continuous compounding: 

$$V(r)=\sum_{i=1}^{m}C_ie^{-rt_i}$$

Differentiating with respect to the interest rate gives:

$$V'(r)=-\sum_{i=1}^{m}t_iC_ie^{-rt_i}$$

For positive future cash flows, $V'(r)<0$. Therefore, present value decreases as the interest rate increases.

#### Immunisation and hedging

Even when the present value of assets equals the present value of liabilities, this does not necessarily mean that an organisation is protected against financial risk.

Suppose a pension fund has assets and liabilities worth £100,000 each. Following an interest rate change, the value of its assets falls to £90,000, while its liabilities fall to £95,000. The pension fund now faces a funding shortfall of £5,000.

Immunisation aims to reduce this risk by selecting assets whose present values respond to interest rate changes in a similar way to liabilities. It is a form of hedging because it reduces exposure to financial risk rather than attempting to predict future interest rate movements.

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
Duration measures the weighted average timing of cash flows, while effective duration measures the relative sensitivity of present value to interest rate changes. The relationship between the two depends on compounding:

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

The approximate proportional change in present value is:

$$\frac{V(r+\epsilon)-V(r)}{V(r)}\approx-\nu\epsilon$$

For example, an investment with an effective duration of 5 years would experience an approximate 5% decrease in present value following a one percentage point increase in the interest rate.

### 3.3 Convexity 

Effective duration provides a linear approximation of the relationship between present value and interest rates. However, the actual relationship is curved, meaning that the approximation becomes less accurate as the interest rate change increases. Convexity measures the curvature of the present value function and accounts for changes in its slope:

$$c=\frac{V''(r)}{V(r)}$$

Where \(V''(r)\) is the second derivative of present value with respect to the interest rate.

For positive future cash flows, convexity is positive. This means that a decrease in interest rates increases present value by more than an equivalent increase in interest rates reduces it.

For continuously compounded interest:

$$V''(r)=\sum_{i=1}^{m}t_i^2C_ie^{-rt_i}$$

Substituting into the convexity formula:

$$c=\frac{\sum_{i=1}^{m}t_i^2C_ie^{-rt_i}}{\sum_{i=1}^{m}C_ie^{-rt_i}}$$

Under continuous compounding, convexity is the present value weighted average of the squared payment times.

#### Second-order approximation of present value

Second derivative in the Taylor approximation gives:

$$V(r+\epsilon)\approx V(r)+V'(r)\epsilon+\frac{1}{2}V''(r)\epsilon^2$$

Using the definitions of effective duration and convexity:

$$V(r+\epsilon)\approx V(r)(1-\nu\epsilon+\frac{1}{2}c\epsilon^2)$$

The first-order term accounts for the effect of effective duration, while the second-order term accounts for convexity. Including convexity provides a more accurate approximation of present value for small interest rate changes.

The second-order approximation is closer to the exact present value because it accounts for the curvature of the present value function, whereas the first-order approximation only accounts for its slope.

![Accuracy of Present Value Approximations](../images/03-ApproximationAccuracy.png)

The second-order approximation produces a smaller absolute error because it accounts for convexity as well as effective duration. Both approximations are exact at the initial interest rate.

### 3.4 Redington immunisation 

Redington immunisation involves constructing an asset portfolio that protects an organisation's ability to meet its liabilities following small changes in interest rates.

Let $V_A(r)$ and $V_L(r)$ represent the present values of assets and liabilities respectively. The surplus is:

$$S(r)=V_A(r)-V_L(r)$$

A positive surplus means that assets exceed liabilities, while a negative surplus indicates a funding shortfall. 

#### Conditions for Redington immunisation

Let $r_0$ represent the current interest rate.

**Condition 1: Zero-order immunisation**

The present value of assets must equal the present value of liabilities:

$$V_A(r_0)=V_L(r_0)$$

Therefore:

$$S(r_0)=0$$

**Condition 2: First-order immunisation**

The effective durations of assets and liabilities must be equal at the current interest rate:

$$\nu_A=\nu_L$$

Since the present values are equal:

$$V_A'(r_0)=V_L'(r_0)$$

Therefore:

$$S'(r_0)=0$$

**Condition 3: Convexity**

Asset convexity must be strictly greater than liability convexity at the current interest rate:

$$c_A>c_L$$

Since the present values are equal:

$$V_A''(r_0)>V_L''(r_0)$$

Therefore:

$$S''(r_0)>0$$

![Redington Immunisation Surplus](../images/03-ImmunisedSurplus.png)

These conditions ensure that the surplus has a strict local minimum of zero at the current interest rate and that the present value of assets exceeds that of liabilities after small increases or decreases in interest rates.

| Condition | Requirement | Purpose |
|---|---|---|
| Zero-order | Equal present values | Ensures the liabilities are fully funded initially. |
| First-order | Equal effective durations | Matches interest rate sensitivity at the initial rate. |
| Convexity | Asset convexity exceeds liability convexity | Establishes a local minimum of the surplus function. |

### 3.5 Immunisation in practice

#### Using zero-coupon bonds

A zero-coupon bond makes a single payment at maturity without making regular interest payments. Since there is only one payment, its duration equals its maturity. For a zero-coupon bond paying $C$ after $T$ years under continuous compounding:

$$V(r)=Ce^{-rT}$$

$$\tau=\nu=T$$

$$c=T^2$$

Combining zero-coupon bonds with different maturities allows an institution to construct an asset portfolio with a required present value, duration and convexity.

#### Immunisation under annual compounding

When interest is compounded annually, we can simplify the calculations by introducing the discount factor:

$$\beta=\frac{1}{1+r}$$

So the present value is: 

$$V(r)=\sum_{i=1}^{m}C_i\beta^{t_i}$$

First derivative: 

$$V'(r)=-\sum_{i=1}^{m}t_iC_i\beta^{t_i+1}$$

Second derivative: 

$$V''(r)=\sum_{i=1}^{m}t_i(t_i+1)C_i\beta^{t_i+2}$$

## My example

Immunising a future pension liability

A pension fund is required to make a payment of £100,000 in five years. To meet this liability, the fund can invest in two zero-coupon bonds maturing in two and eight years. The current annual interest rate is 4%, compounded annually.

(a) Calculate the present value, duration, effective duration and convexity of the liability.

 - Present Value
   
   Since interest is compounded annually:

   $$V_L=\frac{100000}{(1.04)^5}$$

   $$V_L\=82192.71$$

   The present value of the liability is £82,192.71.

- Duration

  Since the liability consists of a single payment occurring in five years:

  $$\tau_L=5$$

- Effective duration

  $$\nu_L=\frac{\tau_L}{1+r}$$

  $$\nu_L=\frac{5}{1.04}$$

  $$\nu_L\=4.8077$$

- Convexity

  $$c_L=\frac{T(T+1)}{(1+r)^2}$$

  $$c_L=\frac{5(6)}{(1.04)^2}$$

  $$c_L\=27.7367$$

(b) Determine the maturity payments required from each bond to achieve first-order immunisation.

Let $P$ and $Q$ represent the maturity payments of the two year and eight year zero-coupon bonds respectively.

Condition 1: Matching present values

The present value of the asset portfolio is:

$$V_A=\frac{P}{(1.04)^2}+\frac{Q}{(1.04)^8}$$

For zero-order immunisation:

$$V_A=V_L$$

Therefore:

$$\frac{P}{(1.04)^2}+\frac{Q}{(1.04)^8}=\frac{100000}{(1.04)^5}$$

Let $X$ and $Y$ represent the present values of the two bonds:

$$X=\frac{P}{(1.04)^2}$$

$$Y=\frac{Q}{(1.04)^8}$$

$$X+Y=V_L$$

Condition 2: Matching effective durations

Since assets and liabilities use the same compounding method, matching their durations also matches their effective durations.

The duration of the asset portfolio is:

$$\tau_A=\frac{2X+8Y}{X+Y}$$

For first-order immunisation:

$$\tau_A=\tau_L$$

$$\frac{2X+8Y}{X+Y}=5$$

Rearranging:

$$2X+8Y=5X+5Y$$

$$3Y=3X$$

$$X=Y$$

Substituting into the present value equation:

$$X+Y=V_L$$

$$X=Y=\frac{V_L}{2}$$

$$X=Y\approx41096.36$$

The fund must allocate 50% of the initial investment to each bond.

Calculating the maturity payments

For the two year bond:

$$P=X(1.04)^2$$

$$P\approx44449.82$$

For the eight year bond:

$$Q=Y(1.04)^8$$

$$Q=56243.20$$

The fund has to purchase zero-coupon bonds with maturity payments of £44,449.82 and £56,243.20 respectively.

The effective duration of the asset portfolio is:

$$\nu_A=\frac{5}{1.04}$$

$$\nu_A\=4.8077$$

Since the present values and effective durations are equal, first-order immunisation is achieved

(c) Determine whether the resulting portfolio achieves Redington immunisation.

The final condition requires asset convexity to exceed liability convexity.

Under annual compounding, asset convexity is:

$$c_A=\frac{\frac{2(3)P}{(1.04)^4}+\frac{8(9)Q}{(1.04)^{10}}}{V_A}$$

Using the present values of the individual bonds:

$$c_A=\frac{2(3)X+8(9)Y}{(1.04)^2(X+Y)}$$

Since both bonds have equal present-value weights:

$$c_A=\frac{0.5(2)(3)+0.5(8)(9)}{(1.04)^2}$$

$$c_A\approx36.0577$$

Comparing asset and liability convexities:

$$36.0577>27.7367$$

$$c_A>c_L$$

| Measure | Assets | Liability |
|---|---:|---:|
| Present value | £82,192.71 | £82,192.71 |
| Duration | 5.0000 | 5.0000 |
| Effective duration | 4.8077 | 4.8077 |
| Convexity | 36.0577 | 27.7367 |

All three Redington immunisation conditions are satisfied:

- The present values of assets and liabilities are equal.
- The effective durations of assets and liabilities are equal.
- Asset convexity exceeds liability convexity.

The portfolio achieves Redington immunisation.

(d) Calculate the surplus if the interest rate increases to 5% or decreases to 3%, and interpret the results.

Bond maturity payments remain fixed while the interest rate changes.

- Interest rate increases to 5%

  The new present value of assets is:

  $$V_A(0.05)=\frac{P}{(1.05)^2}+\frac{Q}{(1.05)^8}$$

  $$V_A(0.05)\approx78384.91$$

  The new present value of the liability is:

  $$V_L(0.05)=\frac{100000}{(1.05)^5}$$

  $$V_L(0.05)\approx78352.62$$

  The surplus is:

  $$S(0.05)=V_A(0.05)-V_L(0.05)$$

  $$S(0.05)\approx32.29$$

- Interest rate decreases to 3%

  The new present value of assets is:

  $$V_A(0.03)=\frac{P}{(1.03)^2}+\frac{Q}{(1.03)^8}$$

  $$V_A(0.03)\approx86297.12$$

  The new present value of the liability is:

  $$V_L(0.03)=\frac{100000}{(1.03)^5}$$

  $$V_L(0.03)\approx86260.88$$

  The surplus is:

  $$S(0.03)=V_A(0.03)-V_L(0.03)$$

  $$S(0.03)\approx36.24$$

Although changes in interest rates affect the present values of both assets and liabilities, the fund maintains a positive surplus under both interest rate changes. Matching present values and effective durations removes the initial funding gap and first-order interest rate sensitivity of the surplus. The greater convexity of assets provides protection against small changes in interest rates.

EXCEL CHART - Interest Rate Sensitivity of the Immunised Surplus

### Exercise 3.2 

**Question**

Suppose the nominal interest rate is 4% and is continuously compounded. Compute the present value, duration, effective duration and convexity of the following cash-flow streams.

(a) An investment that pays you £1,000 at the end of year 2 and £500 at the end of year 3.

(b) A liability that requires you to pay £1,500 at the end of years 3 and 4.

**Solution**

(a) An investment that pays you £1,000 at the end of year 2 and £500 at the end of year 3.

Present value 

Using the continuous compounding discount formula:

$$V_A=1000e^{-0.04(2)}+500e^{-0.04(3)}$$

$$V_A\approx1366.58$$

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

Treat the liability payments as positive amounts when calculating their present value, duration and convexity.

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

The liability has a higher effective duration and convexity than the investment. Its present value is more sensitive to small changes in interest rates.

### Exercise 3.3

**Question**

A pension fund has liabilities of £20 million due in 10 years' time and £40 million due in 15 years' time. Its assets consist of 25-year zero-coupon bonds paying £P million at maturity and £Q million held in the bank. Suppose the interest rate is 7% and is continuously compounded.

(a) By calculating present values and durations, find the values of $P$ and $Q$ that achieve first-order immunisation.

(b) By calculating convexities, decide whether these values of $P$ and $Q$ also achieve Redington immunisation.

**Solution**

All monetary values are expressed in millions of pounds.

(a) PV of liabilities: 

$$V_L=20e^{-0.07(10)}+40e^{-0.07(15)}$$

$$V_L=20e^{-0.7}+40e^{-1.05}$$

$$V_L\approx23.9292$$

PV of assets:

$$V_A=Pe^{-0.07(25)}+Q$$

$$V_A=Pe^{-1.75}+Q$$

For zero-order immunisation:

$$V_A=V_L$$

$$Pe^{-1.75}+Q=V_L$$

Duration of liabilities:

$$\tau_L=\frac{10(20)e^{-0.7}+15(40)e^{-1.05}}{V_L}$$

$$\tau_L\approx12.9248$$

Duration of assets:

The money held in the bank has a payment time of zero.

$$\tau_A=\frac{25Pe^{-1.75}+0Q}{V_A}$$

Since zero-order immunisation requires $V_A=V_L$:

$$\tau_A=\frac{25Pe^{-1.75}}{V_L}$$

As interest is compounded continuously, duration and effective duration are equal.

For first-order immunisation:

$$\tau_A=\tau_L$$

$$\frac{25Pe^{-1.75}}{V_L}=\tau_L$$

Calculating P

Rearranging:

$$P=\frac{V_L\tau_L}{25e^{-1.75}}$$

Substituting the calculated values:

$$P\approx71.1913$$

Calculating Q

From the present value equation:

$$Pe^{-1.75}+Q=V_L$$

Rearranging:

$$Q=V_L-Pe^{-1.75}$$

$$Q\approx11.5580$$

First-order immunisation is achieved by holding zero-coupon bonds with a maturity payment of approximately £71.19 million and £11.56 million in the bank.

(b) The final condition requires asset convexity to exceed liability convexity.

Convexity of liabilities

$$c_L=\frac{10^2(20)e^{-0.7}+15^2(40)e^{-1.05}}{V_L}$$

$$c_L\approx173.1194$$

Convexity of assets

$$c_A=\frac{25^2Pe^{-1.75}+0^2Q}{V_A}$$

Since $V_A=V_L$:

$$c_A=\frac{25^2Pe^{-1.75}}{V_L}$$

Substituting the calculated values:

$$c_A\approx323.1194$$

Comparing convexities:

$$323.1194>173.1194$$

$$c_A>c_L$$

| Measure | Assets | Liabilities |
|---|---:|---:|
| Present value (£m) | 23.9292 | 23.9292 |
| Duration | 12.9248 | 12.9248 |
| Effective duration | 12.9248 | 12.9248 |

All three conditions are satisfied:

- The present values of assets and liabilities are equal.
- The effective durations of assets and liabilities are equal.
- The convexity of assets is greater than the convexity of liabilities.

Therefore, the pension fund achieves Redington immunisation and is protected against small changes in interest rates.

## Spreadsheet

[03-Immunisation.xlsx](../spreadsheets/03-Immunisation.xlsx)
- What it does: Calculates present value, duration and convexity, compares Taylor approximations and constructs a portfolio that achieves Redington immunisation.

- Which cells to change: Edit C5:C7 and B12:C15 on the Duration and Convexity worksheet, and C5:C10 on the Redington Immunisation worksheet.

- What to look at: Compare approximation errors, review the Redington immunisation conditions and assess how the immunised and present value matched portfolios respond to interest rate changes.

### Comparing immunisation with present value matching

To demonstrate why matching present values alone is insufficient, the spreadsheet compares two portfolios:
- A Redington-immunised portfolio consisting of two zero-coupon bonds.
- A present value-matched portfolio that invests the entire initial liability value in the shorter-maturity bond.

Both portfolios initially match the present value of the liability. However, only the immunised portfolio also matches its effective duration and satisfies the convexity condition.

![Immunised vs Present Value-Matched Portfolios](../images/03-PortfolioComparison.png)

When interest rates decrease, the present value-matched portfolio experiences a funding shortfall, whereas the immunised portfolio maintains a positive surplus. Although the former generates a larger surplus when interest rates increase, immunisation prioritises protection against interest rate risk rather than maximising gains from a particular rate change.
