The Conjugate Gradient is an iterative/direct method to solve a linear system of equations. In our case, as often, the matrix is sparse (only a few elements per line are non-zero). 
Since we perform many operations on vectors and matrices on device without the need to copy back, we want data to stay on device for the entire algorithm lifetime. 

This sample therefore demonstrates usage of `FloatResidentArray` and `IntResidentArray`, which are designed exactly in that purpose. We also demonstrate usage of handwritten library for reduction.


## Resident arrays:
Memory has to stay on device with no host refresh. To do that, we use `IntResidentArray` and `FloatResidentArray`. 
We then move manually data to device before first iteration, and copy back after the last one with such code:

```C#
public static void ConjugateGradient(FloatResidentArray X, SparseMatrix A, FloatResidentArray B, int maxiter, float eps)
        {
           // copy input data to device
            A.RefreshDevice();
            X.RefreshDevice();
            B.RefreshDevice();

            // perform CG iterations

            // copy solution back to host
            X.RefreshHost();
        }
```

## Handwritten native library wrapping
To perform scalar product, we wrote a simple CUDA library based on <a href="https://nvlabs.github.io/cub/" target="_blank">CUB</a>. 
This library is stored in a separate native project (hybridizer_cuda_reductions), and exposes a few entry points, such as: 

```C++
extern "C" float ScalarProd_float(float* x, float* y, int N);
extern "C" double ReduceAdd_double(double* x, int N);
```

This symbols are later called from C# using P/Invoke:

```C#
        public static float ScalarProd(FloatResidentArray X, FloatResidentArray Y, int N)
        {
            return inner_scalar_prod((float*) X.DevicePointer, (float*) Y.DevicePointer, N);
            //return ParallelEnumerable.Range(0, N).Sum(i => X[i] * Y[i]);
        }

        [DllImport("hybridizer_cuda_reduction.dll", CallingConvention = CallingConvention.Cdecl, EntryPoint = "ScalarProd_float")]
        public extern static float inner_scalar_prod(float* X, float* Y, int N);
```
_It is possible to implement within C# the reduction and make use of CUB using IntrinsicFunction attributes, but using CUB is not supported in Hybridizer Essentials as of today._

## Main algorithm 

Given those elements, the conjugate gradient can be written:

```C#
        public static void ConjugateGradient(FloatResidentArray X, SparseMatrix A, FloatResidentArray B, int maxiter, float eps)
        {
            int N = (int) B.Count;
            FloatResidentArray R = new FloatResidentArray(N);
            FloatResidentArray P = new FloatResidentArray(N);
            FloatResidentArray AP = new FloatResidentArray(N);
            A.RefreshDevice();
            X.RefreshDevice();
            B.RefreshDevice();

            wrapper.Fmsub(R, B, A, X, N);                       // R = B - A*X
            wrapper.Copy(P, R, N); 
            int k = 0;
            while(k < maxiter)
            {
                wrapper.Multiply(AP, A, P, N);                  // AP = A*P
                float r = ScalarProd(R, R, N);                  // save <R|R>
                float alpha = r / ScalarProd(P, AP, N);         // alpha = <R|R> / <P|AP>
                wrapper.Saxpy(X, X, alpha, P, N);               // X = X - alpha*P
                wrapper.Saxpy(R, R, -alpha, AP, N);             // RR = R-alpha*AP
                float rr = ScalarProd(R, R, N);
                if(rr < eps*eps)
                {
                    break;
                }

                float beta = rr / r;
                wrapper.Saxpy(P, R, beta, P, N);                // P = R + beta*P
                ++k;
            }

            X.RefreshHost();
        }
```


<table ><tr><td width="230px">[[Sparse Matrix]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[BlackScholes]]</td></tr></table>