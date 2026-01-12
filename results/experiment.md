# Activation Sign Comparison Experiment

## Overview

This experiment tests whether flipping the sign of activations (ReLU vs -ReLU) produces fundamentally different learned geometries, not just sign-flipped weights.

## Models Compared

| Model | Architecture | Loss |
|-------|-------------|------|
| Encoder + ReLU | Linear → ReLU | LSE + Variance + Correlation |
| Encoder + (-ReLU) | Linear → (-ReLU) | LSE + Variance + Correlation |
| SAE + ReLU | Linear → ReLU → Linear | MSE + L1 |
| SAE + (-ReLU) | Linear → (-ReLU) → Linear | MSE + L1 |

Where:
- **ReLU**: `max(0, x)` — produces positive activations
- **(-ReLU)**: `-max(0, x)` — produces negative activations

## Theoretical Motivation

The LSE loss has gradient `∂L/∂a = softmax(-a)`, which assigns responsibility to components with small activation values.

- **ReLU regime**: Small activation = low similarity → responsibility goes to dissimilar templates → network learns to maximize activation for matching inputs → cosine-like geometry (weights look like data prototypes)

- **(-ReLU) regime**: Small (most negative) activation = high similarity → responsibility goes to similar templates → network learns to minimize activation magnitude → Mahalanobis-like geometry (weights are decision boundary normals)

## Geometric Metrics

The experiment computes 8 metrics to distinguish the two regimes:

| Metric | Cosine (ReLU) | Mahalanobis (-ReLU) |
|--------|---------------|---------------------|
| Weight-Input Alignment | +0.3 to +0.8 | -0.2 to +0.2 |
| Activation-Cosine Correlation | +0.7 to +0.9 | -0.3 to +0.3 |
| Frac Bias Below Mean | < 50% | > 50% |
| Variance Normalization Index | ~0 | +0.3 to +0.7 |
| Frac Positive Pre-activation | < 0.5 | ~0.5 |
| Responsibility Entropy | Higher | Lower |
| Template Correlation | High | Low |
| Center-Surround Correlation | Positive | Negative |

## Running the Experiment

```bash
cd encoder_study
python scripts/run_activation_comparison.py
```

## Output

- `results/activation_comparison/results.json` — all metrics
- `results/activation_comparison/geometric_metrics.json` — geometric metrics only
- `results/activation_comparison/*.png` — weight visualizations
- `results/activation_comparison/comparison_all.pdf` — side-by-side comparison

## Key Test

If -ReLU simply produces negated ReLU weights, the geometric metrics would be similar (just sign-flipped). If the geometry is truly different, the metrics will diverge significantly.