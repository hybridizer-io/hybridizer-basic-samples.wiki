This example demonstrates usage of third party library (cusparse). 

This project is a sparse matrix multiplication. Instead of writing the code by ourselves in C#, we call an external entry point in cuSparse. 

CuSparse code is unsafe, so build options must allow unsafe code, and program must be marked as unsafe : `unsafe class Program`.

## Main code

### Initialization
```C#
  const int rowsCount = 20000000;
  SparseMatrix a = SparseMatrix.Laplacian_1D(rowsCount);
            
  float[] x = VectorReader.GetSplatVector(a.rows.Length - 1, 1.0F);
  float[] b = new float[x.Length];
               
  float alpha = 1.0f;
  float beta = 0.0f;
```

### cuSparse creation
To use a cuSPARSE function it's needed to initialize the cuSPARSE library with a cusparseHandle_t and the function `cusparseCreate`. We then initialize a cusparseOperation_t, as we'd have done in C++: 

```C#
  cusparseHandle_t handle;
  CUBSPARSE_64_80.cusparseCreate(out handle);

  cusparseOperation_t transA = cusparseOperation_t.CUSPARSE_OPERATION_NON_TRANSPOSE;
```

### Matrix initialization
After we need to describe the shape and properties of the matrix it's why we use a cusparseMatDescr_t and we use many function to update the matrix description.

```C#
  cusparseMatDescr_t descrA;
  CUBSPARSE_64_80.cusparseCreateMatDescr(out descrA);
  CUBSPARSE_64_80.cusparseSetMatType(descrA, cusparseMatrixType_t.CUSPARSE_MATRIX_TYPE_GENERAL);
  CUBSPARSE_64_80.cusparseSetMatIndexBase(descrA , cusparseIndexBase_t.CUSPARSE_INDEX_BASE_ZERO);
```

### Multiplication.
We use the function `cusparseScsrmv` with P/Invoke: 
```C#
[DllImport("cusparse64_80.dll", EntryPoint = "cusparseScsrmv", CallingConvention = CallingConvention.Cdecl)]
public static extern unsafe cusparseStatus_t cusparseScsrmv(cusparseHandle_t handle,
                                              cusparseOperation_t transA,
                                              int m,
                                              int n,
                                              int nnz,
                                              float* alpha,
                                              cusparseMatDescr_t descrA,
                                              [MarshalAs(UnmanagedType.CustomMarshaler, MarshalTypeRef = typeof(CudaMarshaler))] float[] csrValA,
                                              [MarshalAs(UnmanagedType.CustomMarshaler, MarshalTypeRef = typeof(CudaMarshaler))] int[] csrRowPtrA,
                                              [MarshalAs(UnmanagedType.CustomMarshaler, MarshalTypeRef = typeof(CudaMarshaler))] int[] csrColIndA,
                                              [MarshalAs(UnmanagedType.CustomMarshaler, MarshalTypeRef = typeof(CudaMarshaler))] float[] x,
                                              float* beta,
                                              [MarshalAs(UnmanagedType.CustomMarshaler, MarshalTypeRef = typeof(CudaMarshaler))] float[] b);
```

Data is marshalled with a custom marshaller (which will automatically copy data to device). 

<p> </p>  

<table ><tr><td width="230px"><a href="https://github.com/altimesh/hybridizer-basic-samples/wiki/BlackScholesFloat4">BlackScholes with float4</a></td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right"></td></tr></table>