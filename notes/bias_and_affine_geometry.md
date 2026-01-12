# Bias and Affine Geometry

This note focuses on the role of the bias term in neural network neurons and argues that bias is not a minor technical detail but a **geometric operator** that fundamentally changes how features are represented and how activations should be interpreted.

---

## Bias Is Not an Add-On

A linear neuron computes
[
s(x) = w^\top x + b.
]

It is common in interpretability discussions to treat the bias as a nuisance term or to ignore it entirely. This is a mistake.

The bias is not a small correction to a directional computation; it converts a **linear function into an affine one**. This changes the geometry of the neuron’s response in a way that cannot be recovered by rescaling or reinterpreting weights alone.

Without bias, the neuron defines a direction through the origin. With bias, it defines a **translated hyperplane**.

---

## Linear vs Affine Features

Without bias:
[
w^\top x = 0
]
defines a hyperplane that must pass through the origin.

With bias:
[
w^\top x + b = 0
]
defines a hyperplane that can be placed anywhere in input space.

This distinction is crucial for feature learning. Most meaningful features in real data are not centered at the origin. Removing bias forces the network to represent offsets indirectly using additional neurons or upstream transformations.

Bias is therefore essential for expressive and efficient representations.

---

## Bias Breaks Angular Interpretations

Angular geometry assumes origin-centered comparisons. Angles between vectors are invariant under scaling but not under translation.

Once a bias is introduced:

* Activation no longer measures alignment with a direction.
* The notion of “angle to a feature” is ill-defined.
* Cosine similarity interpretations collapse.

Any story that interprets ( w^\top x + b ) as measuring cosine similarity is implicitly ignoring the bias or assuming it is negligible. In practice, bias is often large and actively optimized.

---

## Bias as Feature Placement

Under a boundary-based interpretation, the bias is the **primary feature parameter**.

* The weight vector ( w ) determines orientation.
* The bias ( b ) determines location.

From this perspective, feature learning is about placing decision surfaces, not matching prototypes. The feature itself is the **zero set** of the neuron.

This interpretation aligns naturally with ReLU networks, where the zero crossing defines where computation begins.

---

## Bias and ReLU Create Half-Spaces

The composition
[
\text{ReLU}(w^\top x + b)
]
creates a half-space detector.

* All inputs on one side of the hyperplane are suppressed.
* All inputs on the other side are passed through linearly.

This behavior is fundamentally incompatible with cosine similarity, which treats all directions symmetrically.

Bias is what allows the network to carve space into regions.

---

## Bias as a Cheap Optimization Lever

From the perspective of gradient descent, bias is an extremely efficient way to change behavior:

* It shifts activation without changing orientation.
* It can increase or suppress activation uniformly across inputs.
* It often has weaker regularization than weights.

As a result, gradient descent uses bias aggressively unless constrained. Any interpretability story that ignores bias is describing a different optimization problem than the one actually solved.

---

## Bias in the Small-Signal Regime

In regimes where activation magnitude is penalized, bias takes on a different role.

Instead of amplifying responses, bias:

* Precisely positions the zero crossing.
* Defines the reference point for distance measurement.
* Determines where the neuron is “neutral.”

In this regime, bias is not a shortcut; it is the core of feature learning.

---

## Affine Geometry and Distance-to-Boundary

With bias, the neuron naturally supports a **distance-to-boundary** interpretation.

The meaningful quantity becomes:
[
\text{signed distance to } {x : w^\top x + b = 0},
]
possibly normalized by variance or norm.

This geometry is affine, not angular. It is about position relative to a learned surface, not alignment with a direction.

---

## Why Bias Is Often Ignored

Bias is often ignored in interpretability because:

* It complicates geometric stories.
* It breaks cosine metaphors.
* It forces boundary-based reasoning.

Ignoring bias makes explanations simpler, but less correct.

---

## Summary

Bias fundamentally changes the geometry of neural computation:

* It converts directional features into spatial boundaries.
* It breaks cosine similarity interpretations.
* It enables expressive feature placement.
* It is actively exploited by gradient descent.

Any serious interpretation of neural features must treat bias as a first-class geometric object, not a nuisance term.

---
