---
title: "Classic risk parity vs tail risk parity"
date: 2026-12-02T11:14:00+01:00
draft: true
---

Risk Parity has a clean idea: instead of giving each asset the same amount of money, give each asset the same amount of **risk**. In practice, "risk" almost always means volatility.

But volatility is a blunt measure of what hurts investors in a crisis. A portfolio can be perfectly balanced on volatility and still be exposed to the same bad event through all of its holdings.

This post looks at what changes when you size positions by **Expected Tail Loss (ETL)** instead, what the research says, and what happened when I tested the idea on a small simulation of my own. The short version: the logic is convincing, the evidence is more modest than the headline, and the tail is harder to measure than it looks.

## 1. The standard recipe

Take a portfolio with weights \(w_i\), and let \(\sigma_P\) be its volatility. The risk contribution of asset \(i\) is

$$
RC_i = w_i \, \frac{\partial \sigma_P}{\partial w_i}
$$

The contributions add up to the total volatility. Classic Risk Parity, also called equal risk contribution (ERC), chooses the weights so that every \(RC_i\) is the same.

The effect is intuitive. Bonds are less volatile than stocks, so they get a bigger weight. A common critique is that this often leads to a lot of bonds and, in some versions, leverage. The framework goes back to work like Maillard, Roncalli and Teïletche (2010), as cited on [Wikipedia's page on tail risk parity](https://en.wikipedia.org/wiki/Tail_risk_parity).

## 2. Two ways it can fail

### Low volatility is not low risk

Some assets look calm for years and then lose a lot at once. Typical examples are carry strategies and short-volatility positions: they collect small, regular gains and occasionally give a large part back.

A volatility-based rule sees the calm, calls the asset "low risk" and gives it a big weight.

Bruder, Kostyuchyk and Roncalli, in [Risk Parity Portfolios with Skewness Risk](https://arxiv.org/pdf/2202.10721), model this with two regimes: a normal one and a jump one. Their finding is that skewness matters most precisely when normal volatility is low, because the jump then dominates the shape of the distribution. In their three-asset example, adding jump risk moves the weight of the jump-prone asset from 60.94% under volatility-based ERC to 44.70%. The parameters in that example are hypothetical.

They also state a point I find important: skewness cannot be diversified the way volatility can. Citing Hamdan et al. (2016), they call "skewness diversification" an illusion.

### Correlations are not stable

Risk Parity depends on correlations to decide how risks combine. In a crisis, assets that normally offset each other can fall together, and correlations move towards 1. Estimating them on calm periods can make a portfolio look better diversified than it is.

## 3. The tail version

Expected Tail Loss, also called Expected Shortfall or CVaR, answers a different question: **if we are in the worst \(\alpha\)% of outcomes, how much do we lose on average?**

$$
\mathrm{ETL}_\alpha = -\,\mathbb{E}\left[\, R_P \mid R_P \le -\mathrm{VaR}_\alpha \,\right]
$$

The contribution of each asset has a simple form. It is the weight times that asset's average return *on the days when the portfolio is in its tail*:

$$
RC_i^{\mathrm{ETL}} = - w_i \, \mathbb{E}\left[\, R_i \mid R_P \le -\mathrm{VaR}_\alpha \,\right]
$$

These add up to the total ETL. Tail Risk Parity picks weights so that every \(RC_i^{\mathrm{ETL}}\) is equal.

Notice what this does. An asset is penalised if it tends to lose on the bad days of the portfolio, even when it is quiet on all the other days. And because the contribution is measured on the tail days only, it already includes how the assets move together in a crisis, so the correlation spike enters automatically.

Some versions go further and group assets into buckets that behave alike under stress. Diversifying inside a bucket doesn't help much, because the losses overlap. Diversifying across buckets does. See the [overview on Wikipedia](https://en.wikipedia.org/wiki/Tail_risk_parity), which also mentions the link with drawdown-based approaches.

## 4. What the published evidence shows

The idea is sound. The strength of the evidence is more modest than the headline suggests.

- **The allocations change, as expected.** In Bruder et al., the tail-aware version keeps less weight in jump-prone assets and trades less: annual turnover is 31.45% against 53.19% for volatility-based ERC, in a US short-volatility application from 2000 to 2015.
- **Performance depends on the period.** In the same study, volatility-based ERC did better before 2008, by 28 basis points of Sharpe ratio, and the tail-aware version did better afterwards.
- **CVaR budgets are a reasonable compromise.** Boudt, Carl and Peterson, in [Asset Allocation with Conditional Value-at-Risk Budgets](https://ideas.repec.org/a/rsk/journ4/2253117.html), build a minimum CVaR concentration portfolio. They test it on bonds, commodities, equities and real estate from 1984 to 2010 and conclude that it offers good risk-adjusted returns, positive return potential and low turnover.
- **A related result, but with a different method.** Roncalli and Weisang, in [Risk Parity Portfolios with Risk Factors](https://mpra.ub.uni-muenchen.de/44017/1/MPRA_paper_44017.pdf), diversify across statistical risk factors, not ETL. On hedge fund indices from September 2009 to August 2012, ERC had a maximum drawdown of −18.22%, against −15.30% for the factor-weighted portfolio. That is one three-year window without significance tests, and the authors warn that the results are sensitive to the factors chosen.

I did not find a study that supports "tail risk parity substantially reduces crisis drawdowns" with one clear number, across assets and periods. The claim is plausible and consistent with these papers, but I would call it **a hypothesis supported by several studies, not a proven result**. Several of the authors work for asset managers that sell risk-based strategies, so it is worth reading the originals critically.

## 5. My own small experiment

To see how big the effect could be, I built a toy simulation. It is not a backtest, and it only shows what happens under the assumptions I chose.

**The setup.** Three assets, monthly returns, 120,000 simulated months.

| Asset | Calm regime | Notes |
|---|---|---|
| Equities | 6% expected return, 15% volatility | |
| Bonds | 3%, 6% volatility | |
| Carry strategy | 5%, 3% volatility | looks very safe |

Correlations in calm months are low: 0.1 between equities and bonds, 0.2 between equities and carry, 0 between bonds and carry. In about 0.8% of months, roughly one crisis every ten years, all of this changes: equities fall about 12%, the carry strategy about 15%, and bonds fall slightly (about 1%), so the diversification disappears.

**Results over the full sample.**

| Portfolio | Weights (equities / bonds / carry) | Volatility | ETL (worst 5%) | Average crisis month |
|---|---|---|---|---|
| Equal weight | 33 / 33 / 33 | 6.5% | 4.14% | −9.2% |
| Volatility parity | 15 / 43 / 42 | 4.8% | 3.06% | −8.4% |
| ETL parity | 15 / 46 / 39 | 4.8% | 3.05% | −8.0% |

Both risk-based portfolios are a clear improvement on equal weights. But between the two, the difference is small. ETL parity moves weight from the carry asset to bonds, and the average crisis month improves by 0.4 percentage points. Maximum drawdowns over 20-year paths were almost identical: a median of about −11.4% for volatility parity and −11.3% for ETL parity.

**Why so small?** Because in this sample the crises *are* present. Volatility measured over the whole history already includes the crash months, so it sees part of the carry asset's danger. The case where volatility parity should fail most is when the history is calm.

**The calm-history test.** I fitted both methods on 20 years of simulated data and tested them on the following 10 years, repeating this 300 times. In 58 of the 300 cases the training window contained no crisis at all.

| Training window | Volatility parity, median max drawdown | ETL parity, median max drawdown |
|---|---|---|
| No crisis in the data (58 cases) | −10.1% | −11.6% |
| At least one crisis (242 cases) | −9.6% | −9.2% |
| All cases | −9.6% | −9.7% |

ETL parity did hold less of the carry asset in the calm-history case (about 49% against 58%), but it did not protect better in the test period. This makes sense: **if the tail has never been observed, a tail measure has nothing to measure.** ETL only helps when the data, or a model, contain the tail.

What I take from this is not that tail risk parity is useless. In my simple setting it is slightly better when the crisis is in the data and no better when it is not. The published claim of a *substantial* reduction probably needs conditions like a richer set of assets, stronger tail dependence, or a better estimation method than mine.

## 6. The catch: the tail has few observations

ETL is estimated from the worst few outcomes, which is where data are scarcest. Take 20 years of monthly returns, which is 240 observations. The worst 5% is just **12 months**, and ETL is the average of those 12. A single extra bad month can change it a lot.

My simulation shows the consequence. When I estimated ETL parity on 20-year samples, the weight of bonds varied between about 27% (5th percentile) and 61% (95th percentile) across samples, and the weight of the carry asset between about 23% and 63%. The same true world produced very different "optimal" portfolios depending on which 20 years you happen to see.

Ways to handle this:

- use longer histories or higher-frequency data;
- use models that describe the tail (for example, the two-regime model of Bruder et al.) instead of only the raw worst days;
- limit how much the weights can change from one rebalancing to the next;
- do not read small differences in ETL as meaningful.

## 7. What it means in practice

For most investors, the formulas matter less than three questions:

1. **What can each holding lose in a bad year?** Not how much it moves on an ordinary day.
2. **What happens to the diversifiers in a crisis?** Check the stress periods, not only the long-run correlation.
3. **Is my information about the tail reliable?** If an asset has only a few calm years of history, the number you see is not its real risk.

A simple, robust response is often to hold less of what looks suspiciously safe, to keep a buffer, and to avoid relying on a single estimate.

## Takeaways

- Equal volatility is not equal danger.
- Tail measures describe crises better than volatility, because they include the way assets fall together.
- They are also noisier, and they can't see a tail that the data never contained.
- The evidence supports the idea, but it does not prove a large, reliable drawdown reduction. My own toy experiment found only a small one.

*This is not financial advice. The simulation is a simplified illustration with assumptions I chose, not a backtest; the figures from the papers are taken from the sources linked above.*