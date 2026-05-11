# Hello World

Vector addition — the simplest demonstration of Hybridizer. A `[EntryPoint]`-annotated method gets transpiled to a CUDA kernel; `Parallel.For` becomes a CUDA grid loop.

Source: [src/1.Simple/HelloWorld/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/1.Simple/HelloWorld/Program.cs)

```csharp
[EntryPoint]
public static void Run(int N, double[] a, [In] double[] b)
{
    Parallel.For(0, N, i => { a[i] += b[i]; });
}
```

`[In]` on `b` tells the marshaller the array is read-only, so it doesn't copy back after the kernel finishes. See [[InOut]] for the full attribute story.

Invoking the kernel:

```csharp
cuda.GetDeviceProperties(out cudaDeviceProp prop, 0);
HybRunner runner = SatelliteLoader.Load().SetDistrib(prop.multiProcessorCount * 16, 128);
dynamic wrapped = runner.Wrap(new Program());

wrapped.Run(N, acuda, b);
cuda.ERROR_CHECK(cuda.DeviceSynchronize());
```

- `SatelliteLoader.Load()` finds the generated `<ProjectName>_CUDA.dll` next to your assembly (no hard-coded filename).
- `SetDistrib(grid, block)` configures the launch.
- `runner.Wrap(...)` returns a `dynamic` proxy: method calls on it dispatch to the CUDA-side compiled kernel of the same name.

The same `Run` method, called on the .NET side without the wrapper, runs on the CPU — handy for verification.
