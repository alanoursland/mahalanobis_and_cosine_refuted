# Conjecture Refuted: Activation Direction Does Not Determine Feature Geometry

## The Conjecture

Building on the implicit EM framework developed in prior work, I hypothesized that **optimization pressure on activation magnitude** would determine the geometry of learned features.

The conjecture proposed two distinct regimes:

| Regime | Optimization Pressure | Predicted Geometry |
|--------|----------------------|-------------------|
| **Scale-seeking** | Maximize activations | Cosine-like templates (alignment = confidence) |
| **Scale-averse** | Minimize activations | Mahalanobis-like boundaries (distance = confidence) |

The intuition: LogSumExp's gradient is softmax, which assigns *responsibility* for learning. Maximizing activations assigns responsibility to large values; minimizing assigns responsibility to small values. These different responsibility allocations should produce visibly different feature geometries.

A sign flip in the activation function should be sufficient to switch regimes:
- `Linear → ReLU → LSE` induces activation maximization
- `Linear → (-ReLU) → LSE` induces activation minimization

## The Experiment

Four model configurations were trained on MNIST:

| Model | Architecture | Optimization Target |
|-------|-------------|---------------------|
| Encoder + ReLU | Linear → ReLU → EMLoss | Maximize (a ≥ 0, minimize -logsumexp(-a)) |
| Encoder + (-ReLU) | Linear → (-ReLU) → EMLoss | Minimize (a ≤ 0, minimize -logsumexp(-a)) |
| SAE + ReLU | Linear → ReLU → Linear → MSE+L1 | Baseline |
| SAE + (-ReLU) | Linear → (-ReLU) → Linear → MSE+L1 | Baseline with sign flip |

EMLoss = LSE + InfoMax (variance + decorrelation regularization)

## Results

### Feature Visualization

| | Maximize Activations | Minimize Activations |
|--|---------------------|---------------------|
| **Encoder (EMLoss)** | Digit templates | Digit templates |
| **SAE** | Noise | Noise |

**The sign flip did not change feature geometry.**

Both encoder conditions produced clear digit prototypes with center-surround structure. Both SAE conditions produced unstructured noise in the encoder weights.

### Quantitative Metrics

| Metric | Encoder ReLU | Encoder -ReLU | SAE ReLU | SAE -ReLU |
|--------|-------------|---------------|----------|-----------|
| L0 Density | 27% | 86% | 52% | 52% |
| Mean Activation | 34 | -354 | 0.06 | -0.06 |
| Std Activation | 99 | 713 | 0.08 | 0.08 |

The encoder conditions differ dramatically in **operating regime** (scale, sparsity) but not in **feature geometry**.

The SAE is perfectly symmetric—the decoder absorbs the sign flip entirely.

### Loss Behavior

The loss values are not directly comparable between encoder conditions:

- **Encoder ReLU**: a ≥ 0, so -a ≤ 0, so logsumexp(-a) is small. Loss starts near 0, optimizes toward -∞.
- **Encoder (-ReLU)**: a ≤ 0, so -a ≥ 0, so logsumexp(-a) is large. Loss starts very negative, optimizes toward 0.

They traverse the same loss function in opposite directions.

## Interpretation

### What Was Refuted

The hypothesis that activation magnitude pressure determines feature geometry.

Specifically:
- Maximizing activations does **not** produce cosine-like templates
- Minimizing activations does **not** produce Mahalanobis-like boundaries
- The sign flip changes the **operating regime**, not the **learned geometry**

### What Remains Standing

The core theoretical framework is unaffected:

1. **Distance interpretation**: Linear layers compute distances from hyperplane boundaries
2. **Gradient-responsibility identity**: ∂L/∂d_j = -r_j exactly
3. **Implicit EM**: Gradient descent on LSE objectives performs EM
4. **Volume control**: Variance + decorrelation serve as the neural log-determinant
5. **Decoder-free SAE**: The theory-derived model outperforms heuristic designs

### The Actual Finding

**InfoMax regularization dominates feature geometry.**

The variance and decorrelation terms force interpretable structure regardless of whether activations are maximized or minimized. The LSE term provides soft competition and determines the operating regime (scale, sparsity), but the InfoMax terms shape *what* features look like.

The contrast with SAE is instructive:
- EMLoss has nowhere to hide structure—the encoder must carry it
- SAE offloads structure to the decoder—the encoder can remain unstructured

This suggests a simpler thesis than two distinct geometries:

> **Explicit volume control produces interpretable features. Implicit volume control through reconstruction does not.**

## Implications for the Broader Theory

The two-regime hypothesis was an extension built on top of the implicit EM framework. The foundation held; the extension did not.

This is normal science. A conjecture was formalized, tested, and refuted. The refutation itself is informative—it tells us that feature geometry is determined by the regularization structure, not by the direction of optimization pressure.

The framework remains a viable foundation for principled model design. What has been refined is our understanding of which components of the objective control which aspects of learned representations:

| Objective Component | Controls |
|--------------------|----------|
| LSE term | Soft competition, operating regime (scale, sparsity) |
| Variance penalty | Prevents dead units |
| Decorrelation penalty | Prevents redundancy, shapes feature geometry |
| Activation sign | Operating regime only—not geometry |

## Next Steps

Possible directions given this result:

1. **Isolate InfoMax effects**: Train with LSE only vs InfoMax only to determine which term is necessary/sufficient for interpretable features

2. **Vary regularization strength**: Do templates emerge at any λ_var, λ_tc, or is there a threshold?

3. **Test on deeper networks**: Does InfoMax-induced structure propagate through layers?

4. **Examine the bias**: The bias term converts correlation into a distance threshold. How does bias distribution differ between conditions?

## Conclusion

The conjecture that maximize/minimize activation regimes produce distinct feature geometries was refuted experimentally. Both regimes produce digit templates under EMLoss.

The finding refines rather than undermines the implicit EM framework. Feature geometry is controlled by volume regularization (InfoMax), not by the direction of optimization pressure. The objective's structure—not the sign of activations—determines what features look like.

Disproving a theory is a successful outcome. The search space has been narrowed.