# 2. Present Value 

[Back to contents](../README.md)

## Summary

Present value allows cash flows occurring at different points in time to be compared by expressing them in today's monetary terms. This lesson introduces discount factors, the valuation of cash-flow streams and balancing present values. These principles are applied to investment appraisal through net present value and internal rate of return, as well as the valuation of regular payments such as annuities, perpetuities and loan repayments.

### 2.1 Present value and cash-flow streams

#### Time value of money 

The time value of money is the idea that, assuming positive interest rates, money received today is worth more than the same amount received in the future because it can be invested to earn interest. For example, £100 received today and invested at an annual interest rate of 10% would accumulate to £110 after one year. Therefore, receiving £100 today is preferable to receiving £100 in one year's time.

#### Present Value

The present value (PV) represents the amount of money that would need to be invested today to obtain a specified future payment. It answers the question, how much is a future payment worth in today's money?

From the compound interest formula introduced in Lesson 1:

$$FV=PV(1+r)^t$$

Rearranging to make PV the subject:

$$PV=\frac{FV}{(1+r)^t}$$

Where:
- \(PV\) is the present value of the payment.
- \(FV\) is the future value of the payment.
- \(r\) is the effective annual interest rate.
- \(t\) is the number of years until the payment is received.

#### Discounting

Discounting is the reverse of compounding. It converts a future payment into its present value using an appropriate interest rate, known as the discount rate.

The discount factor, denoted by $D(t)$, represents the present value of £1 received at time $t$.

$$D(t)=(1+r)^{-t}$$

The present value of a future payment can be expressed as:

$$PV=FV D(t)$$

Discount factor at time zero is equal to one because an immediate payment does not need to be discounted.

#### The relationship between present value, interest rates and time

For a positive future payment, a higher discount rate reduces its present value because a smaller amount needs to be invested today to generate that payment. Similarly, when interest rates are positive, payments received further into the future have lower present values.

#### Present value with different compounding 
The present value formula must account for how frequently interest is compounded.

| Compounding method | Discount factor $D(t)$ | Present value $PV$ |
| :--- | :---: | :---: |
| Annual compounding | $$(1+r)^{-t}$$ | $$FV(1+r)^{-t}$$ |
| Compounding $m$ times per year | $$(1+\frac{r}{m})^{-mt}$$ | $$FV(1+\frac{r}{m})^{-mt}$$ |
| Continuous compounding | $$e^{-rt}$$ | $$FV e^{-rt}$$ |
| Variable instantaneous interest rate | $$e^{-\int_0^t r(u)\,du}$$ | $$FV e^{-\int_0^t r(u)\,du}$$ |

Remark: For discrete compounding, $r$ represents the quoted nominal annual interest rate when interest is compounded $m$ times per year. For continuous compounding, $r$ represents the continuously compounded annual interest rate.

### 2.2 Present value of multiple cash flows

#### Cash-flow streams 

A cash-flow stream is a sequence of payments received or made at different points in time. Examples include salaries, pensions, rental income, mortgage repayments and investment returns.

For payments $a_1,a_2,\ldots,a_n$ occurring at times $t_1,t_2,\ldots,t_n$, the present value of the cash-flow stream is:

$$PV(a)=\sum_{i=1}^{n}a_iD(t_i)$$

The principle of replication explains why the present value of a cash-flow stream equals the sum of its individual present values. By investing the present value of each future payment today, these investments accumulate to reproduce the original cash-flow stream at its respective payment dates.

### 2.3 Balancing present values

Two cash-flow streams are equivalent at a given interest rate if they have the same present value, regardless of differences in the timing or amounts of their payments:

$$PV(a)=PV(b)$$

For two cash-flow streams consisting of different payments:

$$\sum_{i=1}^{n}a_iD(t_i)=\sum_{j=1}^{m}b_jD(s_j)$$

This is useful when calculating loan repayments, since the present value of all future repayments must equal the original amount borrowed.

### 2.4 Net present value and internal rate of return

#### Rates of return

The rate of return measures the gain or loss on an investment relative to its initial value. For an investment purchased for $P$ and sold for $A$ after $t$ years, assuming no intermediate cash flows, the total return is:

$$R=\frac{A-P}{P}$$

The simple annualised return expresses this return on a yearly basis without accounting for compounding: 

$$r_s=\frac{A-P}{Pt}$$

The effective annual rate accounts for compounding and represents the constant annual rate that produces the same final investment value. The effective annual return provides a consistent basis for comparing investments with different holding periods.

$$r=(\frac{A}{P})^{\frac{1}{t}}-1$$

#### Net present value

Net present value (NPV) measures the value created by an investment after accounting for its initial cost and the timing of future net cash flows. It is calculated by discounting future net cash flows at the required rate of return and subtracting the initial investment cost.

For an investment with multiple future cash flows:

$$NPV=\sum_{k=1}^{n}\frac{C_k}{(1+r)^{t_k}}-C_0$$

Where:
- $C_0$ is the initial investment cost, expressed as a positive amount.
- $C_k$ is the future net cash flow at time $t_k$.
- $r$ is the required effective annual rate of return.
- $n$ is the number of future cash flows.

If the initial investment is a negative cash flow at time zero, NPV can be expressed as:

$$NPV=\sum_{k=0}^{n}\frac{a_k}{(1+r)^{t_k}}$$

Here, $a_0$ is negative and $t_0=0$.

| NPV condition | Interpretation | Decision |
| :---: | :--- | :---: |
| $$NPV>0$$ | The present value of future net cash flows exceeds the initial investment cost. | Accept |
| $$NPV=0$$ | The present value of future net cash flows equals the initial investment cost. | Indifferent |
| $$NPV<0$$ | The present value of future net cash flows is below the initial investment cost. | Reject |

When comparing mutually exclusive investments, the project with the highest positive NPV is preferred at the specified discount rate.

#### Internal rate of return (IRR)

The internal rate of return (IRR) is the effective annual discount rate at which the net present value of an investment equals zero. At this rate, the present value of future cash flows equals the initial investment cost.

$$0=\sum_{k=1}^{n}\frac{C_k}{(1+IRR)^{t_k}}-C_0$$

For an investment with a positive initial cost and positive future cash flows, NPV is a decreasing function of the discount rate and a unique IRR exists. An investment is financially attractive if its IRR exceeds the required effective annual rate of return.

| IRR condition | Financial interpretation | Investment decision |
| :---: | :--- | :---: |
| $$IRR>r$$ | The internal rate of return exceeds the required rate of return. | Accept |
| $$IRR=r$$ | The internal rate of return equals the required rate of return. | Indifferent |
| $$IRR<r$$ | The internal rate of return is below the required rate of return. | Reject |

### 2.5 Annuities and perpetuities

#### Annuities
An annuity consists of equal payments made at regular intervals over a fixed period. Examples include regular pension payments over a specified period, fixed mortgage repayments and regular loan repayments. An ordinary annuity makes its first payment one period from today, with subsequent payments occurring at the end of each period.
For $n$ payments of amount $C$, the present value is:

$$PV=\sum_{k=1}^{n}\frac{C}{(1+r)^k}$$

$$PV=\frac{C}{1+r}+\frac{C}{(1+r)^2}+\cdots+\frac{C}{(1+r)^n}$$

Using the sum of a geometric series:

$$PV=C\frac{1-(1+r)^{-n}}{r}$$

Where \(r\) is the interest rate per payment period.

If the interest rate is zero, the present value is simply the sum of all payments.

#### Perpetuities
A perpetuity consists of equal payments made at regular intervals that continues indefinitely. Although the total number of payments is infinite, their present value is finite when the discount rate is positive.

Assuming the first payment occurs one period from today, the present value is:

$$PV=\sum_{k=1}^{\infty}\frac{C}{(1+r)^k}$$

Using the infinite geometric series 

$$PV=\frac{C}{r}$$

There is an inverse relationship between interest rates and the present value of a perpetuity. When interest rates increase, less money needs to be invested today to generate the same annual income. When interest rates decrease, more money needs to be invested to generate the same income. Also, higher discount rates reduce the present value of a perpetuity because its future payments are discounted more heavily.

## My example



### Exercise 2.1

**Question**

Calculate the internal rate of return of an investment that, for an initial £1,000, gives payments of £500 at the end of the second year and £750 at the end of the
fourth year.

**Solution**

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

**Question**

A perpetuity pays £2,500 every year. The effective annual interest rate is 4%. Calculate its present value if:

(a) The first payment is in one year's time.

(b) The first payment is today.

(c) The first payment is in 10 years' time.

**Solution**

(a) Since the first payment occurs in one year's time, we can use the standard perpetuity formula:

$$PV(a)=\frac{a}{r}$$

Using $a=2500$ and $r=0.04$:

$$PV(a)=\frac{2500}{0.04}$$

$$PV(a)=62500$$

Therefore, the present value of the perpetuity is £62,500.

This means that investing £62,500 today at an annual interest rate of 4% would generate £2,500 in interest every year indefinitely.

(b) The standard perpetuity formula assumes that the first payment occurs in one year's time. Since the first payment occurs today, we must add the immediate payment of £2,500 to the present value of all subsequent payments. This payment doesn't need to be discounted as it's received at time 0.

$$PV=C+\frac{C}{r}$$

$$PV=2500+\frac{2500}{0.04}$$

$$PV=2500+62500$$

$$PV=65000$$

Therefore, the present value of the perpetuity is £65,000.

(c) Since the first payment occurs in 10 years' time, this is known as a deferred perpetuity. The standard perpetuity formula gives the value of a perpetuity one year before its first payment. Therefore, if the first payment occurs in year 10, the formula gives its value at the end of year 9.

Calculating the value at the end of year 9:

$$V(9)=\frac{2500}{0.04}$$

$$V(9)=62500$$

Discount this amount back nine years to calculate its present value today using the present value formula:

$$PV=V(9)(1+r)^{-9}$$

Substituting the values:

$$PV=\frac{62500}{(1.04)^9}$$

$$PV(a)\approx43911.67$$

The perpetuity has a lower present value because the first payment is delayed by nine additional years compared with part (a). Its value at the end of year nine is £62,500, which must then be discounted back to today.

## Spreadsheet

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx) 
