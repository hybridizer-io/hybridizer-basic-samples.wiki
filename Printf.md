# Printf

`Console.Out.Write` from inside a kernel is rewritten to CUDA's device-side `printf`.

Source: [src/1.Simple/Printf/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/1.Simple/Printf/Program.cs)

```csharp
[EntryPoint]
public static void Run(int N, [In] int[] a)
{
    for (int i = threadIdx.x + blockDim.x * blockIdx.x; i < N; i += blockDim.x * gridDim.x)
        Console.Out.Write("hello from thread = {0} in block = {1} a[i] = {2}\n",
                          threadIdx.x, blockIdx.x, a[i]);
}
```

`cuda.DeviceSynchronize()` is required after the launch to flush the device-side stdout. Output is interleaved across blocks/threads in non-deterministic order — CUDA makes no ordering guarantee on `printf`.

Useful for one-off debugging; for any serious instrumentation prefer Nsight Compute / Nsight Systems.
