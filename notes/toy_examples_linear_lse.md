# Toy Examples: Linear + LogSumExp

This note presents minimal toy models showing how LogSumExp (LSE) combined with linear units induces either activation-maximizing or activation-minimizing behavior, and how this leads to cosine-like or distance-like interpretations even in the simplest settings.

---

## Setup: Linear Responses Aggregated by LSE

Consider a set of linear neurons:
[
a_i(x) = w_i^\top x + b_i
]
aggregated by
[
y(x) = \mathrm{LSE}(a_1(x), \dots, a_k(x)).
]

The learning signal is determined by the gradient:
[
\frac{\partial y}{\partial a_i} = \mathrm{softmax}(a)_i.
]

This softmax defines responsibility.

---

## Example 1: One Neuron, Identity LSE

Let ( k = 1 ). Then
[
y = a_1,
]
and LSE is trivial.

This example shows that **geometry does not come from LSE alone**, but from competition. Without competition or aggregation, neither cosine nor distance semantics are enforced.

---

## Example 2: Two Neurons, Activation Maximization

Let ( k = 2 ), no ReLU:
[
a_1 = w_1^\top x,\quad a_2 = w_2^\top x.
]

Assume the loss encourages increasing ( y ).

Then:

* The neuron with larger ( a_i ) gets more responsibility.
* Gradient descent increases whichever response is already larger.
* Norm growth and alignment are both rewarded.

Over time:

* One neuron dominates for most inputs.
* The other becomes irrelevant.

Interpretation:

* Features become coarse prototypes.
* Geometry is similarity-based.
* Cosine-like intuitions apply weakly.

---

## Example 3: ReLU + LSE (Winner-Take-All)

Add ReLU:
[
a_i = \mathrm{ReLU}(w_i^\top x + b_i).
]

Now:

* Negative responses drop out.
* Competition happens only among positive half-spaces.
* Responsibility concentrates sharply.

This exaggerates activation maximization and further rewards scale.

---

## Example 4: Negated ReLU + LSE (Soft Minimum)

Now negate:
[
a_i = -\mathrm{ReLU}(w_i^\top x + b_i).
]

LSE now acts as a soft minimum over the original activations.

Observed behavior:

* Neurons with smallest activations get responsibility.
* Large activations are penalized.
* Learning concentrates near zero crossings.

Interpretation:

* Features are boundaries.
* Geometry is distance-to-boundary.
* Scale is discouraged.

---

## Example 5: One-Dimensional Input

Let ( x \in \mathbb{R} ), two neurons:
[
a_i(x) = w_i x + b_i.
]

### Maximizing Regime

* One neuron shifts bias to dominate.
* Large positive regions expand.
* Feature becomes “large x”.

### Minimizing Regime

* Neurons place zero crossings at different locations.
* Responsibility focuses near crossings.
* Space is partitioned.

This shows that **even in 1D**, the two regimes yield opposite semantics.

---

## Example 6: Effect of Weight Decay

Add strong weight decay.

In maximizing regimes:

* Norm growth slows but bias still shifts.
* Cosine-like behavior weakens but persists.

In minimizing regimes:

* Variance-normalized behavior strengthens.
* Boundaries become sharper.
* Interpretability improves.

Regularization amplifies distance geometry.

---

## Example 7: Degenerate Cosine Case

Force:

* ( |w_i| = 1 )
* ( b_i = 0 )
* ( |x| = 1 )

Then:
[
a_i = \cos(\theta_i).
]

Only in this highly constrained case does LSE operate over true cosine similarities.

This example clarifies how special the cosine case is.

---

## Example 8: Learned Variance Sensitivity

Let data have covariance ( \Sigma ).

In minimizing regimes:

* Weights align with low-variance directions.
* Activations normalize implicitly.
* Responses reflect signal-to-noise, not magnitude.

This recovers the variance-normalized single-neuron interpretation.

---

## What These Toys Show

Across all examples:

* LSE defines responsibility.
* Sign determines whether responsibility flows to maxima or minima.
* Responsibility determines geometry.

Cosine similarity is a special case, not a default.

---

## Summary

Linear + LSE systems already contain the full geometry story.

Without invoking deep networks, nonlinearities, or probabilistic models, these toy examples show that:

* Activation maximization yields similarity semantics.
* Activation minimization yields distance semantics.
* The difference is explicit, controllable, and architectural.

This makes LSE an ideal lens for understanding when and why different interpretability stories apply.

