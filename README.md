# Recovering a Blurred Image via ℓ1 Deblurring (LP + HiGHS)

This project recovers a clean image from a blurred and partially corrupted observation using a **robust ℓ1 data-fidelity model** and solves it as a **Linear Program (LP)** with the **HiGHS** solver (`scipy.optimize.linprog`).  
The approach is designed to be **robust to sparse outliers** in the measurements.

**Authors:** Mbaku Louisa Tezah
**Date:** December 2026 
**Report:** See `Report.pdf` for full derivations and experiments. :contentReference[oaicite:0]{index=0}

---

## Project Overview

Blurring and noise are common in imaging systems (motion blur, sensor noise, environmental interference).  
We model the degradation as a linear forward model and recover the unknown clean image by solving a convex optimization problem.

---

## Forward Model

The blurred and corrupted observation is modeled as:

$$
\tilde{x} = A\bar{x} + b
$$

where:

- $$\bar{x}\in[0,1]^n$$ is the unknown clean image (vectorized)
- $$A\in\mathbb{R}^{n\times n}$$ is a known blur operator (convolution matrix)
- $$b\in\mathbb{R}^n$$ is a sparse corruption vector (outliers)
- $$\tilde{x}\in[0,1]^n$$ is the observed blurred + corrupted image

---

## Optimization Problem (ℓ1 Deblurring)

We recover an approximation $$x\approx\bar{x}$$ by solving:

$$
\min_{x\in[0,1]^n} \ \|Ax-\tilde{x}\|_1 + \lambda\|x\|_1
$$

- $$\|Ax-\tilde{x}\|_1$$: **robust data fidelity** (handles sparse outliers)
- $$\lambda\|x\|_1$$: **sparsity regularization** (controls noise/overfitting)
- $$0\le x \le 1$$: enforces valid pixel intensities

This is convex but non-differentiable due to absolute values, so we reformulate it as an LP.

---

## LP Reformulation

Introduce auxiliary variables $$t\ge 0$$ such that:

$$
|Ax-\tilde{x}| \le t
\quad\Longleftrightarrow\quad
\begin{cases}
Ax-\tilde{x}\le t\\
-Ax+\tilde{x}\le t
\end{cases}
$$

The equivalent LP becomes:

$$
\min_{x,t}\ \mathbf{1}^\top t+\lambda\,\mathbf{1}^\top x
$$

subject to:

$$
\begin{cases}
Ax-\tilde{x}\le t\\
-Ax+\tilde{x}\le t\\
0\le x\le 1\\
t\ge 0
\end{cases}
$$

This is exactly what the solver implementation builds and passes to HiGHS. :contentReference[oaicite:1]{index=1}

---

## Solver

We solve the LP using:

- `scipy.optimize.linprog(method="highs")`
- sparse matrices (`scipy.sparse`) for efficiency

Outputs:

- $$x^\star$$: recovered clean image (vectorized)
- solver result object (`res`) containing status, objective value, etc.

---

## Vertex (Extreme Point) Test

Since LP optima occur at extreme points (vertices), we verify whether the returned solution is a vertex by:

1. collecting **active constraints** (tight within tolerance)
2. forming the active constraint matrix
3. checking if it has **full column rank** (rank = #variables)

This matches the vertex discussion in the report. :contentReference[oaicite:2]{index=2}

---

## Datasets / Examples

The experiments run on three MATLAB `.mat` files:

- **Example0.mat** (ground truth available)
- **Example1.mat** (no ground truth)
- **Example2.mat** (no ground truth)

Each file contains:

- `A`: blur operator
- `xtilde`: blurred/corrupted image
- (Example0 only) `xtrue` / `x_true` / `xTrue`: ground truth image

---

## Results Summary (High-Level)

- HiGHS returns **optimal solutions** for all examples (status = optimal).
- The reconstruction is **strong under sparse corruption** due to ℓ1 fidelity.
- Performance is weaker under **dense Gaussian noise** (not sparse), as expected. :contentReference[oaicite:3]{index=3}

---

## Sensitivity to the Regularization Parameter λ

### Case 1: Ground truth available (Example0)

We sweep $$\lambda$$ over a log grid and compute:

$$
E(\lambda)=\frac{\|x^\star(\lambda)-\bar{x}\|_2}{\|\bar{x}\|_2}
$$

We plot error vs $$\lambda$$ on log–log axes and report the best $$\lambda$$ (minimum error). :contentReference[oaicite:4]{index=4}

### Case 2: No ground truth (Example1)

Without ground truth, we use an **L-curve** trade-off analysis:

- data fit: $$\|Ax^\star-\tilde{x}\|_1$$
- sparsity: $$\|x^\star\|_1$$

The elbow of the L-curve indicates a good balance of fidelity vs regularization. :contentReference[oaicite:5]{index=5}

---

## Noise Robustness Experiment

We test the model under three noise types added to `xtilde`:

1. **Gaussian noise** (dense, low amplitude)
2. **Salt & Pepper** (sparse impulses 0/1)
3. **Sparse outliers** (few large spikes)

Observation:

- ℓ1 fidelity is **robust to sparse corruptions** (salt & pepper, sparse outliers)
- ℓ1 fidelity performs poorly under **dense Gaussian noise** because too many pixels are corrupted

This behavior matches the theory of ℓ1 minimization and robust regression. :contentReference[oaicite:6]{index=6}

---

