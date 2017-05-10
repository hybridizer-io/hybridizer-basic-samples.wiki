**Hello world** is a little program that add two vector with using the hybridizer.

We have to create a method to execute the addition the method need the attribut "EntryPoint", which indicates that the function will be called from host code and will be run on device code. You can run this on host code too.

```C#
  [EntryPoint("run")]
  public static void Run(int N, double[] a, double[] b)
  {
      Parallel.For(0, N, i => { a[i] += b[i]; })
  }
```

Firstly, we need to create three vector with the same size (the dotnet one(adotnet), the cuda one(acuda) and the one we use to add(b)), in this example we use a very big vectors of 67108864 (1024 * 1024 * 64) elements.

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

<p align="right"> [[Home]] </p>