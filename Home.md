<img src="https://hybridizer.io/images/logo.svg" alt="Hybridizer Logo" align="middle"/>

<br/><br/>

**Hybridizer** is a productivity tool for developers who want to enable GPU accelerators for their .NET workloads. Starting from plain C# code decorated with metadata, it generates device code for NVIDIA GPUs.

This wiki walks through the samples in the repo. Each page explains the concept the sample demonstrates and points at the source.

## Getting started
- **[[Setup]]** — installing the dotnet tool, the CUDA toolkit, and building your first sample.
- **[[Troubleshooting]]** — common build / runtime errors and how to recover.

## Samples

### 1. Simple
The basic vocabulary: `[EntryPoint]`, `[Kernel]`, `Parallel.For`, parameter attributes, custom builtins.
- [[Hello World]] — adding two vectors, the canonical introduction.
- [[InOut]] — `[In]` / `[Out]` parameter attributes to skip unnecessary marshalling.
- [[Mandelbrot]] — 2D grid distribution.
- [[Printf]] — `Console.Out.Write` in a kernel.
- [[Builtin]] — mapping a .NET method (`Interlocked.Add`) to a CUDA intrinsic (`atomicAdd`) via a builtin file.
- [[Intrinsics]] — `half2` packed half-precision arithmetic via `[HybridArithmeticFunction]`.
- [[Malloc]] — thread-local stack allocation.
- [[Recursion]] — recursive device functions.
- [[Reduction]] — shared memory + `__syncthreads` + atomic add reduction.

### 2. Imaging
- [[Sobel Filter]] — 1D linear pixel buffer.
- [[Sobel 2D]] — `byte[,]` 2D arrays.

### 3. Maths
- [[Naive Matrix]] — straightforward matmul.
- [[Shared Matrix]] — tiled matmul using shared memory.
- [[Sparse Matrix]] — sparse matrix–vector product from `.mtx` files.
- [[Conjugate Gradient]] — iterative linear solver staying GPU-resident.
- [[Newton Fractal]] — Newton's method in the complex plane.
- [[Mandelbulb]] — 3D fractal rendering.
- [[NBody]] — gravitational N-body simulation.
- [[Monte Carlo Heat Equation]] — stochastic PDE solver.

### 4. Finance
- [[BlackScholes]] — European option pricing.
- [BlackScholes with float4](BlackScholesFloat4) — wide-load vectorized version.
- [[StrategyBacktest]] — Monte-Carlo strategy backtest.

### 5. CUDA Runtime
- [[ConstantMemory]] — `__constant__`-mapped read-only buffer.
- [[Streams]] — CUDA streams for overlapping work.

### 6. Advanced
- [[GenericFunctions]] — generic device functions.
- [[GenericMemoryAccess]] — generic memory access patterns.
- [[GenericReduction]] — type-generic reduction.
- [[InterfacesReduction]] — reduction parameterized by an interface.
- [[LambdaReduction]] — reduction with a lambda accumulator.
- [[SimpleMetadataDecorator]] — driving codegen with attributes.

### 7. AI
- [[Tiny-LLaMA]] — pure-C# LLaMA inference engine; same kernels on CPU and GPU, CUDA-Graphs fast path for greedy decoding.

### Shared
- [[Utils]] — utility classes (`NaiveMatrix`, `VectorOperation`, `VectorReader`, random-float extensions).
