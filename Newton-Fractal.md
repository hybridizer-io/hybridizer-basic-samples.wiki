The Newton fractal is a boundary set in the complex plane which is characterized by Newton's method applied to a fixed polynomial function. 
In this example, we apply this method to find cubic roots of unity. Surprisingly, we observe that convergence regions are not connected. Starting from two close points in the complex plane can lead to very different results. 

This example illustrates usage of reference arguments `ref` keyword, vector types like `int2`, and usage of intrinsic functions. 

We iterate the following sequence until we find a result or until we reach an iteration threshold "maxiter" : Z<sub>n+1</sub> = (2 Z<sub>n</sub><sup>3</sup> + 1) / 3 Z<sub>n</sub><sup>2<sup>  

We compute the Newton Fractal on the [-1.5, 1.5]x[-1.5, 1.5] square. As for [[Mandelbrot]], application parameters are saved in constants:

```C#
  const int maxiter = 1024; // iteration upperbound
  const int N = 2048; // pixel count
  const float fromX = -1.5f; // x lower bound
  const float fromY = -1.5f; // y lower bound
  const float size = 3.0f;
  const float h = size / (float)N; // grid element size
  const float tol = 0.0000001f; //tolerance between the result and the exact value
```

In this example we use a 1D int2 vector to compute the image. In the first component we store the root identifier, and the required amount of iterations in the second component. 

As for [[Mandelbrot]] and [[Sobel Filter]], we distribute work on a 2D grid:

```C#
        [EntryPoint("run")]
        public static void Run(int2[] results, int lineFrom, int lineTo)
        {
            for (int i = lineFrom + threadIdx.y + blockIdx.y * blockDim.y; i < lineTo; i += blockDim.y * gridDim.y)
            {
                for (int j = threadIdx.x + blockIdx.x * blockDim.x; j < N; j += blockDim.x * gridDim.x)
                 {
                    float x = fromX + i * h;
                    float y = fromY + j * h;
                    IterCount(ref results[i * N + j], x, y);
                }
            }
        }
```

The `Itercount` is the implementation of Newton descent method starting from `(cx, cy)`. Polynomial extension have been done by hand, and some constants have been saved in registers. 


The `RootFind` function will return which root we found if any, and zero otherwise:

```C#
        [Kernel]
        public static int RootFind(float x, float y)
        {
            if(fabsf(x - 1.0f) < tol && fabsf(y) < tol)
            {
                return 1;
            }
            else if (fabsf(x + 0.5f) < tol && fabsf(y - sqrtRoot) < tol)
            {
                return 2;
            }
            else if (fabsf(x + 0.5f) < tol && fabsf(y + sqrtRoot) < tol)
            {
                return 3;
            }

            return 0;
        }
```

Since we perform computations in Single precision and .Net framework only exposes mathematical functions in double precision, we make use of `IntrinsicFunction` attribute:
```C#
  [MethodImpl(MethodImplOptions.AggressiveInlining), IntrinsicFunction("fabsf")]
  private static float fabsf(float a)
  {
      return (float)Math.Abs(a);
  }

  [MethodImpl(MethodImplOptions.AggressiveInlining), IntrinsicFunction("sqrtf")]
  private static float sqrtf(float a)
  {
      return (float)Math.Sqrt(a);
  }
```
Decorated this way, any C# call to `fabsf` will generate a call to <a href="http://en.cppreference.com/w/c/numeric/math/fabs" target="_blank">C99 fabsf function</a>.


**The result is the following (the darker the color is, the faster it converges) :**  
<img alt="newton fractal" src ="https://img4.hostingpics.net/pics/274810newton.png" align="middle">

<p> </p>  

<table ><tr><td width="230px">[[Sobel Filter]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Naive Matrix]]</td></tr></table>