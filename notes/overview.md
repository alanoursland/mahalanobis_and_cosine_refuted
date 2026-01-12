# Overview

This paper argues that many confusions in neural network interpretability arise from conflating **activation magnitude** with **feature confidence**, and from implicitly assuming a cosine-similarity geometry that the network does not, in general, compute.

We show that linear neurons admit *two distinct interpretive regimes*, induced not by different architectures but by different **optimization pressures**. These regimes correspond to two fundamentally different geometries: an **activation-maximizing (scale-seeking)** regime that yields cosine-like confidence signals, and an **activation-minimizing (scale-averse)** regime that yields Mahalanobis-like distance-to-boundary signals.

The core claim is that neurons do not have a single, canonical notion of “feature presence.” Instead, the geometry of feature learning is shaped by how gradient descent allocates responsibility for error reduction.

---

## The Dominant Cosine Narrative

A common interpretability story treats a neuron’s activation as measuring cosine similarity between an input vector and a learned feature direction. Larger activations are interpreted as stronger feature presence or higher confidence.

This narrative is appealing but flawed. True cosine similarity requires explicit normalization of both weights and inputs and assumes an origin-centered geometry. In practice, neural networks compute unnormalized affine responses, include bias terms, and operate under scale-sensitive losses. As a result, cosine similarity is at best a metaphor and at worst misleading.

Nevertheless, cosine-like interpretations persist because, under certain optimization conditions, alignment does emerge as a useful heuristic.

---

## Three Degrees of Freedom in a Linear Neuron

For a linear neuron with response
[
s(x) = w^\top x + b,
]
gradient descent can reduce loss by adjusting three independent factors:

1. Increasing the weight norm
2. Shifting the bias
3. Aligning the weight vector with task-relevant inputs

In unconstrained settings, all three are exploited. Alignment occurs even without normalization, which explains why cosine intuitions partially survive. However, nothing in the computation enforces a cosine geometry, and bias fundamentally breaks angular interpretations.

---

## Two Optimization Regimes, Two Geometries

The paper’s central insight is that **how costly activation magnitude is** determines the geometry a neuron learns.

### Activation-Maximizing (Scale-Seeking) Regime

When large activations are cheap or beneficial (e.g., weak regularization, max-style losses), gradient descent favors neurons that fire strongly. Responsibility concentrates on large values.

This regime produces:

* Norm growth and bias exploitation
* Soft winner-take-all behavior over large activations
* Cosine-like confidence heuristics (alignment ≈ feature presence)

Cosine similarity is not computed, but alignment dominates enough to support the intuition.

### Activation-Minimizing (Scale-Averse) Regime

When large activations are expensive (e.g., strong regularization, noise, normalization, or losses that reward small values), gradient descent is forced to be precise rather than loud.

This regime produces:

* Carefully placed zero crossings
* Sensitivity to statistically reliable deviations
* Variance-normalized responses

Here, a linear neuron no longer represents a prototype but a **decision surface**, and its meaningful output is signed distance from that surface measured in units of its own induced variance.

---

## The Mahalanobis-like Interpretation (Clarified)

A single linear neuron cannot compute Mahalanobis distance in the classical quadratic sense. Instead, it computes a **1-D variance-normalized projection**:
[
\frac{w^\top x + b}{\sqrt{w^\top \Sigma w}}
]
This quantity is best understood as a **z-scored signed distance** along the neuron’s learned direction.

Under this interpretation:

* The feature is the zero set ( w^\top x + b = 0 )
* The bias determines feature location
* Confidence is distance from the boundary, not similarity to a template

This geometry is affine, distribution-aware, and boundary-centric.

---

## LogSumExp as the Unifying Mechanism

The distinction between regimes can be made explicit using a linear → LogSumExp pipeline.

LogSumExp is a smooth max, and its gradient is softmax. The softmax assigns **responsibility** for learning.

* Maximizing activations → larger values receive more responsibility
* Minimizing activations (via negation) → smaller values receive more responsibility

Thus:

* linear → ReLU → LSE induces activation maximization
* linear → −ReLU → LSE induces activation minimization

A simple sign flip changes the geometry of learning.

---

## Main Thesis

Neural networks do not learn features in a single geometric sense.

Instead, **gradient descent induces different neuron-level geometries depending on whether activation magnitude is rewarded or penalized**. These geometries correspond to cosine-like alignment confidence and Mahalanobis-like distance confidence, respectively.

Much of the confusion in interpretability arises from applying the cosine story universally, even in regimes where the network is clearly learning boundaries rather than templates.

This paper formalizes that distinction and provides a unifying framework for understanding when and why each interpretation applies.

