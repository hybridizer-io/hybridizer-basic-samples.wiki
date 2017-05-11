Adding two vectors is our Hello World program. 
Beyond the fact that it's our benchmark for bandwidth, it's one of the easiest ways to introduce Hybridizer's concepts.

The first concept to introduce is the "EntryPoint" attribute, which indicates that the function will be processed to generate a CUDA kernel:

```C#
  [EntryPoint("run")]
  public static void Run(int N, double[] a, double[] b)
  {
      Parallel.For(0, N, i => { a[i] += b[i]; })
  }
```

The parallelism is here expressed using the Parallel.For .Net construct, which will be mapped to a traditional CUDA grid in the generated code.


First we create three vectors of same size (adotnet acuda and b). In this example we use vectors big enough to not fit in CPU cache (1024 * 1024 * 64 elements).

```C#
  int N = 1024 * 1024 * 64;
  double[] acuda = new double[N];
  double[] adotnet = new double[N];
  double[] b = new double[N];
```

Then we initialize adotnet and acuda by same random numbers and b by other number.
```C#
  Random rand = new Random(Guid.NewGuid().GetHashCode());
  for(int i = 0; i < N; ++i)
  {
      acuda[i] = rand.NextDouble();
      adotnet[i] = acuda[i];
      b[i] = rand.NextDouble();
  }
```

Once this is done, we create an instance of HybRunner object to wrap calls on GPU and a wrapper object to call GPU methods instead of C#. To use this syntax you need to hybridize your project and use the dll created (it's "ProjectName_CUDA.dll"), with the `SetDistrib()` function you can choose how many thread and block you want to use, here we use 20 blocks of 256 thread each.

```C#
  HybRunner runner = HybRunner.Cuda("HelloWorld_CUDA.dll").SetDistrib(20,256); 
  //SetDistrib's parameters are different according to your configuration.  
  dynamic wrapped = runner.Wrap(new Program());
```

When we have the wrapper objet, we can call the method on the GPU with it.

```C#
wrapped.Run(N, acuda, b);

```

We have finished with the cuda part, now we need to run the host code, we just need to call the function normaly.

```C#
Run(N, adotnet, b);

```

Now we should have the two same vector (adotnet = acuda) even after the add with b, then we compare them and display "ERROR !" if they don't correspond.

```C#
  for (int k = 0; k < N; ++k)
  {
      if (acuda[k] != adotnet[k])
          Console.Out.WriteLine("ERROR !");
  }
  Console.Out.WriteLine("DONE");
```


<p> </p>  

<table ><tr><td width="225px">[[Utils]]</td><td width="225px" align="center">[[Home]]</td><td width="225px" align="right">[[MandelBrot]]</td></tr></table>