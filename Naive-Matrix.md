# Naive Matrix

Textbook dense matrix–matrix product, no optimization. Useful as a baseline for [[Shared Matrix]] and a sanity check.

Source: [src/3.Maths/NaiveMatrix/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/3.Maths/NaiveMatrix/Program.cs). Uses the `NaiveMatrix` helper from [[Utils]].

```csharp
[EntryPoint]
public static void ComputeRowsOfProduct(NaiveMatrix resultMatrix, NaiveMatrix matrixA, NaiveMatrix matrixB, int lineFrom, int lineTo)
{
    int commonSize = matrixA.Width;
    int bWidth = matrixB.Width;
    for (int i = lineFrom + threadIdx.y + blockIdx.y * blockDim.y; i < lineTo; i += blockDim.y * gridDim.y)
    for (int j = threadIdx.x + blockIdx.x * blockDim.x; j < bWidth; j += blockDim.x * gridDim.x)
    {
        float acc = 0.0f;
        for (int k = 0; k < commonSize; ++k)
            acc += matrixA[i * commonSize + k] * matrixB[k * bWidth + j];
        resultMatrix[i * bWidth + j] = acc;
    }
}
```

CLI takes optional `heightA widthA heightB widthB`; defaults to 512² × 512². Performance is far below cuBLAS — that is the point. See [[Shared Matrix]] for a tiled version using shared memory; in production code call cuBLAS via `Hybridizer.Runtime.CUDAImports`.
