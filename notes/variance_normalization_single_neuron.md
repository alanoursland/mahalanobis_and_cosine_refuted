# Variance Normalization in a Single Neuron

This note develops the idea that, under certain optimization pressures, the meaningful quantity computed by a single linear neuron is not raw activation, but **activation measured in units of its own induced variance**. This leads naturally to a distance-to-boundary interpretation rather than a cosine or template-matching interpretation.

---

## The Raw Linear Signal Is Not Scale-Invariant

A linear neuron computes
[
s(x) = w^\top x + b.
]

On its own, this quantity has no canonical scale. Multiplying ( w ) and ( b ) by a constant rescales the activation without changing the decision boundary. As a result, raw activation magnitude is not intrinsically meaningful.

Any interpretation that treats ( s(x) ) as a confidence measure must implicitly assume a scale — but the model itself does not provide one.

---

## Variance Induced by a Linear Neuron

Given an input distribution with covariance ( \Sigma ), the variance of the neuron’s linear response is
[
\mathrm{Var}(w^\top x) = w^\top \Sigma w.
]

This quantity captures how much the neuron’s activation typically fluctuates due to natural variation in the data.

Crucially:

* It depends on both the weight direction and the data distribution.
* It increases when ( w ) aligns with high-variance directions.
* It decreases when ( w ) targets stable, low-variance directions.

---

## Normalizing by Induced Variance

Dividing the activation by its standard deviation yields
[
z(x) = \frac{w^\top x + b}{\sqrt{w^\top \Sigma w}}.
]

This produces a dimensionless quantity with a natural interpretation:
“How many standard deviations away from the neuron’s reference point is this input?”

This normalization:

* Removes arbitrary scale from ( w )
* Penalizes sensitivity to noisy directions
* Rewards precision over amplitude

---

## Why This Emerges Under Small-Signal Pressure

When large activations are expensive — due to regularization, noise, normalization layers, or loss geometry — gradient descent cannot rely on scale.

In this regime:

* Increasing ( |w| ) is penalized.
* Shifting ( b ) indiscriminately is counterproductive.
* The neuron must be informative **per unit variance**.

Gradient descent is therefore implicitly encouraged to optimize signal-to-noise ratio rather than raw signal.

Variance normalization captures exactly this tradeoff.

---

## A 1-D Mahalanobis Geometry

The quantity
[
\frac{(w^\top x + b)^2}{w^\top \Sigma w}
]
is not the full Mahalanobis distance, but it is its **1-D restriction** along the direction defined by the neuron.

Geometrically:

* The neuron defines a direction and a reference surface.
* Distance is measured along that direction in whitened units.
* Level sets are parallel hyperplanes.

This is best described as a **variance-normalized signed distance**, not a similarity measure.

---

## Feature Learning as Zero Placement

Under this interpretation, the feature is not a vector or prototype.

The feature is the set
[
{x : w^\top x + b = 0}.
]

Learning consists of:

* Choosing an orientation ( w )
* Placing the zero crossing via ( b )
* Making distance from that surface meaningful relative to typical variation

Feature presence is proximity to the boundary, not alignment with a direction.

---

## Relation to ReLU Networks

With ReLU,
[
\text{ReLU}(w^\top x + b),
]
only one side of the boundary is active.

Variance normalization explains why:

* ReLU neurons often cluster around important boundaries.
* Small changes near zero matter more than large activations far away.
* Bias plays a central role in feature placement.

---

## Why This Is Not Standard Mahalanobis Distance

Mahalanobis distance requires a quadratic form and measures distance to a point.

A single linear neuron:

* Is linear, not quadratic
* Defines a surface, not a center
* Measures signed deviation, not radial distance

Calling this “Mahalanobis distance” without qualification is incorrect. Calling it a **Mahalanobis-aligned or variance-normalized geometry** is accurate.

---

## Implications for Interpretability

Interpreting neurons via variance-normalized distance:

* Resolves confusion about activation magnitude
* Explains when cosine intuitions fail
* Clarifies the role of bias
* Provides a principled notion of confidence

This interpretation becomes unavoidable in regimes where activation magnitude is constrained and precision is rewarded.

---

## Summary

A single linear neuron does not compute similarity or distance in the usual sense.

Under small-signal pressure, it computes a **variance-normalized signed distance to a learned boundary**. This quantity has a clear geometric and statistical meaning and provides a more faithful interpretation of neural activations than cosine similarity in many regimes.

---
