---

title: "Start from risk"
date: 2026-12-01
draft: false
---

The idea for this article comes from [**this episode**](https://www.flirtingwithmodels.com/episodes/fy79708EesR) of Corey Hoffstein's podcast.


Most conversations about portfolios start with the same question: what return can I expect? The guests on the espisode suggest starting from the other end and the reasons they bring to the table are exactly what I've had in my mind for a long time but couldn't express clearly.

### What risk actually means

The definition of risk is a really complicated thing to state, from the possibility of loss, to the source of danger, but here we work on a specific and clear definition:

> In portfolio management, when we talk about risk, we talk about the probability of **falling short of the investor's objectives**.
Two investors holding the same portfolio can face very different risks, because they need different things from it.

### Risk is easier to measure

During my first steps in personal finance, one of the quotes I've come across more often was Bogle's:

> *"Expected returns are uncertain. Costs are much more certain. Every unnecessary dollar paid is a dollar that can no longer compound for the investor"*

This is a stoic statement which I like to translate in "**focus on what you can control**" (which is a good life advice too).

Going back to risk, if we look at it as one of the two dimensions of any investment (together with return), I strongly agree with the philisophy of the guests of the podcast, who state:

> *"So alpha is fixed, well, it's hard to measure, fine, but risk, risk (…) **the finer you cut the returns the better your measurement of risk**. It's a stronger, more secure (measure e.d.). You don't have to go further back in time, you just cut it from monthly to Weekly to daily to hourly and have better and better estimates of risk.*

The speaker refers to a famous [Merton's paper](https://www.nber.org/papers/w0444) which basically explains how, in an idealised setting, you can estimate variance more precisely by slicing the same period more finely. This can't be done with returns which necessarily need a longer history.

> *"Suddenly you wake up one day and what you thought was your source of alpha is gone. The world has changed, it's moved on. Your contacts are gone. The sort of information knowledge you thought you were extracting just suddenly gone. That's not the case for risk management. If you're managing risk, **you're expecting things to change** and you can build not a fickle source of"*

### Drawdowns and tails are what actually matter
Losses and gains are not symmetric, we all know that. A common approximation would be:

$$
\text{compound return} \sim \text{average return} - \frac 12 \times \text{variance}
$$

This leads to the idea of a **drawdown budget**: decide how much you can afford to lose from a peak, then manage the portfolio's total risk around that limit.
Philip Maymin explains a simple but fundamental thing regarding risk management: you can throw in the trash the central 80% of any distribution, because the **tails** are where the risk is hidden, hence considering the middle cases is totally wrong for managing risk and you have to concentrate on the tails.

The central 80% of a probability distribution is where frequency lives, but the tails are where **consequence lives**. In distributions with heavy or fat tails (common in markets) a tiny fraction of extreme events accounts for most of the variance, cumulative impact, and survival risk. In simple terms, **risk management is skewness management**.
![Fat tails](/fat-tails.png)

The guests describe this as the skewness, or convexity, you want the portfolio to have: **more room on the upside for each unit of "pain" on the downside**. (It is not the same as the textbook skewness statistic).

Another important thing happens in the tails, follow the reasoning:
1. When building a portfolio you want to look at correlation (\(\rho\)) between the assets you're putting in the pot.
2. Problem is, \(\rho\) changes over time (extremely illustrative is how bonds and stocks behaved in 2022, subverting the religious belief of them being perfectly uncorrelated).
3. Solution = **observe \(\rho\) in the tails, i.e. when extreme events are happening** (we could say that in the tails all the correlations are 1 or -1) because by observing those we can start building our portfolio and to manage risk.

### Practical application
The reason I find all of this really interesting is because it overcomes the classical paradigm of building a portfolio just by mixing stocks and bonds in some percentage. What you have to ask yourself is: how does my building block act during a crisis? And then mix them in order to reduce max DD, underwater time etc.

I feel it is pretty safe to say that, to obtain the best allocation with these features, you can't limit yourself at stocks and bonds but you need to take into account **different risk sources** to diversify your exposure, but I will have the opportunity to talk about this a lot in the blog.

### Currently reading:
[![Book](\extinction.webp)](https://www.amazon.it/Extinction-Thomas-Bernhard/dp/1400077613)

