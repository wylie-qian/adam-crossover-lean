# When does Adam's classifier change direction?

In a rank-one separable logistic regression model, changing the direction of the update is not the same as reaching a different classification margin. The question is how the time to reach a fixed margin threshold scales as the numerical stabilizer decreases.

[The recurrence and first-hit target](GOAL.md) specify a candidate exponent of 10/3 for this one model. No verified Lean proof is included here. This is an exploratory note, not a claim of a new general theorem about Adam. [Related analysis](https://arxiv.org/abs/2609.33904).
