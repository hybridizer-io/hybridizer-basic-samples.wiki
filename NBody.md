# NBody

Gravitational N-body simulation with an OpenTK live render. Each body interacts with every other — O(N²) per timestep — which is exactly the workload GPUs were built for.

Source: [src/3.Maths/NBody/](https://github.com/hybridizer-io/hybridizer-basic-samples/tree/master/src/3.Maths/NBody)

Layout:
- `BodyInitializer.cs` — seeds positions / velocities (galaxy / two-cluster presets).
- `Solver.cs` — the integration kernels: a two-pass `ComputeForces` + `Integrate` step, run every frame.
- `RenderingWindow.cs` — OpenTK `GameWindow` driving the camera and dispatching the simulation tick.
- `Program.cs` — minimal entry point: `new RenderingWindow().Run()`.

Key Hybridizer patterns visible in `Solver.cs`:
- All body state lives in `FloatResidentArray`s, never round-trips through host memory between frames.
- Shared memory tiling: each block cooperatively loads a tile of N source bodies into shared memory and re-uses it across all of the block's destination bodies. Cuts global-memory traffic from O(N²) to O(N²/BLOCK_DIM).

Run interactively to see the camera and parameter HUD. The simulation runs as long as the window is open.
