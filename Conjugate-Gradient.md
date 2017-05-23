**This project isn't hibridized now then it work only on host.**

This project is the conjugate gradient method and it use a sparse matrix class to materialize a matrix.
In this sample we test on a laplacian matrix with a size of 5, thanks to that we can test the result with a hand-wirtting compute.

```C#
  int size = 5;
  SparseMatrix A = SparseMatrix.Laplacian_1D(size);
  float[] B = VectorReader.GetRandomVector(size);
  int maxiter = 10;
  float eps = 1.0e-09f;
  float[] X = new float[size];
  Random rand = new Random(2);
  for (int i = 0; i < B.Length; ++i)
  {
      B[i] = 1.0f;
  }

  ConjugateGradient(X, A, B, maxiter, eps);
  for(int i = 0; i < X.Length; ++i)
  {
      Console.WriteLine(X[i]);
  }
```
`ConjugateGradient` is an iterative function which try to find a numerical solution of particular system of linear equation.



<p> </p>  

<table ><tr><td width="230px">[[Sparse Matrix]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[BlackScholes]]</td></tr></table>