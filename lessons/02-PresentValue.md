# 2. Present Value 

[Back to contents](../README.md)

## Summary
When making financial decisions, we often need to compare payments that occur at different points in time. For example, we may want to compare different salary offers, investment opportunities, pension schemes or loan repayment plans. However, simply adding up the payments is not always an appropriate way to compare them because money received at different points in time has different values.

Present value analysis allows us to convert future payments into their equivalent value today, providing a consistent basis for making financial comparisons.

### 2.1 Present value and cash-flow streams

# Time value of money 
The time value of money is the idea that money available today is generally worth more than the same amount of money received in the future, assuming positive interest rates. This is because money received today can be invested to earn interest.

For example, suppose you are offered two options:
- Receive £100 today.
- Receive £100 in one year's time.
If the annual interest rate is 10%, receiving £100 today allows you to invest the money and accumulate £110 after one year.

Therefore, receiving £100 today is financially preferable to receiving £100 in one year's time.

Present Value

The present value (PV) of a future payment is the amount of money that would need to be invested today to obtain that payment at a specified future date.

Present value answers the question, how much is a future payment worth in today's money?

We previously used the compound interest formula to calculate the future value of an investment:

$$PV=\frac{FV}{(1+r)^t}$$

However, if we already know the future payment and want to calculate its value today, we can rearrange the formula by dividing both sides by \((1+r)^t\):

$$PV=FV(1+r)^{-t}$$

Where:
- \(PV\) is the present value of the payment.
- \(FV\) is the future value of the payment.
- \(r\) is the annual interest rate expressed as a decimal, assuming annual compounding.
- \(t\) is the number of years until the payment is received.

Discounting

Discounting is the process of converting a future payment into its present value.

It is essentially the reverse of compounding:
- Compounding moves money forward in time by accounting for accumulated interest.
- Discounting moves money backwards in time by removing the effect of accumulated interest.

The interest rate used to calculate present value is referred to as the discount rate.

The relationship between present value, interest rates and time

A higher discount rate reduces present value. When interest rates are higher, a smaller amount of money needs to be invested today to obtain a particular future payment.
A longer waiting period reduces present value, assuming positive interest rates.
The further into the future a payment is received, the less it is worth today because money available today could earn interest over a longer period.

Present value with different compounding 
The present value formula must account for how frequently interest is compounded.

Annual compounding

When interest is compounded once per year:

$$PV=\frac{FV}{(1+r)^t}$$

Compounding multiple times per year

If interest is compounded \(m\) times per year:

$$PV=\frac{FV}{(1+\frac{r}{m})^{mt}}$$

Here, \(r/m\) represents the interest rate per compounding period, while \(mt\) represents the total number of compounding periods.

Continuous compounding

If interest is compounded continuously at a constant rate:

$$PV=FV e^{-rt}$$

Variable continuous compounding

If the instantaneous interest rate changes over time, we must account for the accumulated interest rate using integration.

$$PV=FV e^{-\int_0^t r(u)du}$$

Alternatively, using the yield curve introduced in the previous chapter:

$$PV=FV e^{-\bar{r}(t)t}$$

Discount factors 

A discount factor represents the present value of £1 received at a particular future date. It is denoted by \(D(T)\), where \(T\) is the number of years until the payment is received. Instead of calculating the entire present value formula for every payment, we can multiply the future payment by its corresponding discount factor.  

$$PV=FV D(T)$$

For annual compounding, the discount factor is:

$$D(T)=\frac{1}{(1+r)^T}$$

Compounding \(m\) times per year:

Using the effective annual interest rate:

Continuous compounding:

Variable continuous compounding:

### 2.2 Present value of multiple cash flows

Cash-flow streams 

A cash-flow stream is a sequence of payments received or made at different points in time.

Each cash flow has two important characteristics:
- Amount: how much money is received or paid.
- Transaction time: when the payment occurs.

Cash-flow streams are commonly found in financial situations such as salaries, pensions, rental income, mortgage repayments and investment returns.

A cash-flow stream consisting of \(n\) annual payments can be represented as 
$$a=(a_1,a_2,\ldots,a_n)$$, where \(a_i\) represents the payment made at the end of year \(i\).

Calculating the present value of a cash-flow stream

Although the total payments in the previous example amount to £6,000, this does not mean the cash-flow stream is worth £6,000 today.

Each payment is received at a different point in time and must therefore be discounted separately.

The present value of a cash-flow stream is calculated by finding the present value of each individual payment and adding them together.

\[PV(a)=PV(a_1)+PV(a_2)+\cdots+PV(a_n)\]

Substituting the present value formula for each payment:
\[PV(a)=\frac{a_1}{1+r}+\frac{a_2}{(1+r)^2}+\cdots+\frac{a_n}{(1+r)^n}\]

Using summation notation, this can be written more concisely as:

$$PV(a)=\sum_{i=1}^{n}\frac{a_i}{(1+r)^i}$$

Where:
- \(a_i\) is the payment received at the end of year \(i\).
- \(r\) is the annual discount rate.
- \(i\) identifies the year in which each payment occurs.
- \(n\) is the total number of annual payments.
- \(\sum\) indicates that the individual present values are added together.

Present value using discount factors
Cash flows do not necessarily occur at regular annual intervals. For example, payments could be received after six months, two years and five years.

We can account for irregular payment times using discount factors. If payments \(a_1,a_2,\ldots,a_n\) occur at times \(t_1,t_2,\ldots,t_n\), their present value is: 

$$PV=\sum_{i=1}^{n}D(t_i)a_i$$

### 2.3 Net present value (NPV)

What is net present value? 
Calculating the present value of future cash flows tells us how much the future payments generated by an investment are worth today. However, most investments require an initial payment or expenditure. To determine whether an investment is financially worthwhile, we must compare the present value of its future returns with the amount it costs to undertake the investment.

Net present value (NPV) measures the difference between the present value of an investment's future net cash flows and its initial cost.

\[NPV=PV\text{ of future cash flows}-\text{Initial cost}\] 

For an investment with multiple future cash flows:

$$NPV=\sum_{k=1}^{n}\frac{C_k}{(1+r)^{t_k}}-C_0$$

Where:
- \(C_0\) is the initial investment cost, treated as a positive amount that is subtracted.
- \(C_k\) is the net cash flow received at time \(t_k\).
- \(r\) is the discount rate or required rate of return.
- \(t_k\) is the time at which the cash flow occurs.
- \(n\) is the number of future cash flows.

The required rate of return
The required rate of return represents the minimum return an investor expects to earn for undertaking an investment. It reflects the opportunity cost of investing money in one project rather than another and may also account for investment risk. For example, if an investor requires a return of 8%, the investment's future cash flows are discounted at 8% to determine whether the investment generates sufficient value.

Present value vs net present value
Present value measures what future payments are worth today, whereas net present value also accounts for the cost of obtaining those payments.

For example, an investment may generate future payments with a present value of £10,000. However, if the investment costs £12,000 today:
\[NPV=10000-12000=-2000\]

Despite generating valuable future payments, the investment is not financially worthwhile at the chosen discount rate.

For a conventional investment consisting of an initial cost followed by positive future cash flows, there is a negative relationship between the discount rate and NPV.

As the discount rate increases, future cash flows become worth less today, causing NPV to decrease.

### 2.4 Internal rate of return (IRR)

What is the internal rate of return?
When calculating net present value, we choose a discount rate and use it to determine whether an investment is worthwhile.

However, we may instead want to know what rate of return is implied by the investment's cash flows.

The internal rate of return (IRR) is the discount rate at which the net present value of an investment equals zero.

At this rate, the present value of future cash flows is exactly equal to the initial investment cost, \[NPV=0\].

Therefore:

$$0=\sum_{k=1}^{n}\frac{C_k}{(1+IRR)^{t_k}}-C_0$$

The IRR represents the break-even discount rate of the investment.

### 2.5 Annuities and perpetuities

Many financial arrangements involve payments of the same amount at regular intervals. Instead of discounting every payment individually, we can use mathematical shortcuts based on geometric series to calculate their present value.

Annuities
An annuity is a sequence of equal payments made at regular intervals over a fixed period. Examples include regular pension payments over a specified period, fixed mortgage repayments and regular loan repayments.

Suppose an annuity pays an amount \(C\) at the end of each year for \(n\) years.
Since all payments are equal, the cash-flow stream can be represented as:
\[a=(C,C,\ldots,C)\]

The present value of these payments is:
\[PV=\frac{C}{1+r}+\frac{C}{(1+r)^2}+\cdots+\frac{C}{(1+r)^n}\]

Using geometric series, this expression can be simplified to:
$$PV=C\frac{1-(1+r)^{-n}}{r}$$

Where:
- \(C\) is the fixed payment made each period.
- \(r\) is the interest rate per payment period.
- \(n\) is the total number of payments.

Perpetuities
A perpetuity is a sequence of equal payments made at regular intervals that continues indefinitely. Unlike an annuity, which has a fixed number of payments, a perpetuity has no final payment. Although a perpetuity generates an infinite number of payments, its present value can be finite. Payments received further into the future are discounted more heavily, meaning that their contribution to present value becomes increasingly small.

For a perpetuity paying an amount C annually, with the first payment received in one year: 

$$PV=\frac{C}{r}$$

There is an inverse relationship between interest rates and the present value of a perpetuity. When interest rates increase, less money needs to be invested today to generate the same annual income. When interest rates decrease, more money needs to be invested to generate the same income.

## My example

### Exercise 2.1

## Question ##

Calculate the internal rate of return of an investment that, for an initial £1,000, gives payments of £500 at the end of the second year and £750 at the end of the
fourth year.

## Answer ##

The internal rate of return (IRR) is the interest rate at which the present value of future payments equals the initial investment cost.

Using the IRR formula:

$$P=\sum_{i=1}^{n}\frac{a_i}{(1+r)^{t_i}}$$

Substituting the initial investment and future payments:

$$1000=\frac{500}{(1+r)^2}+\frac{750}{(1+r)^4}$$

Since the denominators contain powers of 2 and 4, we can simplify the equation using substitution.

Let:

$$x=(1+r)^2$$

Therefore:

$$x^2=(1+r)^4$$

Substituting into the original equation:

$$1000=\frac{500}{x}+\frac{750}{x^2}$$

Simplifying: 

$$1000x^2=500x+750$$

Rearranging to form a quadratic equation:

$$1000x^2-500x-750=0$$

Dividing throughout by 250:

$$4x^2-2x-3=0$$

Using the quadratic formula:

$$x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}$$

Substituting $a=4$, $b=-2$ and $c=-3$:

$$x=\frac{2\pm\sqrt{(-2)^2-4(4)(-3)}}{8}$$

$$x=\frac{2\pm\sqrt{52}}{8}$$

$$x=\frac{1\pm\sqrt{13}}{4}$$

Since $x=(1+r)^2$, we reject the negative solution because a squared value cannot be negative.

$$x=\frac{1+\sqrt{13}}{4}$$

Substituting back into the original expression:

$$(1+r)^2=\frac{1+\sqrt{13}}{4}$$

Taking the positive square root:

$$1+r=\sqrt{\frac{1+\sqrt{13}}{4}}$$

$$r=\sqrt{\frac{1+\sqrt{13}}{4}}-1$$

$$r\approx0.0730274$$

$$IRR\approx7.30\%$$

### Exercise 2.4

## Question ##

A perpetuity pays £2,500 every year. The effective annual interest rate is 4%. Calculate its present value if:

(a) The first payment is in one year's time.

(b) The first payment is today.

(c) The first payment is in 10 years' time.

## Answer ##

(a) Since the first payment occurs in one year's time, we can use the standard perpetuity formula:

$$PV(a)=\frac{a}{r}$$

Using $a=2500$ and $r=0.04$:

$$PV(a)=\frac{2500}{0.04}$$

$$PV(a)=62500$$

Therefore, the present value of the perpetuity is £62,500.

This means that investing £62,500 today at an annual interest rate of 4% would generate £2,500 in interest every year indefinitely.

(b) The standard perpetuity formula assumes that the first payment occurs in one year's time. Since the first payment occurs today, we must add the immediate payment of £2,500 to the present value of all subsequent payments. This payment doesn't need to be discounted as it's received at time 0.

$$PV(a)=a+\frac{a}{r}$$

$$PV(a)=2500+\frac{2500}{0.04}$$

$$PV(a)=2500+62500$$

$$PV(a)=65000$$

Therefore, the present value of the perpetuity is £65,000.

(c) Since the first payment occurs in 10 years' time, this is known as a deferred perpetuity. The standard perpetuity formula gives the value of a perpetuity one year before its first payment. Therefore, if the first payment occurs in year 10, the formula gives its value at the end of year 9.

Calculating the value at the end of year 9:

$$V(9)=\frac{2500}{0.04}$$

$$V(9)=62500$$

Discount this amount back nine years to calculate its present value today using the present value formula:

$$PV(V)=(1+r)^{-i}V$$

Substituting the values:

$$PV(a)=(1.04)^{-9}(62500)$$

$$PV(a)=\frac{62500}{(1.04)^9}$$

$$PV(a)\approx43911.67$$

Therefore, the present value of the perpetuity is approximately £43,911.67.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
