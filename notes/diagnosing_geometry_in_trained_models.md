# Diagnosing Geometry in Trained Models

This note discusses how to infer whether a trained model—or a particular layer or neuron—operates in a similarity-based or distance-based geometry. The goal is not to enforce a taxonomy, but to provide tools for recognizing which interpretive regime applies.

---

## Geometry Is Learned, Not Declared

The geometry a neuron uses is not specified by architecture alone.

Two models with identical architectures can learn different geometries depending on:

* Loss functions
* Regularization strength
* Normalization layers
* Optimization dynamics

Diagnosis must therefore be empirical.

---

## Activation Distribution as a First Signal

Examine the distribution of activations over a dataset.

Indicators of similarity geometry:

* Heavy-tailed positive activations
* Frequent large values
* Meaningful ordering by magnitude

Indicators of distance geometry:

* Activations tightly clustered near zero
* Symmetric deviations around zero (pre-ReLU)
* Sharp changes near zero crossings

Activation histograms often reveal more than weight inspection.

---

## Sensitivity to Norm Scaling

Artificially rescale weights or inputs and observe behavior.

* If outputs scale proportionally and predictions change, scale matters → similarity geometry.
* If outputs rescale but decisions remain stable, scale is suppressed → distance geometry.

Robustness to scaling is a strong signal of boundary-based semantics.

---

## Role of Bias in Predictions

Zero out bias terms and re-evaluate behavior.

* Large performance drop suggests boundary-based geometry.
* Small or no change suggests directional geometry.

Bias sensitivity indicates whether zero crossings are meaningful.

---

## Gradient Magnitude Near Zero

Inspect gradients of the loss with respect to activation.

* Large gradients at large activations suggest maximization regime.
* Large gradients near zero suggest minimization regime.

Responsibility concentration can often be inferred from gradient flow.

---

## Local Linearity Probes

Perturb inputs slightly along random directions and measure response.

* Similarity geometry: response changes smoothly with direction.
* Distance geometry: response changes sharply near boundaries.

This can be done locally around typical inputs.

---

## Nearest-Neighbor Stability

Compute nearest neighbors under different metrics.

* If cosine neighbors are stable and predictive, similarity geometry dominates.
* If variance-aware or Euclidean neighbors explain predictions better, distance geometry dominates.

Metric sensitivity is diagnostic.

---

## Feature Visualization Behavior

Attempt activation maximization.

* If visualizations are stable and meaningful, similarity geometry is likely.
* If visualizations are adversarial or degenerate, distance geometry may dominate.

Visualization failure is itself a signal.

---

## LayerNorm and Regularization Clues

Inspect training setup.

* Strong weight decay, noise injection, or margin losses favor distance geometry.
* Weak regularization and max-style objectives favor similarity geometry.

Architecture alone is insufficient; training details matter.

---

## Mixed Geometries Are Common

Different layers—or even different neurons in the same layer—can operate in different regimes.

Early layers may be similarity-based; later layers may be boundary-based.

Diagnosis should be granular.

---

## Geometry Can Change During Training

Geometry is not static.

Early training often exhibits scale-seeking behavior; later phases may become scale-averse as regularization and saturation kick in.

Snapshots across training can reveal transitions.

---

## Summary

Diagnosing neuron geometry requires observing behavior, not reading intent.

Key signals include:

* Activation distributions
* Scaling sensitivity
* Bias dependence
* Gradient localization
* Metric stability

Interpretability methods must adapt to the diagnosed geometry rather than assuming one a priori.

---
