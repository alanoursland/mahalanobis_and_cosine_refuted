Here is **notes/distance_vs_similarity_geometries.md**, completing the conceptual arc and explicitly contrasting the two geometries.

---

# Distance vs Similarity Geometries

This note contrasts two fundamentally different geometric interpretations that arise in neural networks: **similarity-based geometries**, where meaning comes from alignment or proximity to a prototype, and **distance-based geometries**, where meaning comes from deviation from a learned boundary. The core claim is that these are not interchangeable metaphors, but distinct regimes induced by optimization.

---

## Two Ways to Give Meaning to a Scalar

A neuron produces a scalar. That scalar can be interpreted in two qualitatively different ways:

1. **Similarity**: larger values mean “more like” a feature.
2. **Distance**: values measure how far an input is from a reference surface.

Both interpretations are common, but they rely on incompatible geometries.

---

## Similarity Geometry

In a similarity geometry:

* Features are represented as prototypes or directions.
* Meaning is derived from alignment or closeness.
* Larger values indicate stronger presence.

Cosine similarity is the canonical example.

### Properties

* Origin-centered
* Directional
* Scale-invariant (by design)
* Prototype-based

### Neural Conditions

Similarity geometry is most plausible when:

* Activation maximization is rewarded
* Norm growth is cheap
* Bias is absent or negligible
* Downstream computation ignores magnitude

In practice, these conditions are rare and fragile.

---

## Distance Geometry

In a distance geometry:

* Features are represented as boundaries or reference surfaces.
* Meaning comes from deviation, not alignment.
* Zero (or a small value) is the most informative point.

The neuron measures signed or unsigned distance from a learned surface, often in normalized units.

### Properties

* Affine
* Boundary-centric
* Scale-sensitive
* Distribution-aware

### Neural Conditions

Distance geometry emerges when:

* Activation magnitude is penalized
* Precision is rewarded
* Responsibility concentrates on small values
* Bias plays a central role

This regime is common in regularized or noise-constrained networks.

---

## The Role of Zero

Zero plays radically different roles:

* In similarity geometry, zero means “no match.”
* In distance geometry, zero is the feature itself.

Confusing these leads to misinterpretation of neuron behavior.

---

## Bias as the Geometry Switch

Bias is almost irrelevant in similarity geometry and essential in distance geometry.

* Similarity interpretations want origin-centered comparisons.
* Distance interpretations require affine placement.

Bias therefore acts as a **geometry switch**, enabling boundary-based features.

---

## Scale Has Opposite Meanings

Scale behaves oppositely in the two regimes:

* In similarity geometry, larger scale strengthens confidence.
* In distance geometry, larger scale weakens meaning by destroying precision.

This explains why the same activation value can mean opposite things in different models.

---

## Why Cosine Is Overused

Cosine similarity is popular because it is:

* Simple
* Visualizable
* Dimensionless
* Familiar

But these conveniences hide strong assumptions about geometry that are often violated.

Distance geometries are harder to visualize and require distributional information, so they are often ignored even when they are more accurate.

---

## Boundary-Based Features Explain ReLU Networks

ReLU networks naturally implement distance geometries:

* ReLU gates at zero.
* Computation changes at boundaries.
* Networks partition space into regions.

Similarity metaphors obscure this structure.

---

## Nearest Neighbors Depend on Geometry

Similarity geometry suggests nearest neighbors should be found by cosine distance.

Distance geometry suggests neighbors should be found by variance-aware, boundary-relative distance.

Using the wrong metric produces misleading explanations.

---

## Geometry Is Not an Interpretive Choice

The geometry is not something the interpreter chooses.

It is induced by:

* Loss functions
* Regularization
* Normalization
* Responsibility allocation

Interpretability must infer geometry before assigning semantics.

---

## Summary

Neural networks operate under two incompatible geometries:

* **Similarity geometry**, where features are directions and magnitude means confidence.
* **Distance geometry**, where features are boundaries and confidence means proximity.

Much of the confusion in interpretability comes from applying similarity-based intuitions in distance-based regimes.

Making this distinction explicit is necessary for faithful explanations of neural computation.

