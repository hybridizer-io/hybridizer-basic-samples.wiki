**The Mandelbrot set** is a set of complex numbers for which the function f(z) = z<sup>2</sup> + c does not diverge when iterated from z = 0.

To begin, we compute the mandelbrot on a grid who got to [-2.0, 2.0] in the x-absis and [-2.0, 2.0] in the y-absis, we use some constant to compute this easier.
```C#
  const int maxiter = 256; //nb max of iteration 
  const int N = 1024; // nb pixel of a image side
  const float fromX = -2.0f; // translation of the X coordinate to correspond to the grid
  const float fromY = -2.0f; // translation of the Y coordinate to correspond to the grid
  const float size = 4.0f; // size of axes.
  const float h = size / (float)N; // multiplicative constant to set a pixel on the grid
```
In the main function, we create two 1D vector who represents the image, one for cuda and one for C#, 

```C#
  int[] light_net = new int[N * N];
  int[] light_cuda = new int[N * N];
```


we create a static wrapper object to use it in every function without pass it throught the parameters

```C#
  private static dynamic wrapper;
```

This function is used to choose if we want to run the code on the device or on the host, thanks to the boolean "accelerate".

```C#
  public static void ComputeImage(int[] light, bool accelerate = true)
  {
      if (accelerate)
      {
          wrapper.Run(light, 0, N);
      }
      else
      {
          Parallel.For(0, N, (line) =>
          {
              Run(light, line, line + 1);
          });
      }
  }
```

Run is used to process each pixel of the image, we use a double loop to compute each pixel.  
`blockIdx.x` is the indice of the thread block, we increment this by the number of blocks (`gridDim.x`).  
`threadIdx.x` is the indice of the thread in the block, we increment this by the number of thread in a block (`blockDim.x`).  
Now each pixel will be compute by a different thread.

```C#
  [EntryPoint("run")]
  public static void Run(int[] light, int lineFrom, int lineTo)
  {
      for (int line = blockIdx.x + lineFrom; line < lineTo; line += gridDim.x)
      {
          for (int j = threadIdx.x; j < N; j += blockDim.x)
          {
              float x = fromX + line * h;
              float y = fromY + j * h;
              light[line * N + j] = IterCount(x, y);
           }
      }
  }
```

The `IterCount()` function is used to compute the number of iteration of the converge for one pixel. This function need the attribute "Kernel" to be compute on the device.
```C#
  [Kernel]
  public static int IterCount(float cx, float cy)
  {
      int result = 0;
      float x = 0.0f;
      float y = 0.0f;
      float xx = 0.0f, yy = 0.0f;
      while (xx + yy <= 4.0f && result < maxiter)
      {
          xx = x * x;
          yy = y * y;
          float xtmp = xx - yy + cx;
          y = 2.0f * x * y + cy;
          x = xtmp;
          result++;
      }

      return result;
  }
```

**The result is the following:**

<img src="https://img15.hostingpics.net/pics/461243mandelbrot.png">  

<p> </p>  

<table ><tr><td width="230px">[[Hello world]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Printf]]</td></tr></table>

