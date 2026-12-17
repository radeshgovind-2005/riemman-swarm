# Riemann Swarm

Parallel Riemann sum integration in CUDA.  

## What it does

Riemann  warm computes a **definite integral** of a function **f(x)**  
between two bounds **a** and **b**.

## Roadmap  

- **Baseline**: CPU and naive CUDA midpoint Riemann sum for a hard-coded f(x).
- **Benchmarks**:  
  - naive -> shared-memory reduction -> warp shuffle -> CUB, vs. CPU  
  - time and GB/s as N grows.  
- **Accuracy**:  
  - float vs double, Kahan summation;  
  - error vs exact integral as N grows.
- **User-defined**: compile f(x) at runtime with `NVRTC`.
- **Dimensions**: Beyond 1D to 2D/3D integrals and adaptive step sizes.

## Study

- [optimizing-math](https://siboehm.com/articles/22/CUDA-MMM)  
- [approximating-areas](https://openstax.org/books/calculus-volume-1/pages/5-1-approximating-areas)
- [cuda-guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)
- [warp-primitives](https://developer.nvidia.com/blog/using-cuda-warp-level-primitives/)
- [driver-vs-runtime](https://docs.nvidia.com/cuda/cuda-runtime-api/driver-vs-runtime-api.html)
