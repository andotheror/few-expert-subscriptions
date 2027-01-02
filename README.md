# Efficient Optimal Regret with Few Expert Subscriptions

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/efficient-optimal-regret-with-few-expert-subscriptions.html) | [DOI](https://doi.org/10.5281/zenodo.25674693) | [alphaXiv](https://www.alphaxiv.org/abs/2701.optimal-regret-expert-subscriptions)

How many different experts must a learner use to attain optimal regret? Against oblivious losses we give an efficient full-information algorithm with a hard budget of $O(\log N\log(2T))$ distinct experts and expected regret $O(\sqrt{L^{\ast}\log N}+\log N)$, where $L^{\ast}$ is the best expert's cumulative loss. With probability at least $1-\delta$ a second efficient algorithm achieves regret $O(\sqrt{hL^{\ast}}+h)$ with a hard budget of $O(k\log(2+L^{\ast}/k)+\log(1/\delta))$ subscriptions, where $k=\lceil\log N\rceil$ and $h=\lceil\log(N/\delta)\rceil$. A reserve pays for failed sampling phases and makes the confidence cost additive in the subscription budget. The first algorithm uses linear storage and can run without knowing the horizon or the best loss. For $N=T$ the subscription budget is optimal up to constants even for worst-case expected regret. No polynomial in $\log N$ alone suffices uniformly over horizons. The algorithm tracks a smooth minimum of the experts' regret slacks and penalizes deviations from the running extremes of their weights. Resetting the extremes releases potential, which bounds the number of epochs in which sampling must be restarted. A common exponential clock vector within each epoch then realizes the desired probabilities using few distinct experts.

Research question: In [online learning with limited subscriptions](https://arxiv.org/abs/2612.28113), how many distinct experts must a learner follow to achieve optimal regret? The learner observes every expert’s loss but pays a subscription cost only upon first using an expert. We establish optimal expected small-loss regret with a polylogarithmic subscription budget.

Keywords: online learning, prediction with expert advice, subscription budget, first-order regret, high probability bounds

[First release](main_old_20261225.pdf)
