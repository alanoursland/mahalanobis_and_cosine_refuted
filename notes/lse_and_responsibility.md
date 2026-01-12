# LogSumExp and Responsibility

This note explains how LogSumExp (LSE) induces a notion of **responsibility allocation** during learning, and how this mechanism cleanly separates activation-maximizing and activation-minimizing regimes in neural networks.

---

## LogSumExp as a Soft Extremum

LogSumExp is defined as
[
\mathrm{LSE}(a_1, \dots, a_n) = \log \sum_i e^{a_i}.
]

It is commonly described as a smooth approximation to the max function. More precisely:

* Large values dominate the sum.
* Small values contribute exponentially less.

As a result, LSE implicitly selects a small subset of inputs to “matter” at each step of learning.

---

## The Gradient of LogSumExp Is Softmax

The gradient of LSE with respect to its inputs is
[
\frac{\partial \mathrm{LSE}}{\partial a_i} = \mathrm{softmax}(a)_i.
]

This means:

* Each input ( a_i ) receives a fractional responsibility.
* Responsibilities sum to one.
* Larger values receive more responsibility.

Thus, LSE does not merely aggregate values; it **assigns credit** for error reduction.

---

## Softmax as Responsibility Allocation

Softmax can be interpreted as a responsibility distribution in the sense of soft EM:

* Each unit contributes to the objective.
* Gradient descent updates are weighted by responsibility.
* Units with higher responsibility learn faster.

This interpretation is especially natural when LSE appears near the loss.

---

## Linear → LSE Encourages Activation Maximization

Consider a linear layer followed by LSE:
[
a_i = w_i^\top x + b_i, \quad y = \mathrm{LSE}(a).
]

In this setup:

* Units with larger activations receive more responsibility.
* Gradient descent reinforces whatever produces large responses.
* Norm growth and bias shifts are rewarded.

This creates a scale-seeking regime in which “winning” means being large.

Cosine-like interpretations emerge here because alignment helps produce large activations that generalize.

---

## ReLU Sharpens Competition

Inserting ReLU before LSE:
[
a_i = \mathrm{ReLU}(w_i^\top x + b_i),
]
removes negative values from competition.

This:

* Forces units to compete only on positive responses.
* Creates a soft winner-take-all over half-spaces.
* Reinforces activation maximization even more strongly.

---

## Negating Activations Flips the Geometry

Now consider negating before LSE:
[
a_i = -,\mathrm{ReLU}(w_i^\top x + b_i), \quad y = \mathrm{LSE}(a).
]

LSE is still a soft max, but it is now a soft **min** over the original activations.

As a result:

* Smaller values receive more responsibility.
* Units are rewarded for being close to zero.
* Large activations are penalized.

This flips the learning signal from “be loud” to “be precise.”

---

## Responsibility Under Activation Minimization

In the negated regime:

* Responsibility concentrates on neurons whose activations are smallest.
* Gradient descent pushes zero crossings toward informative regions.
* Norm growth becomes counterproductive.

This induces a scale-averse regime where the only way to reduce loss is to place boundaries carefully.

---

## Connection to Distance Learning

Activation minimization naturally leads to distance-based interpretations:

* Zero becomes the reference point.
* Meaning is assigned to deviation from zero.
* Confidence is distance from a boundary, not magnitude of firing.

Variance normalization becomes essential, since raw scale is penalized.

This aligns with a Mahalanobis-like geometry at the neuron level.

---

## LSE as the Switch Between Geometries

The key insight is that LSE itself is neutral; the geometry emerges from:

* The sign of the activations
* Whether large or small values receive responsibility

A simple sign flip determines whether learning:

* Amplifies responses (cosine-like regime)
* Suppresses responses and rewards precision (distance-like regime)

This makes the distinction explicit rather than implicit.

---

## Why This Matters

Most discussions of interpretability focus on what neurons represent, not on how learning assigns responsibility.

LSE shows that:

* Representation geometry is shaped by loss structure.
* “Feature presence” is downstream of responsibility allocation.
* Different losses induce fundamentally different neuron semantics.

Ignoring this leads to overgeneralized cosine interpretations.

---

## Summary

LogSumExp is not just a smooth max; it is a responsibility allocator.

Depending on whether large or small activations are rewarded, gradient descent induces:

* A scale-seeking, activation-maximizing regime
* Or a scale-averse, activation-minimizing regime

These regimes correspond to cosine-like similarity and Mahalanobis-like distance interpretations, respectively.

