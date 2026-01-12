# Cosine Failure Modes

This note catalogs the ways in which cosine similarity fails as a literal or even approximately correct interpretation of neural network activations. The goal is not to argue that cosine intuitions are useless, but to show that they are **structurally unsupported by the computation** except in narrowly constrained cases.

---

## Cosine Requires Normalization That Usually Does Not Exist

True cosine similarity between two vectors requires explicit normalization of both:
[
\cos(\theta) = \frac{w^\top x}{|w| |x|}
]

In standard neural networks:

* Weight vectors are not normalized.
* Activation vectors are not normalized at the moment of interaction.
* Any normalization (LayerNorm, RMSNorm, BatchNorm) is applied at architectural boundaries, not per neuron.

As a result, neurons compute **unnormalized dot products**, not angles. Scale directly affects activation magnitude, which cosine similarity explicitly removes.

Cosine interpretations implicitly assume a normalization step that is simply not present in the computation graph.

---

## Weight Norm Is a Free Optimization Knob

Gradient descent is free to increase ( |w| ) to reduce loss unless constrained by regularization.

This has two consequences:

* Larger activations can be achieved without improving alignment.
* Activation magnitude cannot be interpreted as angular similarity.

Even when alignment improves during training, it is entangled with norm growth. Any interpretation that ignores norm implicitly assumes a constraint that does not exist.

Weight decay partially mitigates this but does not enforce normalization; it merely trades off norm growth against loss reduction.

---

## Input Norm Is Uncontrolled and Often Meaningful

Cosine similarity discards input magnitude. Neural networks do not.

Two inputs with identical direction but different norms:

* Have identical cosine similarity.
* Can produce vastly different activations.
* Can lead to different downstream behavior.

If activation magnitude matters to the model, cosine similarity cannot be the underlying signal.

This is especially problematic in networks where norm encodes meaningful information (e.g., attention scores, residual stream magnitudes).

---

## Bias Destroys Angular Geometry

Cosine similarity is inherently origin-centered. Angles only make sense relative to the origin.

The moment a bias term is introduced:
[
s(x) = w^\top x + b
]
the neuron is no longer measuring alignment with a direction through the origin. It is measuring position relative to a translated hyperplane.

Bias allows:

* Strong activation without good alignment.
* Suppression of activation despite strong alignment.

From a geometric standpoint, bias collapses the cosine interpretation entirely. From an optimization standpoint, bias is a cheap and powerful knob that gradient descent eagerly exploits.

Any cosine-based story that ignores bias is describing a different model than the one being trained.

---

## ReLU Gating Breaks Symmetry

Cosine similarity is symmetric with respect to sign: positive and negative angles are equally meaningful.

ReLU destroys this symmetry by:

* Zeroing negative responses.
* Creating half-space detectors rather than directional comparators.

After ReLU, the neuron is not responding to “how aligned” an input is, but to whether it lies on a particular side of a learned boundary.

This is incompatible with cosine interpretations, which assume full angular information.

---

## Activation Maximization Encourages Scale, Not Geometry

In many architectures and losses, large activations are rewarded:

* Max or LogSumExp pooling
* Softmax responsibility allocation
* Attention mechanisms

In these regimes, gradient descent is incentivized to:

* Increase norms
* Shift biases
* Exploit scale wherever possible

Cosine similarity survives only as a **secondary heuristic** because alignment is one of the few knobs that generalizes across inputs. But it is not the quantity being optimized.

The neuron behaves more like an amplifier than a matcher.

---

## Cosine Confuses Templates with Boundaries

Cosine similarity suggests a prototype-based interpretation:

* The neuron represents a feature direction.
* Activation measures closeness to that prototype.

In reality, with bias and ReLU, neurons implement **decision surfaces**, not prototypes.

Feature learning often consists of placing a boundary:
[
w^\top x + b = 0
]
and measuring distance from it, not similarity to a point.

Cosine similarity has no natural way to represent this behavior.

---

## Alignment Can Occur Without Cosine Semantics

A common defense of cosine interpretations is that alignment *does* emerge during training.

This is true — but misleading.

Alignment emerges because:

* It improves generalization.
* It correlates with task-relevant structure.
* It is one of the few stable knobs under distribution shift.

But alignment does not imply cosine similarity is being computed or optimized. It merely means gradient descent rotates weights toward useful directions while simultaneously exploiting scale and offset.

Alignment ≠ cosine geometry.

---

## When Cosine Is Actually Appropriate

Cosine interpretations are most defensible when all of the following hold:

* Weights are explicitly normalized.
* Inputs are explicitly normalized.
* Bias is absent or negligible.
* Downstream computation ignores magnitude.
* Activations are interpreted only directionally.

These conditions are rare in standard feedforward networks, but can arise in:

* Contrastive learning objectives
* Explicit metric learning setups
* Certain attention formulations (approximately)

Outside these cases, cosine similarity should be treated as a metaphor, not a model.

---

## Summary

Cosine similarity fails as a literal interpretation of neural activations because:

* Normalization is missing.
* Scale is meaningful.
* Bias breaks angular geometry.
* Nonlinearities induce boundary behavior.
* Optimization rewards magnitude, not angle.

Cosine intuitions persist because they are simple and sometimes correlate with behavior — not because they reflect what neurons compute.

This motivates the need for alternative interpretations, especially in regimes where activation magnitude is constrained and precision, not scale, is rewarded.

---
