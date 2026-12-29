# GP Visualizer

**[Launch GP Visualizer](https://gp-visualizer.vercel.app)**

Explore Gaussian processes by changing a kernel, drawing functions, and conditioning on observations. The plots link each pair of times to its entry in the covariance matrix.

![Gaussian process illustration with a smooth draw and its covariance matrix](preview.svg)

## Run locally

Choose **Code → Download ZIP**, extract the archive, then open **[index.html](index.html)** in a modern browser. The app runs entirely offline with no dependencies, server, or API key.

## A first experiment

Can two processes have the same distribution at every time and still look completely different?

1. In **Prior**, press **1** for independent samples. Press **2** for the smooth kernel. Both start with zero mean and unit variance.
2. Increase the length scale. Watch the band along the matrix diagonal widen as distant values become more correlated.
3. Point at a cell to compare two times. The variance of their difference is $K_{ii}+K_{jj}-2K_{ij}$.
4. Press **N** to draw a new function from the same prior. **R** restores the defaults.

Changing kernels keeps the underlying standard normal draw fixed. This makes it easier to see what the kernel contributes.

## Workspace

| View | What to try |
| --- | --- |
| Prior | Overlay up to 12 draws and adjust mean, trend, and scale. |
| Two times | Move the correlation from −1 to 1. Inspect the conditional distribution at a chosen value. |
| Condition | Click to add observations, drag to move them, and Shift-click to inspect a prediction. Compare latent uncertainty with uncertainty for a new observation. |
| Matrix | Switch between the covariance matrix and its Cholesky factor. Reveal the independent innovations one at a time. |
| Kernel Builder | Combine blocks, enter a lag equation, or add weighted sine–cosine pairs. |
| Diagnostics | Inspect eigenvalues, numerical rank, conditioning, and factorization status. |

**Explore** offers six guided experiments. **Save CSV** exports the active view.

## Build a custom kernel

Open **Kernel Builder → Equation** and try

```text
exp(-0.5*(d/l)^2)*cos(2*pi*d/p)
```

Here `d` is the signed time difference, `l` controls how quickly correlation decays, and `p` sets the oscillation period. Choose **Apply to lab** to use the kernel across views.

## Numerical scope

The app evaluates a fixed grid of 97 times and adds $10^{-10}$ to the diagonal during Cholesky factorization. Diagnostics check the matrix on this grid. Passing that check alone cannot prove a formula defines a valid kernel on every possible input set. The shaded 95% intervals are pointwise.

For the underlying theory, see Rasmussen and Williams, *Gaussian Processes for Machine Learning*, [Regression](https://gaussianprocess.org/gpml/chapters/RW2.pdf) and [Covariance Functions](https://gaussianprocess.org/gpml/chapters/RW4.pdf).

## Development

The HTML, CSS, and JavaScript live in one file. Edit `index.html` and reload. For a quick check, choose Periodic with period 24, set observation noise to zero, and add a single observation at time 24. The latent mean should repeat at times 0, 48, 72, and 96.
