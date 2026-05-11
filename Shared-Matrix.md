# Shared Matrix

[[Naive Matrix]] reworked to use shared memory tiles + `__syncthreads`. Demonstrates `SharedMemoryAllocator<T>` and the canonical CUDA tiled-GEMM pattern.

Source: [src/3.Maths/SharedMatrix/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/3.Maths/SharedMatrix/Program.cs)

```csharp
SharedMemoryAllocator<float> allocator = new SharedMemoryAllocator<float>();
float[] cacheA = allocator.allocate(blockDim.y * blockDim.x);
float[] cacheB = allocator.allocate(blockDim.y * blockDim.x);

for (int by = blockIdx.y; by < size / blockDim.y; by += gridDim.y)
for (int bx = blockIdx.x; bx < size / blockDim.x; bx += gridDim.x)
{
    int tx = threadIdx.x, ty = threadIdx.y;
    int i = by * blockDim.y + ty;
    int j = bx * blockDim.x + tx;
    if (i >= size || j >= size) return;

    float Pvalue = 0;
    for (int t = 0; t < size / blockDim.x; ++t)
    {
        cacheA[ty * blockDim.y + tx] = A[i * size + (t * blockDim.x + tx)];
        cacheB[ty * blockDim.y + tx] = B[(t * blockDim.x + ty) * size + j];
        CUDAIntrinsics.__syncthreads();

        for (int k = 0; k < blockDim.x; ++k)
            Pvalue += cacheA[ty * blockDim.x + k] * cacheB[k * blockDim.x + tx];
        CUDAIntrinsics.__syncthreads();
    }
    result[i * size + j] = Pvalue;
}
```

The host configures dynamic shared memory size via the last argument of `SetDistrib(...)`. Each tile is reused `blockDim.x` times, dramatically cutting global memory traffic versus [[Naive Matrix]].
