This project is used to multiply two matrix each other. We use the [Naive Matrix Class](https://github.com/altimesh/hybridizer-basic-samples/wiki/Utils#naive-matrix-class) to materialize a matrix.  

Above all, the concept is the same than the previous one, like the newton fractal, just what we do is different.

Firstly, we create use the args parameter to initialize the size of the matrices and the width of the first matrix must be the same than the height of the second one.

```C#
  if (args.Length == 0)
  {
      args = new string[] { "1024", "1024", "1024", "1024" };
  }

  int heightA = Convert.ToInt32(args[0]);
  int widthA = Convert.ToInt32(args[1]);
  int heightB = Convert.ToInt32(args[2]);
  int widthB = Convert.ToInt32(args[3]);
  if (widthA != heightB)
  {
      throw new ArgumentException("invalid data -- incompatible matrices");
  }
```

Then, we can create the four matrices with the adequate height and width and fill the two first one.

```C#
  NaiveMatrix matrixA = new NaiveMatrix(widthA, heightA);
  NaiveMatrix matrixB = new NaiveMatrix(widthB, heightB);

  NaiveMatrix res_net = new NaiveMatrix(widthB, heightA);
  NaiveMatrix res_cuda = new NaiveMatrix(widthB, heightA);

  matrixA.FillMatrix();
  matrixB.FillMatrix();
``` 

Now, we create the Hybrunner ans the wrapper object.

```C#
  HybRunner runner = HybRunner.Cuda("NaiveMatrix_CUDA.dll").SetDistrib(4, 5, 8, 32, 32, 0);
  dynamic wrapper = runner.Wrap(new Program());
```

And we run the multiplication on the device and on the host.

```C#
  for (int i = 0; i < redo; ++i)
  {
      wrapper.ComputeRowsOfProduct(res_cuda, matrixA, matrixB, 0, res_cuda.Height);
  }

  for (int i = 0; i < redo; ++i)
  {
      Parallel.For(0, res_net.Height, (line) =>
      {
          ComputeRowsOfProduct(res_net, matrixA, matrixB, line, line + 1);
      });
  }
```

The `ComputeRowsOfCompute` function do the multiplication between two matrices and stock the result in other matrix. This is the functino with the EntryPoint attribute.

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
Finally, the two matrix should have the same numbers, then if it's not the case, it display error otherwise it displays done.

```C#
  if (!res_net.Equals(res_cuda))
      Console.Out.WriteLine("ERROR !");

  Console.Out.WriteLine("DONE");
```

<p> </p>  

<table ><tr><td width="230px">[[Newton Fractal]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Shared Matrix]]</td></tr></table>