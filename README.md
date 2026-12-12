# How Much to Bet?

By Sundarram Datla
[Open the simulator](https://sundarramdatla.github.io/how-much-to-bet/how-much-to-bet.html)

## The question

Suppose a game pays 8 to 1 if you roll a six. How much of your bankroll would you bet on each roll? A large bet could grow your bankroll quickly if you win early, while a small bet limits losses but gives up some potential growth. For repeated bets with known odds and payouts, there’s an amount that maximizes long-run compound growth. Enter the Kelly Criterion.

## What is the Kelly Criterion?

The Kelly Criterion finds the fraction of your bankroll that maximizes long-run compound growth. On a graph of expected log growth versus bet size, the Kelly fraction is the peak of the curve.

### Deriving the Kelly fraction

Let `f` be the fraction of your bankroll you bet, `p` the probability of winning, and `b` the net payout per dollar risked. A win multiplies your bankroll by `1 + bf`, and a loss multiplies it by `1 − f`. The expected log growth per bet is:

$$
g(f) = p\ln(1+bf) + (1-p)\ln(1-f)
$$

Differentiate with respect to `f` and set the slope to zero:

$$
g'(f) = \frac{pb}{1+bf} - \frac{1-p}{1-f} = 0
\quad\Longrightarrow\quad
f^* = \frac{bp-(1-p)}{b}
$$

The curve is concave, so this point is a maximum when the bet has a positive edge. If the formula gives zero or a negative fraction, the growth-maximizing choice when you can only bet on the stated outcome is to sit out. In the dice example, `p = 1/6` and `b = 8`, so the Kelly bet is **6.25% of your current bankroll**.

### Where it’s used and why it matters

Kelly sizing is used in sports betting and systematic trading to turn an estimated edge into a position size. A favorable bet can still hurt long-run growth if you stake too much, because a large loss leaves less capital to compound. When the edge is uncertain, practitioners may use fractional Kelly, such as half Kelly, to reduce exposure to estimation errors and large drawdowns.

## How I built it

I built a browser-based Monte Carlo simulator in JavaScript that compares full Kelly, one-fifth Kelly, and an oversized bet of up to twice Kelly. All three strategies face the same simulated outcomes in each trial, so the comparison isolates the effect of bet size.

## What I learned

Individual wealth paths show how much outcomes can vary in the short run, while average log growth measures how each strategy compounds across trials. I used paired Wilcoxon signed-rank tests, rank-biserial effect sizes, and median growth differences to compare the strategies. My takeaway was that even with favorable odds, betting too much can erode long-run growth because losses compound too.
