**The Mandelbrot set** is a set of complex numbers for which the function f(z) = z<sup>2</sup> + c doesn't diverge when iterated from z = 0.

To begin, we compute the Mandelbrot on a grid who got to [-2.0, 2.0] in the x-axis and [-2.0, 2.0] in the y-axis, we use some constant to compute this easier.
```C#
  const int maxiter = 256; //nb max of iteration 
  const int N = 1024; // nb pixel of a image side
  const float fromX = -2.0f; // translation of the X coordinate to correspond to the grid
  const float fromY = -2.0f; // translation of the Y coordinate to correspond to the grid
  const float size = 4.0f; // size of axes.
  const float h = size / (float)N; // multiplicative constant to set a pixel on the grid
```
We also create a static wrapper object to use it in every function without passing it through the parameters.

```C#
  private static dynamic wrapper;
```

In the main function, we create two 1D vectors who represent the image, one for cuda and one for C#.

```C#
  int[] light_net = new int[N * N];
  int[] light_cuda = new int[N * N];
```
After we begin with the compute of the C# image and with a stopwatch we time how long the compute take to display the pixel/s it computes.(we're doing the compute 20 times because it's fast and we have no precision without it).

```C#
  #region c#
  Stopwatch watch = new Stopwatch();
  watch.Start();
  for (int i = 0; i < redo; ++i)
  {
      ComputeImage(light_net, false);
  }
  watch.Stop();
  double firstWatchResult = 1.0E-6 * ((double)(N * N) * (double)redo / (1.0E-3 * watch.ElapsedMilliseconds));         
  #endregion c#
```
**Then we do the same with the cuda without forgetting to create and initialize the hybrunner object and the wrapper object.**

```C#
  HybRunner runner = HybRunner.Cuda("Mandelbrot_CUDA.dll").SetDistrib(N, 256);
  wrapper = runner.Wrap(new Program());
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
`threadIdx.x` is the indice of the thread in the block, we increment this by the number of threads in a block (`blockDim.x`).  
Now each pixel will be computed by a different thread.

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
After all the compute we need to save the image, each different number of iteration have a different color and when the valaue is maxiter, the color is black because it diverge.

```C#
  #region save to image
  Color[] colors = new Color[maxiter + 1];
  Random rand = new Random(42);

  for (int k = 0; k < maxiter; ++k)
  {
      colors[k] = Color.FromArgb(rand.Next(256), rand.Next(256), rand.Next(256));
  }
  colors[maxiter] = Color.Black;

  Bitmap image = new Bitmap(N, N);
  for (int i = 0; i < N; ++i)
  {
      for (int j = 0; j < N; ++j)
      {
          int index = i * N + j;
          image.SetPixel(i, j, colors[light_cuda[index]]);
      }
  }

  image.Save("mandelbrot.png", System.Drawing.Imaging.ImageFormat.Png);
  #endregion

  Process.Start("mandelbrot.png");
```

**The result is the following:**

<img src="https://img15.hostingpics.net/pics/461243mandelbrot.png">  

<p> </p>  

<table ><tr><td width="230px">[[Hello world]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Printf]]</td></tr></table>

