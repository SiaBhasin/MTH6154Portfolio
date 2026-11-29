# 3. Immunisation of Assets and Liabilities 

[Back to contents](../README.md)

## Summary

In the previous lecture, looked at how present value allows us to compare cash flows occurring at different points in time. However, these calculations generally assumed that the interest rate was known.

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

