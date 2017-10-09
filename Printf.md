Print to standard output is an old-school but still useful way to debug. 

This sample is how to write formatted text on the console.  

The Hybridizer allows the use of `Console.Out.Write()` to write someting on the console, the code will generate a `printf()` in device code. It displays the thread id and the block id with the indice of the array the thread use. 

```C#
  [EntryPoint("run")]
  public static void Run(int N, int[] a)
  {
      for (int i = threadIdx.x + blockDim.x * blockIdx.x; i < N; i += blockDim.x * gridDim.x)
      {
          Console.Out.Write("hello th = {0} bk = {1} a[i] = {2}\n", threadIdx.x, blockIdx.x, a[i]);
      };
  }
```
We use an array of 13 elements to display on the console and like in the hello world sample we have an Hybrunner object and a wrapper object to run the program on the device.
```C#
  int[] a = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13 };

  HybRunner runner = HybRunner.Cuda("SimplePrintf_CUDA.dll").SetDistrib(4,4);

  dynamic wrapped = runner.Wrap(new Program());

  wrapped.Run(a.Length, a);
```
Then we will have the following display on the console at the end of the program.
```C#
/*hello th = 0 bk = 3 a[i] = 13
 *hello th = 0 bk = 0 a[i] = 1
 *hello th = 1 bk = 0 a[i] = 2
 *hello th = 2 bk = 0 a[i] = 3
 *hello th = 3 bk = 0 a[i] = 4
 *hello th = 0 bk = 1 a[i] = 5
 *hello th = 1 bk = 1 a[i] = 6
 *hello th = 2 bk = 1 a[i] = 7
 *hello th = 3 bk = 1 a[i] = 8
 *hello th = 0 bk = 2 a[i] = 9
 *hello th = 1 bk = 2 a[i] = 10
 *hello th = 2 bk = 2 a[i] = 11
 *hello th = 3 bk = 2 a[i] = 12*/
```

<p> </p>  

As you can see, CUDA does not guarantee any ordering in the execution nor of printf statements.

<table ><tr><td width="230px">[[MandelBrot]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Sobel Filter]]</td></tr></table>