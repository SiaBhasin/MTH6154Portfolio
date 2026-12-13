# 4. Bonds and the Term Structure of Interest Rates

[Back to contents](../README.md)

## Summary

In previous lessons, we looked at how interest rates affect the value of money over time and how investors can manage the risks caused by changes in interest rates.

This lesson applies present value analysis and the no-arbitrage principle to the valuation of bonds. It also introduces bond yields, spot rates and forward rates, explaining how the term structure of interest rates affects the valuation of future cash flows.

### 4.1 Bonds and their characteristics

#### What is a bond? 

A bond is a debt instrument through which an investor lends money to an issuer, typically a government or company. In return, the issuer agrees to make specified future payments, which may include regular coupons and a final repayment.

#### Key bond terminology
- **Issue price:** The price at which the bond is initially sold.
- **Face value:** The nominal amount used to calculate coupon payments.
- **Maturity:** The date on which the bond expires.
- **Coupon:** A regular interest payment made to the bondholder.
- **Coupon rate:** The annual coupon amount expressed as a percentage of face value.
- **Redemption value:** The amount repaid at maturity.
- **Zero-coupon bond:** A bond that makes no coupon payments and provides a single payment at maturity.

#### Calculating coupon payments

The coupon payment depends on the bond's face value, annual coupon rate and how often interest is paid: 

$$C=\frac{Pc}{m}$$

Where $C$ is the coupon payment, $P$ is the face value, $c$ is the annual coupon rate and $m$ is the number of coupon payments per year.

#### Redemption value 

The redemption value is the amount paid to the investor when the bond reaches maturity:

$$\text{Redemption value}=RP$$

Where $R$ is the redemption factor and $P$ is the face value.

There are three possible situations:

- $R=1$: The bond is redeemed at par, meaning the investor receives the full face value.
- $R>1$: The bond is redeemed above par, meaning the investor receives more than the face value.
- $R<1$: The bond is redeemed below par, meaning the investor receives less than the face value.

### 4.2 Present value of a bond

#### Bond valuation 

A bond produces payments at different points in the future. To work out how much the bond is worth today, we need to calculate the present value of these payments. The value of a bond consists of two parts, the present value of all future coupon payments and the present value of the redemption payment. Each payment must be discounted because money received in the future is worth less than the same amount received today.

#### Present value of a zero-coupon bond

A zero-coupon bond makes a single payment at maturity. For a bond with redemption payment $RP$, maturity $T$ and effective annual interest rate $r$:

$$PV=\frac{RP}{(1+r)^T}$$

A unit zero-coupon bond pays £1 at maturity. Its present value is:

$$V_T=\frac{1}{(1+r)^T}=D(T)$$

The price of a unit zero-coupon bond is equal to the discount factor for its maturity.

#### Present value of a bond with annual coupons

For a bond that pays annual coupons and has a redemption payment at maturity, the present value is:

$$PV=\sum_{i=1}^{T}\frac{C}{(1+r)^i}+\frac{RP}{(1+r)^T}$$

This assumes annual coupons, an effective annual interest rate and a whole year maturity.

#### Bonds with multiple coupon payments per year

If a bond pays $m$ equally spaced coupons per year, each coupon payment is:

$$C=\frac{Pc}{m}$$

For a bond maturing in $T$ years, with effective annual interest rate $r$ and $mT$ coupon payments:

$$PV=\sum_{i=1}^{mT}\frac{C}{(1+r)^{i/m}}+\frac{RP}{(1+r)^T}$$

The payment times are expressed in years rather than simply counting the number of coupon periods.

#### General bond valuation using discount factors

When interest rates differ across maturities, each payment must be discounted using the discount factor associated with its payment date.

$$PV=\sum_{i=1}^{n}C_iD(t_i)+RPD(T)$$

where $C_i$ is the coupon paid at time $t_i$ and $T$ is the bond's maturity.

This allows us to value bonds without assuming that the same interest rate applies to every payment.

### 4.3 The no-arbitrage principle and fair pricing

#### Arbitrage and the no-arbitrage principle

An arbitrage opportunity arises when an investor can construct a portfolio requiring no initial net investment, with no possibility of financial loss and a possibility of positive profit.

Let $P(0)$ represent the initial portfolio value and $P(T)$ its value at a future time.

An investment represents an arbitrage opportunity when the following conditions are met:
- Zero initial net investment: $P(0)=0$.
- No possibility of a financial loss: $\mathbb{P}(P(T)\geq0)=1$.
- A positive probability of making a profit: $\mathbb{P}(P(T)>0)>0$.

These conditions mean that an investor can make a profit without needing an initial net investment or risking a financial loss. 

The no-arbitrage principle assumes that such opportunities do not exist in a frictionless financial market, where assets can be bought and sold without transaction costs or restrictions.

#### The law of one price

Under the no-arbitrage principle, two investments generating identical future cash flows must have the same price today.

$$P_A=P_B$$

If their prices differed, an investor could buy the cheaper investment and sell the more expensive one. The future payments would cancel, leaving a risk-free profit. This principle allows bonds to be valued by constructing portfolios that replicate their future cash flows.

#### Replicating portfolios

A replicating portfolio is a collection of financial instruments that produces the same future cash flows as another instrument.

Consider a bond that pays £50 after one year and £1,050 after two years. Its cash flows can be replicated by purchasing 50 one-year unit zero-coupon bonds and 1,050 two-year unit zero-coupon bonds.

Under the law of one price:

$$P_0=50V_1+1050V_2$$

Since the price of a unit zero-coupon bond equals its discount factor:

$$P_0=50D(1)+1050D(2)$$

The no-arbitrage price of a bond equals the present value of its future cash flows.

### 4.4 Bond yield

#### Yield to maturity

The bond yield, also known as the yield to maturity, is the effective annual interest rate that equates the current purchase price of a bond to the present value of its future payments. It is equivalent to the internal rate of return of the bond's cash-flow stream.

The bond yield satisfies:

$$P_0=\sum_{i=1}^{n}\frac{C_i}{(1+r)^{t_i}}+\frac{RP}{(1+r)^T}$$

where $P_0$ is the purchase price and $r$ is the unknown effective annual yield.

Unlike a standard present value calculation, the price is known and we solve for the interest rate that makes the equation balance.

The yield can be compared with the investor's required rate of return. For conventional bond cash flows, the bond offers positive net present value if its yield exceeds the required return, zero net present value if the rates are equal, and negative net present value if its yield is below the required return.

#### Relationship between bond yield and coupon rate

For a bond that pays annual coupons and is redeemed at par, the relationship between its coupon rate and yield depends on its market price relative to its face value.

| Market price | Bond classification | Relationship |
|---|---|---|
| Above face value | Premium | Yield below coupon rate |
| Equal to face value | Par | Yield equals coupon rate |
| Below face value | Discount | Yield above coupon rate |

When the redemption value differs from the face value or coupon payments occur more frequently than annually, the relationship must be adjusted for these assumptions.

For a fixed set of positive future cash flows, bond prices and yields have an inverse relationship. As the yield increases, the present value of future payments decreases.

![Bond Price and Yield Relationship](../images/04-BondPriceYield.png)

### 4.5 Term structure of interest rates and spot rates

#### Term structure of interest rates

Interest rates can differ depending on the maturity of an investment. The term structure of interest rates describes the relationship between interest rates and the length of time until maturity.

#### Spot rates

A spot rate is the effective annual interest rate associated with an investment beginning today and ending at a specified future date. Different spot rates can therefore be used to discount payments occurring at different maturities.

#### Calculating spot rates

Let $r_T$ be the annualised simple interest rate for an investment lasting $T$ years.

Equating the accumulation factors under simple and compound interest gives:

$$(1+s_T)^T=1+r_TT$$

Rearranging:

$$s_T=(1+r_TT)^{1/T}-1$$

This converts an annualised simple interest rate into an equivalent effective annual spot rate.

#### Spot rates and discount factors

The discount factor for a payment received after $T$ years is:

$$D(T)=\frac{1}{1+r_TT}=\frac{1}{(1+s_T)^T}$$

Since the no-arbitrage price of a unit zero-coupon bond equals its discount factor:

$$V_T=D(T)$$

Therefore, the spot rate can be calculated from the unit zero-coupon bond price:

$$s_T=V_T^{-1/T}-1$$

### 4.6 Forward rates

#### Forward rates and forward rate agreements

A forward rate is an interest rate implied by current market prices for an investment beginning at a future date.

Unlike a spot rate, which applies to an investment beginning today, a forward rate applies to an investment beginning in the future.

A forward rate agreement allows parties to agree on a rate today for borrowing or lending over a future period.

#### Deriving the forward rate

Consider two investment strategies:

- Invest £1 today until year $n_2$, using the spot rate $s_{n_2}$.
- Invest £1 today until year $n_1$, then reinvest until year $n_2$ using the forward rate $f_{n_1,n_2}$.

Under the no-arbitrage principle, both strategies must produce the same accumulated value:

$$(1+s_{n_2})^{n_2}=(1+s_{n_1})^{n_1}(1+f_{n_1,n_2})^{n_2-n_1}$$

Rearranging:

$$f_{n_1,n_2}=(\frac{(1+s_{n_2})^{n_2}}{(1+s_{n_1})^{n_1}})^{\frac{1}{n_2-n_1}}-1$$

#### Forward rates using zero-coupon bond prices

Using the relationship between spot rates and the prices of unit zero-coupon bonds:

$$f_{n_1,n_2}=(\frac{V_{n_1}}{V_{n_2}})^{\frac{1}{n_2-n_1}}-1$$

#### Relationship between spot rates and forward rates

A forward rate beginning at time zero is equivalent to the corresponding spot rate:

$$f_{0,T}=s_T$$

This is because both rates apply to an investment beginning today and ending at time $T$.

#### Relationship between consecutive forward rates

Investing from year $a$ to year $b$, and then from year $b$ to year $c$, must produce the same accumulated return as investing directly from year $a$ to year $c$.

$$(1+f_{a,b})^{b-a}(1+f_{b,c})^{c-b}=(1+f_{a,c})^{c-a}$$

Forward rates are determined by current spot rates under the no-arbitrage principle. They are not guaranteed predictions of future market interest rates. The relationship between spot rates and implied forward rates can also be examined graphically using Bank of England market data.

![UK Spot and Implied Forward Rates](../images/04-YieldCurve.png)

## My example

Valuing a bond using the UK government yield curve
 
An investor is considering purchasing a hypothetical four-year government bond with a face value of £500. The bond pays annual coupons at a rate of 5% and is redeemable at par.

Rather than assuming a constant interest rate across all maturities, the bond will be valued using the UK government nominal spot curve published by the Bank of England on 10 December 2026.

| Maturity (years) | Continuously compounded spot rate |
|---:|---:|
| 1 | 4.4814% |
| 2 | 4.6638% |
| 3 | 4.7145% |
| 4 | 4.7409% |

Source: [Bank of England Yield Curves](https://www.bankofengland.co.uk/statistics/yield-curves), UK nominal government spot curve, 10 December 2026.

The interest rates are obtained from market data but the bond's characteristics are assumptions.

(a) Determine the bond's annual coupon payment and cash flows.

The annual coupon payment is:

$$C=500(0.05)=25$$

The bondholder receives £25 at the end of each year. At maturity, the bondholder also receives the face value of £500.

The final cash flow is therefore:

$$CF_4=25+500=525$$

(b) Calculate the effective annual spot rate and unit zero-coupon bond price for each maturity.

Let $z_T$ denote the continuously compounded spot rate for maturity $T$.

Effective annual spot rate:

$$s_T=e^{z_T}-1$$

The one-year effective spot rate is:

$$s_1=e^{0.04481449}-1$$

$$s_1=4.5834\%$$

The price of a unit zero-coupon bond paying £1 at maturity is:

$$D(T)=e^{-z_T T}$$

For the one-year maturity:

$$D(1)=e^{-0.04481449}=0.956175$$

Repeating the calculations for each maturity gives:

| Maturity (years) | Effective spot rate | Unit zero-coupon bond price |
|---:|---:|---:|
| 1 | 4.5834% | 0.956175 |
| 2 | 4.7743% | 0.910941 |
| 3 | 4.8274% | 0.868111 |
| 4 | 4.8551% | 0.827259 |

The price of a unit zero-coupon bond decreases with maturity because a payment received further in the future is discounted over a longer period.

(c) Calculate the theoretical price of the coupon bond using the term structure of interest rates.

Each cash flow is discounted using the discount factor corresponding to its payment date:

$$V=\sum_{t=1}^{T}CF_tD(t)$$

Substituting the bond's cash flows:

$$V=25D(1)+25D(2)+25D(3)+525D(4)$$

$$V=25(0.956175)+25(0.910941)+25(0.868111)+525(0.827259)$$

$$V\approx502.69$$

The theoretical price of the bond is £502.69.

(d) Calculate the implied annual forward rate for an investment beginning in one year and ending in three years.

Let the forward rate be denoted by $f_{1,3}$.

Using zero-coupon bond prices:

$$f_{1,3}=(\frac{D(1)}{D(3)})^{1/2}-1$$

Substituting:

$$f_{1,3}=(\frac{0.956175}{0.868111})^{1/2}-1$$

$$f_{1,3}=4.9497\%$$

The implied annual forward rate between years one and three is approximately 4.9497%.

(e) Determine the bond's yield to maturity and explain whether the bond trades at a premium or discount at its theoretical price.

Let $y$ denote the yield to maturity.

$$502.691722=\frac{25}{1+y}+\frac{25}{(1+y)^2}+\frac{25}{(1+y)^3}+\frac{525}{(1+y)^4}$$

Solving numerically using Excel's Goal Seek function:

$$y\approx4.8487\%$$

The result can also be verified using Excel's RATE function.

The theoretical bond price exceeds its face value:

$$502.69>500$$

The bond therefore trades at a premium of £2.69. Its yield to maturity is below its 5% coupon rate because the investor pays more than the face value that will be repaid at maturity.

## Solved exercises

### Exercise 4.6 

**Question**

Suppose that the no-arbitrage price of 1,000 zero-coupon bonds each with maturity 1 year is £931 and that the no-arbitrage price of 1,000 zero-coupon bonds each with maturity 3 years is £785.

Calculate: 

(a) The spot rates $s_1$ and $s_3$.

(b) The 2-year forward rate $f_{1,3}$

**Solution**

(a) Given prices are for 1000 bonds, so need to first calculate price of a single zero-coupon bond. 

For the 1 year bond:

$$V_1=\frac{931}{1000}=0.931$$

For the 3 year bond:

$$V_3=\frac{785}{1000}=0.785$$

1 year spot rate:

$$s_T=V_T^{-1/T}-1$$

Substituting $T=1$ and $V_1=0.931$

$$s_1=(0.931)^{-1}-1=\frac{1}{0.931}-1$$

$$s_1\approx0.074114\approx7.4114\%$$

3 year spot rate: 

$$s_3=(0.785)^{-1/3}-1$$

$$s_3\approx0.084035\approx8.4035\%$$

The 1 year spot rate is approximately 7.4114%, while the 3 year spot rate is approximately 8.4035%.

(b) The forward rate applies to an investment beginning at the end of year 1 and ending at the end of year 3. So length of the forward investment period is $$3-1=2$$

Using the forward rate formula based on zero-coupon bond prices:

$$f_{n_1,n_2}=(\frac{V_{n_1}}{V_{n_2}})^{\frac{1}{n_2-n_1}}-1$$

Substituting:

$$f_{1,3}=(\frac{0.931}{0.785})^{\frac{1}{3-1}}-1=(\frac{0.931}{0.785})^{1/2}-1$$

$$f_{1,3}\approx0.089030\approx8.9030\%$$

The implied effective annual forward rate for investing between years one and three is approximately 8.9030%. It exceeds both the one-year and three-year spot rates.

### Exercise 4.7 

**Question**

Suppose that a broker quotes the price of unit zero-coupon bonds, with maturity times of (0.5, 1.0, 1.5, 2.0) years, to be respectively:

$$(0.95,0.92,0.86,0.84)$$

What are these numbers also called?

Calculate the no-arbitrage price of a 2-year bond with face value £500,000, semi-annual coupons at a rate of 4% per annum, and no redemption payment.

**Solution**

The quoted prices of zero-coupon bonds are also called discount factors which represent the present value of £1 received at a specified future date:

$$D(0.5)=0.95$$

$$D(1)=0.92$$

$$D(1.5)=0.86$$

$$D(2)=0.84$$

Using the coupon payment formula, $$C=\frac{Pc}{m}$$

Substituting, $P=500000$, $c=0.04$, $m=2$: 

$$C=\frac{500000(0.04)}{2}=10000$$ 

The bond has a maturity of two years and pays semi-annual coupons, there are four coupon payments of £10,000. 

Since there is no redemption payment, the bond's face value is used only to calculate its coupon payments. No additional payment is made at maturity.

Using the general bond valuation formula:

$$PV=\sum_{i=1}^{n}C_iD(T_i)$$

Since all coupon payments are equal:

$$PV=10000(0.95+0.92+0.86+0.84)$$

$$PV=10000(3.57)$$

$$PV=35700$$

Therefore, the no-arbitrage price of the bond is £35,700.

## Spreadsheet

[04-Bonds.xlsx](../spreadsheets/04-Bonds.xlsx)

The spreadsheet applies the bond valuation methods covered in this lesson using the UK government nominal spot curve published by the Bank of England on 10 December 2026.

- What it does: Calculates theoretical bond prices, yields to maturity, zero-coupon bond prices and implied forward rates using market-derived interest rates.

- Which cells to change: Adjust the face value, coupon rate, redemption percentage, interest rate shift and trial yield using the blue input cells C5:C9 in the Bond Valuation worksheet.

- What to look at: Observe how changes in bond characteristics and interest rates affect the theoretical bond price, yield to maturity and premium or discount classification. The Yield Analysis worksheet also shows the relationship between spot and implied forward rates.

The spreadsheet also looks at how parallel shifts in the original market spot curve affect the bond's theoretical value.

![Bond Price Sensitivity to Interest Rate Shocks](../images/04-InterestRateShocks.png)
