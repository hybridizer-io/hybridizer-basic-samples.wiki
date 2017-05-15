The Newton fractal is a boundary set in the complex plane which is characterized by Newton's method applied to a fixed polynomial or transcendental function. We iterate this until we find a result or until we reach the "maxiter" : Z<sub>n+1</sub> = (2 Z<sub>n</sub><sup>3</sup> + 1) / 3 Z<sub>n</sub><sup>2<sup>  

To begin, we compute the Newton Fractal on a grid that go to [-1.5, 1.5] in the x-axis and [-1.5, 1.5] in the y-axis, we use some constant to compute this easier.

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

In this example we use a 1D int2 vector to compute the image, thanks to int2 we can save the result we find and the number of iteration.

```C#
  int2[] result_net = new int2[N * N];
  int2[] result_cuda = new int2[N * N];
```

Like the previous examples, we will run the host code and the device code, then we need to create and initialize the hybrunner and the wrapper object but the SetDistrib() function is different,  
now the first parameter is the number of block on the x-axis,  
the second is the number of block on the y-axis,  
the third is the number of thread per block on the x-axis,  
the fourth is the number of thread per block on the y-axis,  
the fifth is the number of thread per block on the z-axis  
and the last is the size of the shared memory we need to allocate.

```C#
  HybRunner runner = HybRunner.Cuda("Newton_CUDA.dll").SetDistrib(4, 5, 8, 128, 1, 0);
  wrapper = runner.Wrap(new Program());
```
This function is used to choose if we want to run the code on the device or on the host, thanks to the boolean "accelerate".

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

The `Run` function use a double look which the first uses the x index for the thread, block and grid, whereas the second uses the y index. it's why we set some values on the `SetDistrib` function previously. Now we compute the Itercount function for each element in the array (each pixel then).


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
The `Itercount` function is used to compute the polynomial with the pixel coordonate, then we can find the root of the pixel and the number of iteration we need to find this. We call the `Rootfind` function after each compute of the polynomial.


the `RootFind` function will return which root we find with the compute but if we don't find a root it return 0. The polynomial we use have only three final root.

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

Now it's new, it's the first time we see it, the IntrinsicFunction("MethodName") argument is used for integrate existing device function. When we want to do a specific function that not exist, it's needed to use this argument. Below we use this on Math.abs and Math.sqrt to use fabsf and sqrtf on the device.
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