# Efficient Optimal Regret with Few Expert Subscriptions

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/efficient-optimal-regret-with-few-expert-subscriptions.html) | [DOI](https://doi.org/10.5281/zenodo.25674693)

How many distinct experts must a learner use to attain optimal regret in full-information online prediction?

Against oblivious losses, an efficient strategy uses O(log N log(2T)) subscriptions for N experts over T rounds while attaining expected regret of order at most √(L* log N) + log N, where L* is the best expert’s total loss. A second strategy gives a high-probability guarantee with a hard subscription budget that adapts to the best loss. Reducing the failure probability to δ adds only O(log(1/δ)) to that budget. A reserve pays for unsuccessful sparse sampling phases.

Keywords: online learning, prediction with expert advice, subscription budget, first-order regret, high probability bounds

[First release](main_old_20261225.pdf)
