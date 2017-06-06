This project is a matrix multiplication with a vector using sparse matrices and the cuSPARSE library. The cuSPARSE library contains some basic linear algebra subroutines to compute sparse matrices.  
You'll need to include the using directive `using Hybridizer.Runtime.CUDAImports.cusparse;` to be able to use cuSPARSE.

But before begin to compute with cuSPARSE you'll need to allow to compute with unsafe code and change the program class which contains the main function with unsafe : `unsafe class Program`.

Then we initialize a sparse matrix and two vector.

```C#
  const int rowsCount = 20000000;
  SparseMatrix a = SparseMatrix.Laplacian_1D(rowsCount);
            
  float[] x = VectorReader.GetSplatVector(a.rows.Length - 1, 1.0F);
  float[] b = new float[x.Length];
               
  float alpha = 1.0f;
  float beta = 0.0f;
```
To use a cuSPARSE function you need to initialize the cuSPARSE library with a cusparseHandle_t and the function `cusparseCreate`, afteur we initialize a cusparseOperation_t to operations need to be performed with the sparse matrix. 

```C#
  cusparseHandle_t handle;
  CUBSPARSE_64_80.cusparseCreate(out handle);

  cusparseOperation_t transA = cusparseOperation_t.CUSPARSE_OPERATION_NON_TRANSPOSE;
```

After we need to describe the shape and properties of the matrix it's why we use a cusparseMatDescr_t and we use many function to update the matrix description.

```C#
  cusparseMatDescr_t descrA;
  CUBSPARSE_64_80.cusparseCreateMatDescr(out descrA);
  CUBSPARSE_64_80.cusparseSetMatType(descrA, cusparseMatrixType_t.CUSPARSE_MATRIX_TYPE_GENERAL);
  CUBSPARSE_64_80.cusparseSetMatIndexBase(descrA , cusparseIndexBase_t.CUSPARSE_INDEX_BASE_ZERO);

  Multiply(handle, transA, a.rows.Length -1, x.Length,a.data.Length,alpha, descrA, a.data,a.rows,a.indices,x,beta,b);
```
we use the cuSPARSE function `cusparseScsrmv` the following is why we use this function.  
S = simple (float)  
csr = compressed sparse row  
mv = matrix by vector  

With the DllImport attribute you specify in which dll the function is located, the name of the function and how we call this.  
This function take some arrays in parameters, in the device code, the arrays are pointer it's why we use MarshalAs attribute on these parameters, then you select the unmanaged type and the type of marshaler, here it's a custom type and it's a cuda marshaler.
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



<p> </p>  

<table ><tr><td width="230px"><a href="https://github.com/altimesh/hybridizer-basic-samples/wiki/BlackScholesFloat4">BlackScholes with float4</a></td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Libraries]]</td></tr></table>