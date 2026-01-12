# Visualization Alternatives

This note outlines alternative visualization objectives that are better aligned with distance-based and mixed geometries than standard activation maximization. The goal is not to discard visualization, but to **match the objective to the learned geometry**.

---

## Why Maximization Is Often the Wrong Objective

Activation maximization assumes:

* Larger activation means stronger feature presence
* The feature is a prototype
* Extremes are informative

In distance-based regimes:

* Extremes are meaningless or penalized
* The feature lives at a boundary
* Meaning is local, not global

Visualization must therefore shift from maximizing responses to **characterizing structure near reference points**.

---

## Zero-Crossing Visualization

Instead of maximizing activation, search for inputs where:
[
w^\top x + b \approx 0.
]

Then visualize:

* Local neighborhoods around zero crossings
* Directions that move inputs across the boundary
* Minimal perturbations that flip sign

This reveals the feature as a transition, not a peak.

---

## Level-Set Exploration

Fix the activation to a small value ( \epsilon ) and explore the level set:
[
{x : |w^\top x + b| = \epsilon}.
]

Visualizing variation along level sets shows:

* What the neuron is invariant to
* Which dimensions matter
* How tight the boundary is

This is especially useful for ReLU networks.

---

## Minimal-Distance Inputs

Optimize for inputs that:

* Minimize absolute activation
* Stay on the data manifold
* Are stable under perturbation

These inputs are often far more representative of how the neuron is used than maximizers.

---

## Directional Sensitivity Maps

Measure sensitivity rather than magnitude:

* Compute gradients of activation w.r.t. input
* Visualize directions of maximal change
* Highlight boundary normals

This directly reflects the neuron’s learned orientation.

---

## Paired Visualization

For a given input:

* Find the closest point on the other side of the boundary
* Visualize both
* Highlight differences

This frames the neuron as a decision surface.

---

## Distribution-Constrained Visualization

Constrain optimization to:

* Typical input norms
* Empirical covariance
* Learned latent manifolds

This prevents leaving the regime where variance-normalized geometry is meaningful.

---

## Visualization via Noise Injection

Inject noise and observe response statistics:

* Mean activation
* Variance
* Sign stability

Visualize how the neuron behaves under uncertainty rather than at extremes.

---

## Visualization as Diagnostic, Not Explanation

Visualization should be used to:

* Diagnose geometry
* Identify regime
* Reveal failure modes

Not to assert definitive semantic labels.

---

## Mixed Geometry Strategies

In mixed regimes:

* Use maximization for similarity-based neurons
* Use boundary exploration for distance-based neurons
* Avoid one-size-fits-all methods

Geometry-aware selection improves interpretability.

---

## Summary

Effective visualization depends on geometry.

When neurons encode boundaries rather than prototypes, visualization must focus on:

* Zero crossings
* Level sets
* Local transitions

Replacing activation maximization with geometry-aligned objectives yields more faithful and stable insights.

