The Newton fractal is a boundary set in the complex plane which is characterized by Newton's method applied to a fixed polynomial or transcendental function. We iterate this until we find a result or until we reach the "maxiter" : Z<sub>n+1</sub> = (2 Z<sub>n</sub><sup>3</sup> + 1) / 3 Z<sub>n</sub><sup>2<sup>

To begin, we compute the Newton Fractal on a grid who got to [-1.5, 1.5] in the x-axis and [-1.5, 1.5] in the y-axis, we use some constant to compute this easier.

```C#
  const int maxiter = 1024; //nb max of iteration 
  const int N = 2048; // nb pixel of a image side
  const float fromX = -1.5f; // translation of the X coordinate to correspond to the grid
  const float fromY = -1.5f; // translation of the Y coordinate to correspond to the grid
  const float size = 3.0f; // size of axes.
  const float h = size / (float)N; // multiplicative constant to set a pixel on the grid
  const float tol = 0.0000001f; //tolerance between the result and the exact value
```
We also create a static wrapper object to use it in every function without passing it through the parameters.

```C#
  private static dynamic wrapper;
```

```C#
public static void ComputeImage(int2[] results, bool accelerate = true)
        {
            if (accelerate)
            {
                wrapper.Run(results, 0, N);
            }
            else
            {
                Parallel.For(0, N, (line) =>
                {
                    Run(results, line, line + 1);
                });
            }
}
```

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

```C#
  IterCount
```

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

**The result is the following (darker the color is, faster it converge) :**  
<img alt="newton fractal" src ="https://img4.hostingpics.net/pics/274810newton.png" align="middle">

<p> </p>  

<table ><tr><td width="230px">[[Sobel]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Naive Matrix]]</td></tr></table>