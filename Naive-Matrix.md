We implement here the matrix multiplication algorithm. As all such projects, it performs badly compared to vendors library such as <a href="https://developer.nvidia.com/cublas" target="_blank">cublas</a>. We use the [Naive Matrix Class](https://github.com/altimesh/hybridizer-basic-samples/wiki/Utils#naive-matrix-class) to materialize a matrix.  

The implementation is naive, and no optimization effort is done:
```C#
  [EntryPoint]
  public static void ComputeRowsOfProduct(NaiveMatrix resultMatrix, NaiveMatrix matrixA, NaiveMatrix matrixB, int lineFrom, int lineTo)
  {
      int commonSize = matrixA.Width;
      int bWidth = matrixB.Width;
      for (int i = lineFrom + threadIdx.y + blockIdx.y * blockDim.y; i < lineTo; i += blockDim.y * gridDim.y)
      {
          for (int j = threadIdx.x + blockIdx.x * blockDim.x; j < bWidth; j += blockDim.x * gridDim.x)
          {
              resultMatrix[i * bWidth + j] = 0.0f;
                    
              for (int k = 0; k < commonSize; ++k)
              {
                  resultMatrix[i * bWidth + j] += (matrixA[i * commonSize + k] * matrixB[k * bWidth + j]);
              }
          }
      }
  }
```

Purpose of this example is to serve as base example for [[Shared-Matrix]] example, which demonstrates usage of shared memory from C#. 


<p> </p>  

<table ><tr><td width="230px">[[Newton Fractal]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Shared Matrix]]</td></tr></table>