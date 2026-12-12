# How Much to Bet?

By Sundarram Datla

[Open the simulator](https://kelly-growth-lab.successfulhost2.chatgpt.site) (requires access to the hosted site).

## The question

Suppose a game pays 8 to 1 if you roll a six. How much of your bankroll would you bet on each roll? A large bet could grow your bankroll quickly if you win early, while a small bet limits losses but gives up some potential growth. For repeated bets with known odds and payouts, there’s an amount that maximizes long-run compound growth. Enter the Kelly Criterion.

## The Kelly Criterion

The Kelly Criterion finds the fraction of your bankroll at the peak of the expected log-growth curve. In this dice game example, that peak occurs when you bet 6.25% of your current bankroll per roll.

## How I built it

I built a browser-based Monte Carlo simulator in JavaScript that compares full Kelly, one-fifth Kelly, and an oversized bet of up to twice Kelly. All three strategies face the same simulated outcomes in each trial, so the comparison isolates the effect of bet size.

## What I learned

Individual wealth paths show how much outcomes can vary in the short run, while average log growth measures how each strategy compounds across trials. I used paired Wilcoxon signed-rank tests, rank-biserial effect sizes, and median growth differences to compare the strategies. My takeaway was that even with favorable odds, betting too much can erode long-run growth because losses compound too.
