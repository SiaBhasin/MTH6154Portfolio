# 4. Bonds and the Term Structure of Interest Rates

[Back to contents](../README.md)

## Summary

### 4.1 Bonds and their characteristics

### 4.2 Present value of a bond

### 4.3 The no-arbitrage principle and fair pricing

### 4.4 Bond yield

### 4.5 Term structure of interest rates and spot rates

### 4.6 Forward rates

## My example

## Solved exercises

### Exercise 4.6 

## Question ##

Suppose that the no-arbitrage price of 1,000 zero-coupon bonds each with maturity 1 year is £931 and that the no-arbitrage price of 1,000 zero-coupon bonds each with maturity 3 years is £785.

Calculate: 

(a) The spot rates $s_1$ and $s_3$.

(b) The 2-year forward rate $f_{1,3}$

## Answer ##

(a) Given prices are for 1000 bonds, so need to first calculate price of a single zero-coupon bond. 

For the 1 year bond:

$$V_1=\frac{931}{1000}=0.931$$

For the 3 year bond:

$$V_3=\frac{785}{1000}=0.785$$

1 year spot rate:

$$s_T=V_T^{-1/T}-1$$

Substituting $T=1$ and $V_1=0.931$

$$s_1=(0.931)^{-1}-1=\frac{1}{0.931}-1$$

$$s_1\approx0.074114\approx7.41\%$$

3 year spot rate: 

$$s_3=(0.785)^{-1/3}-1$$

$$s_3\approx0.084035\approx8.40\%$$

The 1 year spot rate is approximately 7.41%, while the 3 year spot rate is approximately 8.40%.

(b) The forward rate applies to an investment beginning at the end of year 1 and ending at the end of year 3. So length of the forward investment period is $$3-1=2$$

Using the forward rate formula based on zero-coupon bond prices:

$$f_{n_1,n_2}=(\frac{V_{n_1}}{V_{n_2}})^{\frac{1}{n_2-n_1}}-1$$

Substituting:

$$f_{1,3}=(\frac{0.931}{0.785})^{\frac{1}{3-1}}-1=(\frac{0.931}{0.785})^{1/2}-1$$

$$f_{1,3}\approx0.089030\approx8.90\%$$

The 2 year forward rate is 8.90%, this is the effective annual rate agreed today for an investment beginning in 1 year and ending in 3 years' time.

### Exercise 4.7 

## Question ##

Suppose that a broker quotes the price of unit zero-coupon bonds, with maturity times of (0.5, 1.0, 1.5, 2.0) years, to be respectively:

$$(0.95,0.92,0.86,0.84)$$

What are these numbers also called?

Calculate the no-arbitrage price of a 2-year bond with face value £500,000, semi-annual coupons at a rate of 4% per annum, and no redemption payment.

## Answer ##

The quoted prices of zero-coupon bonds are also called discount factors which represent the present value of £1 received at a specified future date:

$$D(0.5)=0.95$$

$$D(1)=0.92$$

$$D(1.5)=0.86$$

$$D(2)=0.84$$

Using the coupon payment formula, $$C=\frac{Pc}{m}$$

Substituting, $P=500000$, $c=0.04$, $m=2$: 

$$C=\frac{500000(0.04)}{2}=10000$$ 

The bond has a maturity of two years and pays semi-annual coupons, there are four coupon payments of £10,000. 

Since, there is no redemption payment, the face value is not added to the final coupon.

Using the general bond valuation formula:

$$PV=\sum_{i=1}^{n}C_iD(T_i)$$

Since all coupon payments are equal:

$$PV=10000(0.95+0.92+0.86+0.84)$$

$$PV=10000(3.57)$$

$$PV=35700$$

Therefore, the no-arbitrage price of the bond is £35,700.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
