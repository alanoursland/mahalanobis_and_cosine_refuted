# Case Studies and Thought Experiments

This note presents simplified examples and thought experiments that illustrate how activation-maximizing and activation-minimizing regimes produce radically different neuron semantics, even with identical architectures.

The goal is intuition, not completeness.

---

## Case 1: Single Linear Neuron, Two Losses

Consider a single neuron
[
s(x) = w^\top x + b
]
trained on the same dataset under two different objectives.

### Activation-Maximizing Loss

Suppose the loss rewards large positive activations (e.g., via ReLU → LSE).

Observed behavior:

* ( |w| ) grows
* ( b ) shifts to increase firing rate
* Alignment improves but is not isolated
* Large activations dominate responsibility

Interpretation:

* The neuron acts as a coarse template matcher
* Confidence ≈ activation magnitude
* Cosine-like intuitions feel reasonable

### Activation-Minimizing Loss

Now negate before LSE so that smaller activations receive responsibility.

Observed behavior:

* Norm growth is suppressed
* Bias positions the zero crossing carefully
* Alignment targets low-variance directions
* Responses cluster near zero

Interpretation:

* The neuron defines a boundary
* Confidence ≈ distance from zero
* Cosine intuitions invert or fail

---

## Case 2: Two Neurons Competing via LSE

Two neurons see the same inputs.

### Maximizing Regime

* The neuron that fires most often wins
* The other becomes redundant
* Features become broad and overlapping

This mirrors prototype competition.

### Minimizing Regime

* The neuron that best places its zero crossing wins
* Boundaries partition input space
* Features specialize on transitions

This mirrors space partitioning.

---

## Case 3: The Role of Bias in One Dimension

Let ( x \in \mathbb{R} ), and consider
[
s(x) = wx + b.
]

### Cosine Story

With no bias:

* Feature is “positive direction”
* Zero has no special meaning

### Distance Story

With bias:

* Feature is at ( x = -b/w )
* Zero is the reference point
* Small deviations are meaningful

The presence or absence of bias flips semantics.

---

## Case 4: Feature Visualization Failure

Standard feature visualization maximizes activation.

In an activation-minimizing regime:

* Maximization produces extreme, meaningless inputs
* True informative inputs lie near zero
* Visualization inverts meaning

This explains why some visualizations look adversarial or uninterpretable.

---

## Case 5: Nearest Neighbor Explanations

Take a trained model and explain a prediction by nearest neighbors.

### Using Cosine Distance

* Neighbors align in direction
* May be far from decision boundaries
* Explanation feels generic

### Using Distance-to-Boundary

* Neighbors lie near transitions
* Highlight decisive features
* Explanation matches behavior

Same model, different geometry.

---

## Case 6: LayerNorm Does Not Fix Cosine Geometry

LayerNorm normalizes activations, not weights.

* Alignment is still entangled with bias
* Norm information re-enters downstream
* Cosine assumptions remain violated

Normalization does not restore angular semantics.

---

## Case 7: Distribution Shift

Under distribution shift:

* Norms change
* Variances change
* Alignment remains similar

Cosine explanations appear stable but fail behaviorally.

Distance-based interpretations adapt naturally.

---

## Case 8: ReLU Networks as Partitioners

Stacking ReLU layers creates piecewise-linear regions.

* Boundaries compose
* Features interact via intersections
* Meaning lives at transitions

Similarity metaphors hide this structure.

---

## Summary

These cases illustrate a consistent theme:

* The same neuron can behave as a template matcher or a boundary detector.
* The difference is not architectural but geometric.
* Loss and responsibility allocation determine semantics.

Interpretability must follow geometry, not habit.

---
