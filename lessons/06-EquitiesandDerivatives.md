# 6. Equities and their Derivatives 

[Back to contents](../README.md)

## Summary
This lesson explores valuation of equities and financial derivatives. Unlike bonds, shares do not provide guaranteed future payments, making investment returns uncertain. Derivatives allow investors to manage this uncertainty or speculate on future changes in asset prices. Their valuation relies on the principle of no-arbitrage and risk-neutral pricing.

### 6.1 Shares and derivatives

#### Shares

A share, also known as an equity, represents partial ownership of a company. Investors may earn returns through capital gains and dividend payments.

The market capitalisation of a company is the total market value of its outstanding shares:

$$\text{Market capitalisation}=\text{Share price}\times\text{Number of outstanding shares}$$

#### Derivatives

A derivative is a financial contract whose value depends on an underlying asset, such as a share.

Derivatives can be used for:

- Hedging: Reducing exposure to financial risk.
- Speculation: Taking on risk to profit from anticipated price movements.

Throughout this lesson, we assume a frictionless market with no transaction costs, borrowing and lending at the risk-free rate, and unrestricted short selling. Shares are assumed not to pay dividends unless otherwise stated.

### 6.2 Forward contracts

A forward contract is an agreement to buy or sell an asset at a predetermined price on a specified future date.

- The long position agrees to purchase the asset.
- The short position agrees to sell the asset.

Let $S(T)$ denote the share price at maturity and $F$ the agreed delivery price.

The payoffs at maturity are:

$$\text{Long forward payoff}=S(T)-F$$

$$\text{Short forward payoff}=F-S(T)$$

Both parties are obliged to fulfil the contract, regardless of the share price at maturity.

#### Fair forward price

An arbitrage opportunity allows an investor to make a possible profit without making a net initial investment or risking a loss. Under the no-arbitrage principle, portfolios producing identical future cash flows must have the same value today.

An investor can obtain a share at time $T$ by either purchasing it today or entering a forward contract and investing the present value of the delivery price.

Equating their initial costs:

$$S(0)=FD(T)$$

Fair forward price is:

$$F=\frac{S(0)}{D(T)}$$

Under a constant continuously compounded risk-free interest rate $r$:

$$F=S(0)e^{rT}$$

The forward price accounts for the cost of buying the share today and financing it until maturity. It is not necessarily a prediction of the future share price. A fair forward has zero initial contract value.

### 6.3 Options and their payoffs

An option gives the buyer the right, but not the obligation, to buy or sell an asset at a predetermined price, known as the strike price $K$. The buyer pays a premium for this flexibility.

#### Call options

A call option gives its holder the right to purchase the underlying asset. It is profitable to exercise at maturity when $S(T)>K$.

$$\text{Call payoff}=\max(S(T)-K,0)$$

#### Put options

A put option gives its holder the right to sell the underlying asset. It is profitable to exercise at maturity when $S(T)<K$.

$$\text{Put payoff}=\max(K-S(T),0)$$

The writer of an option receives the premium and has the opposite payoff to the holder.

#### Payoff and profit

The payoff is the amount received at maturity, whereas profit also accounts for the premium paid.

Let $C(0)$ and $P(0)$ denote the initial call and put premiums respectively.

Ignoring the time value of the premium:

$$\text{Call profit}=\max(S(T)-K,0)-C(0)$$

$$\text{Put profit}=\max(K-S(T),0)-P(0)$$

#### European and American options

A European option can only be exercised at maturity, whereas an American option can be exercised at any time up to and including maturity.

### 6.4 Put-call parity

Put-call parity establishes a no-arbitrage relationship between European call and put options with the same underlying asset, strike price and maturity.

Consider two portfolios:

- Portfolio A: A European call option and a risk-free investment paying $K$ at maturity.
- Portfolio B: A European put option and one share.

| Portfolio component | If the share price is below the strike | If the share price is at or above the strike |
|---|---:|---:|
| Call option | 0 | S(T) - K |
| Risk-free investment | K | K |
| **Portfolio A** | **K** | **S(T)** |
| | | |
| Put option | K - S(T) | 0 |
| Share | S(T) | S(T) |
| **Portfolio B** | **K** | **S(T)** |

At maturity, both portfolios have a value of:

$$\max(S(T),K)$$

Since their future payoffs are identical, their initial values must also be equal:

$$C(0)+KD(T)=P(0)+S(0)$$

Rearranging:

$$C(0)-P(0)=S(0)-KD(T)$$

Under continuous compounding:

$$C(0)-P(0)=S(0)-Ke^{-rT}$$

Put-call parity allows the price of one option to be calculated from the price of the other and can be used to identify inconsistencies in option prices.

### 6.5 Risk-neutral probabilities and arbitrage

#### Risk-neutral probabilities

Risk-neutral probabilities are probabilities used for valuation under the no-arbitrage principle. They are not necessarily the actual probabilities of future market outcomes.

Under risk-neutral probabilities, the expected return on a non-dividend-paying share equals the risk-free rate.

Denoting the risk-neutral probability measure by $Q$:

$$S(0)=D(T)\mathbb{E}_Q(S(T))$$

Under continuous compounding:

$$\mathbb{E}_Q(S(T))=S(0)e^{rT}$$

For a share with possible terminal prices $S_1,S_2,\ldots,S_n$ and corresponding risk-neutral probabilities $q_1,q_2,\ldots,q_n$:

$$S(0)=D(T)\sum_{j=1}^{n}q_jS_j$$

The probabilities must satisfy:

$$\sum_{j=1}^{n}q_j=1$$

A market is arbitrage-free if and only if an equivalent risk-neutral probability measure exists, allowing future payoffs to be valued at their risk-neutral expectation discounted at the risk-free rate.

### 6.6 Pricing European options

The value of a European option is obtained by discounting its expected payoff under risk-neutral probabilities.

For a European call:

$$C(0)=D(T)\mathbb{E}_Q(\max(S(T)-K,0))$$

For a European put:

$$P(0)=D(T)\mathbb{E}_Q(\max(K-S(T),0))$$

If the share price has a discrete set of possible outcomes, these become:

$$C(0)=D(T)\sum_{j=1}^{n}q_j\max(S_j-K,0)$$

$$P(0)=D(T)\sum_{j=1}^{n}q_j\max(K-S_j,0)$$

Holding other assumptions constant, increasing the strike price reduces or leaves the value of a call option unchanged and increases or leaves the value of a put option unchanged. 

## My example

## Solved exercises

### Exercise 6. 

**Question**

**Solution**

### Exercise 6

**Question**

**Solution**

## Spreadsheet

[06-EquitiesAndDerivatives.xlsx](../spreadsheets/06-EquitiesAndDerivatives.xlsx) what it
does, which cells to change and what to look at.

