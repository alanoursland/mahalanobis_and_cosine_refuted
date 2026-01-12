# Failure Cases for Feature Visualization

This note analyzes why standard feature visualization techniques—especially activation maximization—often produce misleading, unstable, or uninterpretable results, and how these failures follow naturally from the geometry induced by the learning regime.

---

## Feature Visualization Assumes Activation Maximization

Most feature visualization methods implicitly assume:

* Larger activation means stronger feature presence.
* Maximizing activation reveals the feature.
* The neuron represents a prototype.

These assumptions are valid only in scale-seeking, activation-maximizing regimes.

When these assumptions fail, visualization fails.

---

## Maximization Breaks in Distance-Based Regimes

In activation-minimizing regimes:

* Large activations are penalized.
* The neuron is optimized to remain near zero.
* Meaning lives at the boundary, not the peak.

Activation maximization therefore pushes the input *away* from meaningful regions.

The resulting visualizations:

* Look adversarial or noisy
* Do not resemble natural data
* Fail to explain behavior

This is not a bug in the visualization method; it is a mismatch of geometry.

---

## Bias-Induced Artifacts

Bias allows neurons to shift activation without changing orientation.

During maximization:

* The optimizer exploits bias
* Inputs are driven to extreme regions
* Visualizations reflect bias exploitation, not feature structure

This produces “features” that are artifacts of optimization rather than representations used by the model.

---

## Norm Explosion and Ill-Posed Objectives

Activation maximization is ill-posed when:

* Weight norms are large
* Input norms are unconstrained
* No explicit regularization is applied

The optimizer drives the input toward infinity in a direction that increases dot product, regardless of alignment or semantics.

Cosine similarity would not do this, but the network is not computing cosine similarity.

---

## ReLU Saturation Effects

ReLU introduces flat regions:

* Once activation is large, gradient stops providing structural information.
* Maximization ignores boundary structure.
* The zero crossing, which defines semantics, is bypassed.

This leads to visualizations that emphasize extreme regions rather than meaningful transitions.

---

## Distribution Shift in Visualization Space

Visualization optimizes in input space, not data space.

In distance-based regimes:

* Meaning depends on typical variance
* Visualization leaves the data manifold
* Learned geometry no longer applies

The further the visualization moves from typical inputs, the less interpretable it becomes.

---

## Neurons That Encode Absence

Some neurons are most informative when activation is *low*.

Activation maximization:

* Misses these neurons entirely
* Produces blank or noisy results
* Leads to incorrect claims that the neuron is “dead” or “uninterpretable”

Under a distance interpretation, these neurons are highly meaningful.

---

## False Confirmation of Cosine Narratives

Visualization can misleadingly support cosine interpretations because:

* Maximization aligns with alignment heuristics
* Boundary information is ignored
* Bias effects are hidden

This creates a self-confirming loop: methods that assume cosine geometry produce results that appear to support cosine geometry.

---

## Alternative Visualization Objectives

In distance-based regimes, better objectives include:

* Minimizing absolute activation
* Exploring level sets near zero
* Finding points of maximal gradient change
* Visualizing decision boundary neighborhoods

These reveal boundary structure rather than prototypes.

---

## Why Visualization Is Still Useful

Visualization is not useless—it is just conditional.

Used correctly:

* It can diagnose the learning regime
* It can reveal whether a neuron is scale-seeking or scale-averse
* It can guide choice of interpretability tools

But it must be geometry-aware.

---

## Summary

Feature visualization fails when its objective conflicts with the neuron’s learned geometry.

Activation maximization:

* Assumes similarity geometry
* Breaks in distance geometry
* Produces artifacts rather than insight

Recognizing this explains many long-standing visualization pathologies and suggests principled alternatives.

