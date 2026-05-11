# Malloc

Thread-local stack allocation inside a kernel. The local array literal here becomes a stack alloc in the generated device code — no heap, no shared memory.

Source: [src/1.Simple/Malloc/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/1.Simple/Malloc/Program.cs)

```csharp
[Kernel]
public static double apply(double[] stencil, double[] src, int i)
{
    double res = 0.0;
    for (int k = -4; k <= 4; ++k)
        res += stencil[k+4] * src[i + k];
    return res;
}

[EntryPoint]
public static void test([Out] double[] dest, [In] double[] src, int N)
{
    double[] stencil = [ -4.0, -3.0, -2.0, -1.0, 0.0, 1.0, 2.0, 3.0, 4.0 ];
    for (int k = 4 + threadIdx.x + blockIdx.x * blockDim.x; k < N - 4; k += blockDim.x * gridDim.x)
        dest[k] = apply(stencil, src, k);
}
```

Per-thread stack lives in CUDA local memory (which is really cached global memory on modern GPUs). For tiny constant buffers like a 9-element stencil that's fine; for anything larger consider `__constant__` (see [[ConstantMemory]]) or shared memory.
