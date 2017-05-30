This project is a matrix multiplication with a vector using sparse matrices and the cuSPARSE library. The cuSPARSE library contains some basic linear algebra subroutines to compute sparse matrices.  
You'll need to include the using directive `using Hybridizer.Runtime.CUDAImports.cusparse;` to be able to use cuSPARSE.

But before begin to compute with cuSPARSE you'll need to allow to compute with unsafe code and change the program class which contains the main function with unsafe : `unsafe class Program`.

```C#
  const int rowsCount = 20000000;
  SparseMatrix a = SparseMatrix.Laplacian_1D(rowsCount);
            
  float[] x = VectorReader.GetSplatVector(a.rows.Length - 1, 1.0F);
  float[] b = new float[x.Length];
               
  float alpha = 1.0f;
  float beta = 0.0f;
```

```C#
  cusparseHandle_t handle;
  CUBSPARSE_64_80.cusparseCreate(out handle);

  cusparseOperation_t transA = cusparseOperation_t.CUSPARSE_OPERATION_NON_TRANSPOSE;

  cusparseMatDescr_t descrA;
  CUBSPARSE_64_80.cusparseCreateMatDescr(out descrA);
  CUBSPARSE_64_80.cusparseSetMatType(descrA, cusparseMatrixType_t.CUSPARSE_MATRIX_TYPE_GENERAL);
  CUBSPARSE_64_80.cusparseSetMatIndexBase(descrA , cusparseIndexBase_t.CUSPARSE_INDEX_BASE_ZERO);
```


S = simple (float)  
csr = compressed sparse row  
mv = matrix by vector  

<p> </p>  

<table ><tr><td width="230px"><a href="https://github.com/altimesh/hybridizer-basic-samples/wiki/BlackScholesFloat4">BlackScholes with float4</a></td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Libraries]]</td></tr></table>