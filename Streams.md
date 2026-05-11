# Streams

CUDA streams from C#. Streams give you concurrent kernel execution and overlapping host↔device transfers — essential for keeping a fast GPU fed.

Source: [src/5.CUDA_runtime/Streams/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/5.CUDA_runtime/Streams/Program.cs)

```csharp
[EntryPoint]
public static void Add(float[] a, [In] float[] b, int start, int stop, int iter)
{
    for (int k = start + threadIdx.x + blockDim.x * blockIdx.x; k < stop; k += blockDim.x * gridDim.x)
    for (int p = 0; p < iter; ++p)
        a[k] += b[k];
}

// host:
int nStreams = 8;
var streams = new cudaStream_t[nStreams];
for (int k = 0; k < nStreams; ++k) cuda.StreamCreate(out streams[k]);

dynamic wrapped = SatelliteLoader.Load().Wrap(new Program());

int chunk = N / nStreams;
for (int s = 0; s < nStreams; ++s)
    wrapped.SetStream(streams[s]).Add(a, b, s * chunk, (s + 1) * chunk, iter);

for (int k = 0; k < nStreams; ++k) cuda.StreamSynchronize(streams[k]);
```

What `.SetStream(stream)` does: returns a fluent proxy on the same dynamic wrapper so the next kernel call is enqueued in that stream rather than the default (stream 0). Calls in different streams can — at the driver's discretion — execute concurrently.

Manual device allocation is also demonstrated (`cuda.Malloc(out IntPtr, bytes)`) for pinned/unpinned interplay with `cudaMemcpyAsync`.
