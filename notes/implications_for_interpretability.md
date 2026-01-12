Here is **notes/implications_for_interpretability.md**, tying the earlier notes together and focusing on consequences rather than mechanisms.

---

# Implications for Interpretability

This note summarizes how the distinction between activation-maximizing and activation-minimizing regimes changes how neural network features should be interpreted, analyzed, and visualized.

---

## There Is No Single Meaning of “Feature Strength”

A central implication is that **activation magnitude does not have a universal semantics**.

Depending on the optimization regime:

* Large activation can mean strong feature presence.
* Small activation can mean high confidence.
* Zero activation can be the most meaningful point.

Interpretability methods that assume “more activation = more feature” are therefore regime-dependent, not universally valid.

---

## Cosine Interpretations Are Conditional, Not General

Cosine similarity is often used implicitly in:

* Feature visualization
* Probing
* Nearest-neighbor explanations
* Attention analysis

These interpretations are only defensible in scale-seeking regimes where large activations are rewarded. Applying cosine logic in scale-averse regimes can invert meaning: the most informative inputs may be those closest to zero, not those that maximize activation.

This explains why some interpretability analyses feel brittle or contradictory across architectures and losses.

---

## Bias Must Be Treated as a First-Class Object

Many interpretability techniques ignore bias or fold it into weights.

Under a boundary-based interpretation:

* Bias defines feature location.
* Zero crossings define semantics.
* Ignoring bias erases the feature itself.

This suggests that interpretability tools should visualize affine decision surfaces, not just weight directions.

---

## Feature Visualization Needs to Change

Standard feature visualization maximizes activation.

This is appropriate in activation-maximizing regimes but misleading in activation-minimizing ones.

In scale-averse regimes, meaningful visualizations should instead:

* Find inputs near the zero crossing
* Explore minimal-activation manifolds
* Characterize variance-normalized distance

Maximization can produce adversarial or irrelevant examples in these settings.

---

## Nearest-Neighbor Methods Depend on Geometry

Nearest-neighbor explanations implicitly assume a metric.

* Cosine neighbors assume alignment-based geometry.
* Mahalanobis-like neighbors assume variance-aware distance.

Using cosine distance in a boundary-centric regime can highlight irrelevant examples and hide decisive ones.

Interpretability pipelines must match the neighbor metric to the learning regime.

---

## ReLU Networks Are Boundary Systems, Not Template Libraries

ReLU networks are often described as collections of feature detectors.

Under the distance-to-boundary view:

* Neurons are boundary markers.
* Features are transitions, not prototypes.
* Computation is driven by crossings, not peaks.

This reframes deep networks as **piecewise-linear partitioners of space**, which aligns better with their actual behavior.

---

## Confidence Is Contextual, Not Absolute

“Confidence” in neural networks is often conflated with probability or certainty.

In this framework:

* Confidence means distance from a learned reference surface.
* The reference is neuron-specific and distribution-dependent.
* Larger magnitude does not necessarily imply higher confidence.

This helps explain why confidence estimates can be brittle under distribution shift.

---

## Interpretability Depends on Loss Geometry

Two models with identical architectures can learn radically different neuron semantics depending on:

* Regularization strength
* Normalization layers
* Loss functions
* Pooling operations (e.g., LSE vs mean)

Interpretability must therefore be **loss-aware**, not just architecture-aware.

---

## Why Interpretability Debates Stall

Many debates in interpretability implicitly assume a single geometry.

When researchers disagree about what neurons “mean,” they may be analyzing:

* Different regimes
* Different losses
* Different responsibility structures

Without making these assumptions explicit, arguments talk past each other.

---

## Practical Recommendations

Interpretability methods should:

* Identify whether learning is scale-seeking or scale-averse
* Inspect activation distributions, not just maxima
* Analyze bias and zero crossings
* Match similarity metrics to optimization regime
* Avoid universal claims about activation magnitude

---

## Summary

The key implication is that **interpretability is geometry-dependent**.

Neural networks do not encode features in a single, canonical way. Activation-maximizing regimes support cosine-like interpretations; activation-minimizing regimes support distance-to-boundary interpretations.

Recognizing which regime a model operates in is a prerequisite for meaningful interpretability.
