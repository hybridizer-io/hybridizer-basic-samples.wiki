# Reduction

Block-level sum reduction using shared memory, `__syncthreads`, and a final `atomicAdd` to combine block results.

Source: [src/1.Simple/Reduction/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/1.Simple/Reduction/Program.cs) and [interlocked.builtins](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/1.Simple/Reduction/interlocked.builtins).

```csharp
[EntryPoint]
public static void ReduceAdd(int N, [In] int[] a, [Out] int[] result)
{
    var cache = new SharedMemoryAllocator<int>().allocate(blockDim.x);
    int tid = threadIdx.x + blockDim.x * blockIdx.x;
    int cacheIndex = threadIdx.x;

    int tmp = 0;
    while (tid < N) { tmp += a[tid]; tid += blockDim.x * gridDim.x; }
    cache[cacheIndex] = tmp;

    CUDAIntrinsics.__syncthreads();

    int i = blockDim.x / 2;
    while (i != 0)
    {
        if (cacheIndex < i) cache[cacheIndex] += cache[cacheIndex + i];
        CUDAIntrinsics.__syncthreads();
        i >>= 1;
    }

    if (cacheIndex == 0) Interlocked.Add(ref result[0], cache[0]);
}
```

Key bits:
- `SharedMemoryAllocator<int>().allocate(blockDim.x)` produces a dynamically-sized shared-memory buffer; the launch must reserve matching bytes via `SetDistrib(..., bytesShmem)`.
- `CUDAIntrinsics.__syncthreads()` is the C# mirror of `__syncthreads()`.
- `Interlocked.Add` on a managed `ref` is mapped to `atomicAdd` via `interlocked.builtins`.

Tree reduction inside the block, atomics only across blocks. See [[GenericReduction]], [[InterfacesReduction]], [[LambdaReduction]] for variations on the operator.
