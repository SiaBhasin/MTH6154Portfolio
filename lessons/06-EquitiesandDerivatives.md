# 6. Equities and their Derivatives 

[Back to contents](../README.md)

## Summary
This lesson explores how equities and financial derivatives are traded and valued. Unlike bonds, shares do not provide guaranteed future payments and sp investors face uncertainty about their returns. Derivatives allow investors to manage this uncertainty or speculate on future changes in asset prices.

### 6.1 Shares and derivatives

What is a share?

A share, also known as an equity, represents partial ownership of a company. When someone buys a share, they may earn a return in two ways:
- Capital gains: selling the share at a higher price than they originally paid.
- Dividends: payments made to shareholders from the company's profits or reserves.

The market capitalisation of a company is the total market value of its outstanding shares.

$$\\text{Market capitalisation}=\text{Share price}\times\text{Number of outstanding shares}\$$

What is a derivative?

A derivative is a financial contract whose value depends on another asset, known as the underlying asset. For example, the value of an option on a share depends on the price of that share.

Derivatives can be used for:
- Hedging: reducing exposure to financial risk, for example protecting against a fall in the value of an investment.
- Speculation: taking on risk in the hope of making a profit from changes in market prices.

In this topic, we assume a frictionless market, meaning that there are no transaction costs, investors can borrow and lend at the risk free rate and short selling is possible. Short selling involves borrowing a share, selling it and buying it back later to return it. We also assume that shares do not pay dividends unless otherwise stated.

### 6.2 Forward contracts

What is a forward contract?
A forward contract is an agreement between two parties to buy or sell an asset at a specified future date for a price agreed today.
- Long position: the buyer agrees to purchase the asset.
- Short position: the seller agrees to deliver the asset.

Long and short forward payoffs

Suppose an investor agrees today to buy a share for £100 in one year's time. If the share is worth £120 after one year, the investor can purchase it for £100, giving a payoff of £20. However, if the share is worth £80, they must still pay £100, giving a payoff of -£20.

The payoff of a long forward contract is:

$$\\text{Long forward payoff}=S(T)-F\$$

The seller of the forward has the opposite payoff to the buyer. The payoff of a short forward contract is:

$$\\text{Short forward payoff}=F-S(T)\$$

where $S(T)$ is the price of the share at maturity, $T$, and $F$ is the agreed forward price.

Calculating a fair forward price

An arbitrage opportunity is a strategy that requires no net initial investment, cannot produce a loss and has a chance of producing a positive profit. Under the no-arbitrage principle, two strategies that produce the same future cash flows should have the same value today.

An investor could either buy the share today for $S(0)$, or enter a forward contract and invest enough money today to pay $F$ at maturity. Both strategies give the investor the same share at time $T$. Buying today costs $S(0)$, whereas funding the future forward payment costs the present value of $F$, which is $FD(T)$.

$$\\S(0)=FD(T)\$$

$$\\F=\frac{S(0)}{D(T)}\$$

$$\\D(T)=e^{-rT}\$$

$$\\F=S(0)e^{rT}\$$

The forward price accounts for the cost of buying the share today and financing it until maturity. It is not necessarily a prediction of the future share price. A fair forward has zero initial contract value.

### 6.3 Options and their payoffs

What is an option?
Unlike a forward contract, an option gives the buyer the right, but not the obligation, to buy or sell an asset at a predetermined price, known as the strike price ($K$). The buyer pays a premium for this flexibility.

Call and put options

Payoff vs profit

European and American options

### 6.4 Put-call parity

What is put-call parity?

Deriving put-call parity

### 6.5 Risk-neutral probabilities and arbitrage

Risk-neutral probabilities

The arbitrage theorem

Risk-neutral pricing of shares

### 6.6 Pricing European options

Discounting expected payoffs

Pricing using discrete outcomes

How the strike price affects option prices

## My example

## Solved exercises

### Exercise 6. 

## Question ##

## Answer ##

### Exercise 6

## Question ##

## Answer ##

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

