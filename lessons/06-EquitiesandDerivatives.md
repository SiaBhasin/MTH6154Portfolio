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

The diagram shows how the payoffs of long and short forward positions respond to changes in the share price at maturity.

![Long and Short Forward Payoffs](../images/06-ForwardPayoffs.png)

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

![European Call and Put Option Payoffs](../images/06-OptionPayoffs.png)

#### Payoff and profit

The payoff is the amount received at maturity, whereas profit also accounts for the premium paid.

Let $C(0)$ and $P(0)$ denote the initial call and put premiums respectively.

Ignoring the time value of the premium:

$$\text{Call profit}=\max(S(T)-K,0)-C(0)$$

$$\text{Put profit}=\max(K-S(T),0)-P(0)$$

Accounting for the cost of the option premium shifts the break-even prices away from the strike price.

![European Option Profits and Break-Even Prices](../images/06-OptionProfits.png)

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

Valuation of equity derivatives using risk-neutral probabilities

An investor is considering purchasing derivatives on a non-dividend-paying share currently trading at £100.

The continuously compounded risk-free interest rate is 4% per annum. After one year, the share price is assumed to take one of two possible values: £80 or £130.

European call and put options are available with a strike price of £105 and a maturity of one year.

(a) Calculate the fair one-year forward price.

The discount factor is:

$$D(1)=e^{-0.04}=0.960789$$

Using the no-arbitrage forward pricing formula:

$$F=\frac{S(0)}{D(T)}$$

$$F=100e^{0.04}$$

$$F=£104.08$$

The fair forward delivery price is higher than the current share price due to the cost of financing the share over the investment period.

(b) Determine the risk-neutral probabilities associated with the two possible share prices.

Let $q$ denote the risk-neutral probability of the share price increasing to £130. The probability associated with the lower share price is therefore $1-q$.

Under risk-neutral valuation:

$$S(0)=D(T)\mathbb{E}_Q(S(T))$$

Therefore:

$$100=e^{-0.04}(130q+80(1-q))$$

Multiplying both sides by $e^{0.04}$:

$$100e^{0.04}=130q+80-80q$$

$$50q=100e^{0.04}-80$$

$$q=\frac{100e^{0.04}-80}{50}$$

$$q=0.481622$$

$$1-q=0.518378$$

The risk-neutral probability of the higher share price is 48.16%, while the probability of the lower share price is 51.84%.

(c) Calculate the fair prices of the European call and put options.

The option payoffs under each possible outcome are:

| Terminal share price | Call payoff | Put payoff |
|---:|---:|---:|
| £80 | £0 | £25 |
| £130 | £25 | £0 |

**European call option**

$$C(0)=D(T)\mathbb{E}_Q(\max(S(T)-K,0))$$

$$C(0)=e^{-0.04}(0.481622\times25+0.518378\times0)$$

$$C(0)=£11.57$$

**European put option**

$$P(0)=D(T)\mathbb{E}_Q(\max(K-S(T),0))$$

$$P(0)=e^{-0.04}(0.481622\times0+0.518378\times25)$$

$$P(0)=£12.45$$

(d) Verify that put-call parity holds.

Put-call parity requires:

$$C(0)-P(0)=S(0)-Ke^{-rT}$$

Using the calculated option prices:

$$C(0)-P(0)=11.568422-12.451314$$

$$C(0)-P(0)\approx-0.882891$$

RHS:

$$100-105e^{-0.04}\approx-0.882891$$

Both sides are equal, confirming that the calculated option prices satisfy put-call parity.

## Solved exercises

### Exercise 6.3 

**Question**

Write down an expression of put-call parity if interest is continuously compounded.

**Solution**

For European call and put options with the same strike price, maturity and non-dividend-paying underlying share, put-call parity states:

$$C(0)+Ke^{-rT}=P(0)+S(0)$$

Rearranging:

$$C(0)-P(0)=S(0)-Ke^{-rT}$$

where:

- $C(0)$ is the current European call price.
- $P(0)$ is the current European put price.
- $S(0)$ is the current share price.
- $K$ is the strike price.
- $r$ is the continuously compounded risk-free interest rate.
- $T$ is the time to maturity in years.

This relationship follows from the no-arbitrage principle, since both portfolios produce identical payoffs at maturity.

### Exercise 6.4

**Question**

A stock is currently trading at £12. European call and put options with a maturity of 10 years and a strike price of £30 are priced at £12.50 and £14.50 respectively.

Assuming interest is continuously compounded, use put-call parity to deduce the interest rate.

**Solution**

The given information is:

- Current share price: £12
- Call price: £12.50
- Put price: £14.50
- Strike price: £30
- Maturity: 10 years

Under continuous compounding, put-call parity is:

$$C(0)-P(0)=S(0)-Ke^{-rT}$$

Substituting the given values:

$$12.50-14.50=12-30e^{-10r}$$

$$-2=12-30e^{-10r}$$

Rearranging:

$$30e^{-10r}=14$$

$$e^{-10r}=\frac{14}{30}$$

Taking natural logarithms:

$$-10r=\ln(\frac{14}{30})$$

$$r=-\frac{1}{10}\ln(\frac{14}{30})$$

$$r=0.076214$$

Therefore, the implied continuously compounded annual interest rate is approximately 7.62%.

## Spreadsheet

[06-EquitiesAndDerivatives.xlsx](../spreadsheets/06-EquitiesAndDerivatives.xlsx) 

- What it does: Calculates fair forward prices, risk-neutral probabilities and European option prices, verifies put-call parity and analyses derivative payoffs, profits and break-even prices.

- Which cells to change: Adjust the blue cells C5:C10 in the Derivative Valuation worksheet to change the current share price, strike price, risk-free interest rate, maturity and possible terminal share prices.

- What to look at: Find the calculated derivative prices, validation checks and break-even prices. Observe how changes in the market assumptions affect the payoff diagrams and option valuations.

The strike price sensitivity analysis shows how European call and put option prices respond to changes in the strike price, holding all other assumptions constant.

![Sensitivity of European Option Prices to Strike Price](../images/06-StrikeSensitivity.png)
