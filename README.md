# Efficient Optimal Regret with Few Expert Subscriptions

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/efficient-optimal-regret-with-few-expert-subscriptions.html) | [DOI](https://doi.org/10.5281/zenodo.25627461)

Can an online learner achieve optimal regret using few distinct experts?

Against oblivious losses, an efficient algorithm achieves first-order expected regret with a hard budget of O(log N log(2T)) distinct experts over T rounds with N experts. The paper also gives a high-probability construction and lower bounds on distinct experts. The subscription budget counts each expert once even if the learner returns to that expert many times. In the full-information setting, expected regret adapts to the cumulative loss of the best fixed expert without knowing it or the horizon in advance. When the number of experts equals the horizon, the budget is optimal up to constants.

Keywords: prediction with expert advice, online learning, coupling, adaptive regret
