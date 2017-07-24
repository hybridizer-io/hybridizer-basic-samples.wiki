Adding two vectors is our Hello World program. 
Beyond the fact that it's our benchmark for bandwidth, it's one of the easiest ways to introduce Hybridizer's concepts.

Full code is available <a href="https://github.com/altimesh/hybridizer-basic-samples/blob/master/HybridizerBasicSamples/1.Simple/HelloWorld/HelloWorld/Program.cs" target="_blank">here</a>.

The first concept to introduce is the "EntryPoint" attribute, which indicates that the function will be processed to generate a CUDA kernel:

```C#
  [EntryPoint("run")]
  public static void Run(int N, double[] a, double[] b)
  {
      Parallel.For(0, N, i => { a[i] += b[i]; })
  }
```

The parallelism is here expressed using the Parallel.For .Net construct, which will be mapped to a traditional CUDA grid in the generated code.

In order to invoke the generated code, you need to wrap the parent type (Program) and set up grid configuration (number of blocks and threads). 
Cuda Runtime API is availaible through the cuda object. 
Here is this boilerplate code:

```C#
  cudaDeviceProp prop;
  cuda.GetDeviceProperties(out prop, 0);
  HybRunner runner = HybRunner.Cuda("HelloWorld_CUDA.dll").SetDistrib(prop.multiProcessorCount * 16, 128);  
  dynamic wrapped = runner.Wrap(new Program());
```

When we have the wrapper objet, we can call the method on the GPU with it.

```C#
wrapped.Run(N, acuda, b);

```
Invoking entry point this way will automatically marshall memory (pin it, and move it from CPU to GPU). Later on, we'll see how to keep memory on GPU by using a Resident Array. 

<p> </p>  

<table ><tr><td width="230px">[[Utils]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[MandelBrot]]</td></tr></table>