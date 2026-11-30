# 4. Bonds and the Term Structure of Interest Rates

[Back to contents](../README.md)

## Summary

In previous topics, looked at how interest rates affect the value of money over time and how investors can manage the risks caused by changes in interest rates.

This topic focuses on bonds and how they are valued. It also introduces the relationship between interest rates and the length of an investment, known as the term structure of interest rates.

### 4.1 Bonds and their characteristics

What is a bond? 

A bond is a financial instrument, a type of loan made by an investor to a borrower, typically a government or company. When an investor buys a bond, they are lending money to the issuer. In return, the issuer agrees to make specified future payments, usually regular interest payments and a final repayment at maturity of the bonds. 

Key bond terminology
- Issue price: The price paid by an investor when the bond is first sold.
- Face value: The original amount of the bond that is due to be repaid.
- Maturity: The date when the bond reaches the end of its agreed term.
- Coupon: The regular interest payment received by the investor.
- Coupon rate: The annual interest payment expressed as a percentage of the bond's face value.
- Redemption value: The amount the investor receives when the bond matures.
- Zero-coupon bond: A bond that does not make regular interest payments. Instead, the investor receives one payment at maturity.

Calculating coupon payments

The coupon payment depends on the bond's face value, annual coupon rate and how often interest is paid: 

$$C=\frac{Pc}{m}$$

Where:
- $C$ is the coupon payment.
- $P$ is the face value.
- $c$ is the annual coupon rate.
- $m$ is the number of coupon payments per year.

Redemption value 

The redemption value is the amount paid to the investor when the bond reaches maturity:

$$RP$$

Where $R$ is the redemption factor and $P$ is the face value.

There are three possible situations:

- $R=1$: The bond is redeemed at par, meaning the investor receives the full face value.
- $R>1$: The bond is redeemed above par, meaning the investor receives more than the face value.
- $R<1$: The bond is redeemed below par, meaning the investor receives less than the face value.

### 4.2 Present value of a bond

Bond valuation 

A bond produces payments at different points in the future. To work out how much the bond is worth today, we need to calculate the present value of these payments. The value of a bond consists of two parts, the present value of all future coupon payments and the present value of the redemption payment. Each payment must be discounted because money received in the future is worth less than the same amount received today.

Present value of a zero-coupon bond

A zero-coupon bond is one of the simplest bonds to value because it only makes one payment, at maturity. It pays £1 at maturity. Assuming an effective annual interest rate $r$, its present value is:

$$PV=\frac{1}{(1+r)^T}$$

Where $T$ represents the number of years until maturity.

Present value of a bond with annual coupons

For a bond that pays annual coupons and has a redemption payment at maturity, the present value is:

$$PV=\sum_{i=1}^{T}\frac{C}{(1+r)^i}+\frac{RP}{(1+r)^T}$$

The first part of the formula calculates the present value of the coupon payments and the second part calculates the present value of the redemption payment.

Where:

- $C$ is the annual coupon payment.
- $R$ is the redemption factor.
- $P$ is the face value.
- $r$ is the annual interest rate.
- $T$ is the maturity of the bond.

General bond valuation using discount factors

The previous formula assumes that same interest rate applies to every payment. But, interest rates can differ depending on when payment is received and so discount factors are used to value each payment separately: 

$$PV=\sum_{i=1}^{n}C_iD(T_i)+RPD(T_n)$$

Where:
- $C_i$ represents each coupon payment.
- $D(T_i)$ is the discount factor for the time when that coupon is received.
- $RP$ is the redemption payment.
- $D(T_n)$ is the discount factor at maturity.

### 4.3 The no-arbitrage principle and fair pricing

Arbitrage means taking advantage of differences in financial prices to make a profit without taking on financial risk.

For example, imagine that two financial investments produce exactly the same future payments. But, one costs £90 and the other costs £100. An investor could buy the cheaper investment for £90 and sell the more expensive one for £100. Since both investments produce the same future payments, their future cash flows cancel each other out. The investor makes an immediate profit of £10 without taking on future cash-flow risk, assuming there are no transaction costs or other restrictions. 

An investment represents an arbitrage opportunity when the following conditions are met:
- The initial investment must be zero, $$P(0)=0$$
- The future value must never be negative, $$P(T)\geq0$$
- There must also be a positive probability of making a profit, $$P(T)>0$$

These conditions mean that an investor can make a profit without needing an initial net investment or risking a financial loss. 

The no-arbitrage principle

The principle states that financial markets should not allow investors to make risk-free profits from differences in the prices of equivalent investments. If an opportunity for arbitrage appears, investors will try to take advantage of it. For example, investors may buy the cheaper investment and sell the more expensive one. This buying and selling activity will tend to reduce the price difference until the arbitrage opportunity disappears.

This principle is based on the assumption of a frictionless financial market, an idealised market where there are no transaction costs, taxes or relevant restrictions on borrowing, lending and trading.

The law of one price 

The law of one price follows from the no-arbitrage principle. It states that two financial investments producing exactly the same future cash flows should have the same price today.

Mathematically, $$P_A=P_B$$

If the two investments had different prices, investors could buy the cheaper one and sell the more expensive one to make a risk-free profit. Under the no-arbitrage principle, their prices must be equal.

Replicating portfolios

A replicating portfolio is a collection of financial investments that produces exactly the same future payments as another financial instrument.

For example, consider a bond that pays, £50 after one year and £1,050 after two years. We could create a replicating portfolio by purchasing 50  zero-coupon bonds that each pay £1 after one year and 1,050 zero-coupon bonds that each pay £1 after two years. The payments from this portfolio would be identical to those of the original bond.

Since both investments produce the same future cash flows, they must have the same price under the no-arbitrage principle. This means that the fair price of a bond can be calculated by adding together the present values of all its future payments.

It also means that the price of a zero-coupon bond is equal to its discount factor, this relationship can be used to calculate the fair value of various financial instruments:

$$V_T=D(T)$$

### 4.4 Bond yield

What is bond yield?

The bond yield, also known as the yield to maturity, is the annual interest rate that makes the present value of a bond's future payments equal to its current purchase price. It measures the return an investor would earn if they purchased the bond and held it until maturity, assuming all contractual payments are made and coupon payments can be reinvested at the same yield. Bond yield is closely related to the internal rate of return (IRR) covered in Topic 2.

The bond yield is calculated using:

$$P_0=\sum_{i=1}^{n}\frac{C_i}{(1+r)^{t_i}}+\frac{RP}{(1+r)^T}$$

Where:
- $P_0$ is the current purchase price.

- $C_i$ is each coupon payment.

- $t_i$ is the time when each coupon is received.

- $RP$ is the redemption payment.

- $T$ is the maturity of the bond.

- $r$ is the unknown bond yield.

The difference from a normal present value calculation is that the bond's purchase price is already known. We are trying to find the interest rate that makes the equation balance.

Relationship between bond yield and coupon rate

The relationship between the coupon rate and bond yield depends on whether the bond is trading above, below or at its face value.

- If bond price above face value, the bond is trading at a premium. Its yield is lower than its coupon rate because the investor pays more than the amount they will receive when the bond matures.

- If bond price equal to face value, the bond is trading at par. Its yield equals its coupon rate.

- If bond price below face value, the bond is trading at a discount. Its yield is higher than its coupon rate because the investor receives the difference between the purchase price and the redemption value in addition to the coupon payments.

### 4.5 Term structure of interest rates and spot rates

The term structure of interest rates

So far, we have assumed that the same interest rate applies regardless of how long money is invested. In reality, interest rates can differ depending on the length of the investment. For example, the interest rate for investing money over one year may be different from the rate for investing over five years.

The term structure of interest rates describes the relationship between interest rates and the length of time until an investment matures. It helps investors understand how interest rates change across different investment periods.

Spot rates

A spot rate is the interest rate that applies to an investment made today and held until a specific future date. It is represented by $s_T$, where $T$ represents the number of years until maturity. Spot rates are useful because they allow us to discount payments using interest rates that reflect their individual maturity dates.

Calculating spot rates from simple interest rates

Suppose $r_T$ represents the annualised simple interest rate for an investment lasting $T$ years. Under simple interest, £1 grows to $$1+r_TT$$.

Under annual compound interest, £1 grows to $$(1+s_T)^T$$.

Both represent the same total return over the same period, we can set them equal, $$(1+s_T)^T=1+r_TT$$:

$$1+s_T=(1+r_TT)^{1/T}$$

$$s_T=(1+r_TT)^{1/T}-1$$

This formula allows us to convert an annualised simple interest rate into an equivalent effective annual spot rate.

Spot rates and discount factors

Spot rates can also be used to calculate discount factors. The discount factor for a payment received after $T$ years is:

$$D(T)=\frac{1}{(1+s_T)^T}$$

A discount factor tells us how much £1 received in the future is worth today. Since a zero-coupon bond pays £1 at maturity, its current price is equal to the corresponding discount factor:

$$V_T=\frac{1}{(1+s_T)^T}$$

We can rearrange this formula to calculate the spot rate:

$$s_T=V_T^{-1/T}-1$$

### spot rate curve?

### 4.6 Forward rates

A forward rate is an interest rate agreed today for an investment that will begin at a future date.

The main difference between a spot rate and a forward rate is when the investment begins. A spot rate applies to an investment starting today, whereas a forward rate applies to an investment starting at a specified point in the future.

For example, $s_3$ is the spot rate for investing today and receiving the payment after three years, $f_{1,3}$ is the annual forward rate for investing from the end of year 1 until the end of year 3.

Forward rate agreements

A forward rate agreement is a financial contract that allows two parties to agree on an interest rate today for borrowing or lending money during a future period. This is useful for businesses and investors who want to reduce uncertainty about future interest rates. For example, a company that expects to borrow money next year may be concerned that interest rates will increase before then. By agreeing on a forward rate today, the company can reduce its exposure to future changes in interest rates.

Deriving the forward rate formula

The forward rate formula can be derived by comparing two different investment strategies.

Suppose an investor has two choices:

Strategy A - Invest for the entire period

The investor places £1 into an investment today and keeps it invested until year $n_2$.

The accumulated value is $$(1+s_{n_2})^{n_2}$$.

Strategy B - Invest in two stages

The investor first invests from today until year $n_1$.

They then reinvest the accumulated amount until year $n_2$, using the forward rate agreed today. The accumulated value is $$(1+s_{n_1})^{n_1}(1+f_{n_1,n_2})^{n_2-n_1}$$.

Under the no-arbitrage principle, both strategies must produce the same final amount:

$$(1+s_{n_2})^{n_2}=(1+s_{n_1})^{n_1}(1+f_{n_1,n_2})^{n_2-n_1}$$

$$(1+f_{n_1,n_2})^{n_2-n_1}=\frac{(1+s_{n_2})^{n_2}}{(1+s_{n_1})^{n_1}}$$

$$f_{n_1,n_2}=(\frac{(1+s_{n_2})^{n_2}}{(1+s_{n_1})^{n_1}})^{\frac{1}{n_2-n_1}}-1$$

This formula allows us to calculate the forward rate using two spot rates.

Forward rates using zero-coupon bond prices

Forward rates can also be calculated directly using the prices of unit zero-coupon bonds. Since zero-coupon bond prices are equal to discount factors, we can use:

$$f_{n_1,n_2}=(\frac{V_{n_1}}{V_{n_2}})^{\frac{1}{n_2-n_1}}-1$$

Relationship between consecutive forward rates

Forward rates can also be combined across different investment periods.

For example, investing from year $a$ to year $b$ and then from year $b$ to year $c$ must produce the same accumulated return as investing directly from year $a$ to year $c$:

$$(1+f_{a,b})^{b-a}(1+f_{b,c})^{c-b}=(1+f_{a,c})^{c-a}$$

This relationship follows from the no-arbitrage principle. It ensures that different investment strategies produce equivalent returns over the same overall period. An important point is that forward rates are not guaranteed predictions of future interest rates. Instead, they are the rates implied by current market prices under the no-arbitrage principle.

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
