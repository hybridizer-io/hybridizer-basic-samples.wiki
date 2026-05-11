# Sparse Matrix

Sparse matrix–vector multiplication in CSR (Compressed Sparse Row) format. The `SparseMatrix` class lives in [SparseMatrix.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/3.Maths/SparseMatrix/SparseMatrix.cs) and stores:

- `data` — non-zero floats (row-major)
- `indices` — column index per non-zero
- `rows` — offsets into `data`/`indices` (length = rows + 1)

Source: [src/3.Maths/SparseMatrix/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/3.Maths/SparseMatrix/Program.cs).

```csharp
[EntryPoint]
public static void Multiply(float[] res, SparseMatrix m, float[] v, int N)
{
    Parallel.For(0, N, i =>
    {
        uint rowless = m.rows[i];
        uint rowup   = m.rows[i + 1];
        float tmp = 0.0F;
        for (uint j = rowless; j < rowup; ++j)
            tmp += v[m.indices[j]] * m.data[j];
        res[i] = tmp;
    });
}
```

The sample seeds a 10 M-row 1D Laplacian via `SparseMatrix.Laplacian_1D(10_000_000)`. `SparseMatrixReader.cs` can ingest Matrix Market `.mtx` files (general / symmetric / skew-symmetric) — find collections at <http://yifanhu.net/GALLERY/GRAPHS/search.html>.

See [[Conjugate Gradient]] for an iterative solver built on the same SpMV.
