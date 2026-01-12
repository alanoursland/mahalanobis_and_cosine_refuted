# Related Work — Annotated Notes

## Vaswani et al. (2017) — *Attention Is All You Need*

This paper introduces scaled dot-product attention, which is often casually described as computing “similarity” between queries and keys. In reality, attention uses **unnormalized dot products**, scaled by (1/\sqrt{d}) purely for variance control. This makes it a canonical example of similarity language being applied to a computation that is neither cosine nor metric. The scaling factor already hints at the importance of variance normalization for stability, aligning with this paper’s emphasis on magnitude, variance, and responsibility rather than pure alignment.

---

## Lee et al. (2018) — *A Simple Unified Framework for Detecting Out-of-Distribution Samples and Adversarial Attacks*

This is the canonical “deep Mahalanobis” paper. It models deep features as class-conditional Gaussians and uses Mahalanobis distance to class means as a confidence score. While influential, this work operates at the **representation level**, not the neuron level, and assumes explicit quadratic distance computations. It motivates variance-aware confidence but does not explain how Mahalanobis-like geometry could arise from linear neurons or gradient descent itself.

---

## Oursland (2024) — *Interpreting Neural Networks through Mahalanobis Distance*

This paper introduces a neuron-level interpretation connecting linear activations, data covariance, and Mahalanobis-like geometry. It shows that even a single linear node can be meaningfully interpreted through variance-normalized projections. The current work extends this idea by identifying **when** such an interpretation is appropriate (activation-minimizing regimes) and contrasting it explicitly with cosine-style regimes induced by activation maximization.

---

## Oursland (2025) — *Gradient Descent as Implicit EM in Distance-Based Neural Models* (arXiv:2512.24780)

This paper makes an exact algebraic connection between LogSumExp objectives and EM-style responsibility assignment, showing that gradient descent implicitly performs an E-step when optimizing LSE-based losses. This result underpins the responsibility-based interpretation used in the current work. The present paper differs in focus: rather than formalizing EM equivalence, it uses responsibility allocation to explain **geometric regime changes** (max vs min, similarity vs distance) at the level of individual neurons.

---

## Oursland (2025) — Neural Networks Learn Distance Metrics

This preprint hypothesizes and empirically investigates the idea that neural networks can naturally favor distance-based representations, in which smaller activations signal closer proximity to learned prototypes, contrasting the more common magnitude-based (intensity) interpretation. The experiments on MNIST variants—where architectures are constrained to learn either intensity or distance representations—show that this structural distinction affects performance and learned representations. It develops a geometric framework and introduces an architecture (OffsetL2) based on Mahalanobis distance equations to validate the framework empirically. This work is complementary to yours in that it posits and tests distance-based representations in practice, whereas your analysis derives when and why such representations should emerge from optimization geometry (via responsibility allocation and the sign flip in LogSumExp). Both works challenge the convention that activation magnitude universally encodes confidence, but your contribution adds mechanistic explanation and unifies it with the dual regression geometry viewpoint.

---
## Bishop (1995) — *Neural Networks for Pattern Recognition*

Bishop’s treatment of linear classifiers, Fisher discriminants, and variance normalization contains many of the mathematical ingredients relevant here, including the role of covariance in determining meaningful directions. However, these results are framed in classical statistical terms and do not address modern deep networks, LogSumExp aggregation, or interpretability. This work can be seen as importing those statistical intuitions into a modern neural optimization context.

---

## Duda, Hart, and Stork (2001) — *Pattern Classification*

This textbook develops Fisher LDA and variance-normalized linear discriminants, including the objective ( (w^\top(\mu_1-\mu_2))^2 / (w^\top \Sigma w) ). While mathematically related to the variance-normalized single-neuron interpretation, it assumes explicit class means and does not consider neuron semantics, biases, or nonlinear architectures. It provides background but not an interpretability framework.

---

## Amari (1998, 2016) — *Natural Gradient* / *Information Geometry and Its Applications*

Amari’s work introduces the idea that optimization induces a geometry defined by data statistics (via the Fisher information). This aligns conceptually with the claim that gradient descent shapes neuron geometry in variance-aware ways. However, natural gradient work typically treats geometry at the **parameter-space** level, not at the level of neuron activations or interpretability. The current work can be seen as an activation-space analogue.

---

## LeCun et al. (2006) — *A Tutorial on Energy-Based Learning*

This tutorial frames neural models in terms of energy functions and introduces the idea that learning shapes an energy landscape rather than producing explicit probabilities. LogSumExp naturally appears as a soft minimum / free-energy operator in this setting. While the energy-based perspective is compatible with this paper’s view, it does not distinguish activation-maximizing vs activation-minimizing regimes or connect them to cosine vs distance interpretations.

---

## Liu et al. (2020) — *Energy-Based Out-of-Distribution Detection*

This work popularized the use of negative LogSumExp over logits as an energy score. It normalizes the idea that LogSumExp is not just a numerical trick but a meaningful aggregation operator. However, the analysis is model-level and output-layer-focused, not neuron-level, and does not discuss geometry or interpretability of internal features.

---

## Olah et al. (2020–2024) — *Transformer Circuits / Mechanistic Interpretability*

Mechanistic interpretability work frequently analyzes linear maps and dot products in residual streams, often using cosine similarity as a diagnostic. This literature is important context: it makes linear algebra explicit but often slips into cosine-based language even when bias, scale, and affine effects are present. The current work explains why these cosine heuristics sometimes work and why they sometimes fail, depending on learning regime.

---

## Feature Visualization / Activation Maximization (Erhan et al. 2009; Olah et al. 2017; later surveys)

Activation maximization treats large activation as evidence of feature presence and seeks inputs that maximize neuron response. This implicitly assumes an activation-maximizing regime. The current work explains why activation maximization fails in activation-minimizing regimes and reframes these failures as geometric mismatches rather than optimization bugs.

---

## Cosine-Normalized Networks (e.g., “Cosine Normalization” papers)

Several works explicitly replace dot products with cosine similarity in neural layers to stabilize training or improve generalization. These papers are important because they show that **if cosine geometry is desired, it must be enforced**. Their existence strengthens the claim that vanilla linear layers should not be casually interpreted as computing cosine similarity.

---

## Smooth Min / Softmin via LogSumExp (various optimization and geometry papers)

In optimization and geometry processing, LogSumExp is often used as a smooth approximation to the minimum, with gradients assigning soft responsibilities to small values. This literature provides mathematical backing for the sign-flip argument used here, though it is rarely connected to neural network interpretability or feature semantics.

---

## KNN vs Mahalanobis OOD and Confidence Work (various, 2020–2024)

A large body of work compares nearest-neighbor, cosine, Euclidean, and Mahalanobis metrics in deep feature spaces. These papers highlight that **metric choice matters**, but they typically treat metrics as post hoc analysis tools rather than as consequences of training geometry. The current work aims to explain metric appropriateness from optimization dynamics.

---

## Summary Note to Self

Most prior work:

* Has *pieces* of the story (cosine alignment, LSE, EM, Mahalanobis, energy),
* But treats them at different scales (model-level, representation-level, statistical),
* And does not explain **why different neuron semantics arise in the same architecture**.

This paper’s niche is precisely that seam.

