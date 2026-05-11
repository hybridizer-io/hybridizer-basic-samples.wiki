# Monte Carlo Heat Equation

Solves the steady-state heat equation on a 2D domain by random walk: launch many walkers from each pixel, terminate them when they hit a boundary, and average the boundary values they reach. The expected value is the harmonic extension of the boundary condition — i.e. the solution to ∇²u = 0 inside the domain.

Source: [src/3.Maths/MonteCarloHeatEquation/](https://github.com/hybridizer-io/hybridizer-basic-samples/tree/master/src/3.Maths/MonteCarloHeatEquation)

Generic problem definition:

```csharp
var problem = new SquareProblem<SimpleWalker, SimpleBoundaryCondition>(N, iterCount);
// or:
// var problem = new TetrisProblem<SimpleWalker, TetrisBoundaryCondition>(N, iterCount);

HybRunner runner = SatelliteLoader.Load().SetDistrib(16 * prop.multiProcessorCount, 128);
var solver = new MonteCarloHeatSolver(problem);
dynamic wrapped = runner.Wrap(solver);
wrapped.Solve();
problem.RefreshHost();
problem.SaveImage("result.png", GetColor);
```

What's interesting:
- The shape of the domain and the boundary condition are **C# generic type parameters**. Hybridizer specializes the kernel per `TWalker, TBC` combination via `[HybridRegisterTemplate]`, so each variant compiles into its own PTX entry point. See [[GenericMemoryAccess]] for the same registration pattern in a simpler context.
- Random number generation inside the kernel uses cuRAND-equivalent intrinsics.
- Output is an RGB temperature map (`result.png`).

Tune `N` and `iterCount` in `Program.cs` based on your GPU.
