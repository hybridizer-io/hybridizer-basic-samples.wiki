# Constant Memory

Mark a small, read-only buffer as residing in CUDA's `__constant__` memory via `[HybridConstant(Location = ConstantLocation.ConstantMemory)]`. CUDA broadcasts a single 4-byte read across all 32 threads of a warp from constant memory in one cycle when they access the same address — ideal for filter coefficients, stencils, look-up tables.

Source: [src/5.CUDA_runtime/ConstantMemory/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/5.CUDA_runtime/ConstantMemory/Program.cs)

```csharp
[HybridConstant(Location = ConstantLocation.ConstantMemory)]
public static float[] data = [-2.0F, -1.0F, 0.0F, 1.0F, 2.0F];

[EntryPoint]
public static void Run([Out] float[] output, [In] float[] input, int N)
{
    for (int k = 2 + threadIdx.x + blockDim.x * blockIdx.x; k < N - 2; k += blockDim.x * gridDim.x)
    {
        float tmp = 0;
        for (int p = -2; p <= 2; ++p)
            tmp += data[p + 2] * input[k];
        output[k] = tmp;
    }
}
```

Constraints:
- 64 KB total `__constant__` per device. Use only for small, stable read-only data.
- The C# initializer (the array literal) is captured at codegen time. Mutating `data` from .NET at runtime won't propagate.

For per-launch read-only buffers larger than 64 KB, prefer `[In]` parameters (still cached via the L1 / read-only cache on modern GPUs).
