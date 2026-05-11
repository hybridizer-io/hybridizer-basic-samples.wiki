# Generic Memory Access

Replace virtual-method dispatch (which would require device function pointers) with **generic specialization** via `[HybridRegisterTemplate(Specialize = typeof(...))]`. Each registered specialization compiles into its own PTX entry point, so dispatch happens at codegen time — no indirect calls at runtime.

Source: [src/6.Advanced/GenericMemoryAccess/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/6.Advanced/GenericMemoryAccess/Program.cs)

```csharp
[HybridRegisterTemplate(Specialize = typeof(MatrixOperations<Matrix>))]
[HybridRegisterTemplate(Specialize = typeof(MatrixOperations<Transposed>))]
public class MatrixOperations<TMatrix> where TMatrix : IMatrix
{
    TMatrix _matrix;
    public MatrixOperations(TMatrix m) => _matrix = m;

    [Kernel]
    public void IncrementSupDiag()
    {
        for (int i = threadIdx.x + blockIdx.x * blockDim.x + 1; i < _matrix.size; i += blockDim.x * gridDim.x)
            _matrix[i, i - 1] += 1.0;
    }
}
```

`Matrix` and `Transposed` are two `struct` implementations of `IMatrix` with different indexing (row-major vs. column-major). The single `[Kernel] IncrementSupDiag` body is reused; codegen emits two specialized PTX functions, one per registered type.

Why not virtual interfaces directly? CUDA does support virtual calls, but they imply a per-call indirect branch through a vtable, which kills warp coherence. Generic specialization gives you the same expressive power with zero runtime overhead — and is the recommended idiom for any "switch on type" pattern in hybridizer code.

See [[InterfacesReduction]] for the same idea with reduction operators.
