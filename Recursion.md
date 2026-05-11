# Recursion

Recursive device functions. CUDA supports recursion on sm_20+; hybridizer just passes it through.

Source: [src/1.Simple/Recursion/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/1.Simple/Recursion/Program.cs)

```csharp
[Kernel]
public static int Fact(int N)
{
    if (N <= 1) return 1;
    return N * Fact(N - 1);
}

[EntryPoint]
public static void Run(int N, [Out] int[] a, [In] int[] b)
{
    // Parallel.For cannot drive a recursive callee — explicit grid loop.
    for (int i = threadIdx.x + blockDim.x * blockIdx.x; i < N; i += blockDim.x * gridDim.x)
        a[i] = Fact(b[i]);
}
```

Limitations called out by the sample comments:
- Stack allocations (`new StackArray`, `stackalloc`) are forbidden inside a recursive function: each call frame consumes scarce per-thread stack.
- `Parallel.For` cannot wrap a kernel that ends up calling a recursive function — distribute work explicitly with `threadIdx` / `blockIdx`.
