Then **Black-Scholes** model is a mathematical model of a financial market containing derivative investment instruments. From the model, one can deduce the Black–Scholes formula, which gives a theoretical estimate of the price of European-style options.

```C#
  const int OPT_N = 4000000; // number of options
  const int NUM_ITERATIONS = 256; // number of time we launch the function

  const int OPT_SZ = OPT_N * sizeof(float); //size of the option in bytes.
  const float RISKFREE = 0.02f;
  const float VOLATILITY = 0.30f;
```

We create few arrays to store the datas on each different option.

```C#
  float[] callResult_net = new float[OPT_N];
  float[] putResult_net = new float[OPT_N];
  float[] stockPrice_net = new float[OPT_N];
  float[] optionStrike_net = new float[OPT_N];
  float[] optionYears_net = new float[OPT_N];

  float[] callResult_cuda = new float[OPT_N];
  float[] putResult_cuda = new float[OPT_N];
```

We initialize the arrays, callResult is filled only with 0.0f, putResult with -1.0f, stockPrice with random between 5.0f and 30.0f, optionStrike with random between 1.0f and 100.0f, optionYears with random between 0.25f and 10.0f

```C#
  Random rand = new Random(Guid.NewGuid().GetHashCode());
  for (int i = 0; i < OPT_N; ++i)
  {
      callResult_cuda[i] = 0.0f;
      callResult_net[i] = 0.0f;
      putResult_net[i] = -1.0f;
      putResult_cuda[i] = -1.0f;

      stockPrice_net[i] = (float)rand.NextDouble() * 25.0f + 5.0f;
      optionStrike_net[i] = (float)rand.NextDouble() * 99.0f + 1.0f;
      optionYears_net[i] = (float)rand.NextDouble() * 9.75f + 0.25f;
  }
```

Like the first examples, create and initialize a HybRunner and a wrapper object to compute the code on the device.

```C#
  HybRunner runner = HybRunner.Cuda("BlackScholes_CUDA.dll").SetDistrib(20, 256);
  dynamic wrapper = runner.Wrap(new Program());
```

Then we can call the function that get the EntryPoint attribute.

```C#
  wrapper.BlackScholes(callResult_cuda,
                       putResult_cuda,
                       stockPrice_net,
                       optionStrike_net,
                       optionYears_net,
                       0, OPT_N);

  Parallel.For(0, OPT_N, (opt) =>
  {
      BlackScholes(callResult_net,
                   putResult_net,
                   stockPrice_net,
                   optionStrike_net,
                   optionYears_net,
                   opt,
                   opt + 1);
  });
```

Now it's the `BlackScholes` function which get the EntryPoint attribute, it allow the compute of the blackScholes on the device and the host.

```C#
  [EntryPoint]
  public static void BlackScholes(float[] callResult,
                                  float[] putResult,
                                  float[] stockPrice,
                                  float[] optionStrike,
                                  float[] optionYears,
                                  int lineFrom,
                                  int lineTo)
  {
      for (int i = lineFrom + blockDim.x * blockIdx.x + threadIdx.x; i < lineTo; i += blockDim.x * gridDim.x)
      {
          float sqrtT, expRT;
          float f1, f2, CNDF1, CNDF2;

          sqrtT = Sqrtf(optionYears[i]);
          f1 = (Logf(stockPrice[i] / optionStrike[i]) + (RISKFREE + 0.5f * VOLATILITY * VOLATILITY) * optionYears[i]) / (VOLATILITY * sqrtT);
          f2 = f1 - VOLATILITY * sqrtT;

          CNDF1 = CND(f1);
          CNDF2 = CND(f2);

          expRT = Expf(-RISKFREE * optionYears[i]);
          callResult[i] = stockPrice[i] * CNDF1 - optionStrike[i] * expRT * CNDF2;
          putResult[i] = optionStrike[i] * expRT * (1.0f - CNDF2) - stockPrice[i] * (1.0f - CNDF1);
      }
  }
```

Here we have functions which are created as mapping onto device functions.

```C#
  [MethodImpl(MethodImplOptions.AggressiveInlining), IntrinsicFunction("fabsf")]
  public static float fabsf(float f)
  {
      return Math.Abs(f);
  }

  [MethodImpl(MethodImplOptions.AggressiveInlining), IntrinsicFunction("expf")]
  public static float Expf(float f)
  {
      return (float)Math.Exp((double)f);
  }

  [MethodImpl(MethodImplOptions.AggressiveInlining), IntrinsicFunction("sqrtf")]
  public static float Sqrtf(float f)
  {
      return (float)Math.Sqrt((double)f);
  }

  [MethodImpl(MethodImplOptions.AggressiveInlining), IntrinsicFunction("logf")]
  public static float Logf(float f)
  {
      return (float)Math.Log((double)f);
  }
```

An approximation of the cumulative normal distribution function:

```C#
  [Kernel]
  static float CND(float f)
  {
      const float A1 = 0.31938153f;
      const float A2 = -0.356563782f;
      const float A3 = 1.781477937f;
      const float A4 = -1.821255978f;
      const float A5 = 1.330274429f;
      const float RSQRT2PI = 0.39894228040143267793994605993438f;

      float K = 1.0f / (1.0f + 0.2316419f * fabsf(f));

      float cnd = RSQRT2PI * Expf(-0.5f * f * f) * (K * (A1 + K * (A2 + K * (A3 + K * (A4 + K * A5)))));

      if (f > 0)
          cnd = 1.0f - cnd;

      return cnd;
}
```

Finally, we evaluate the max and the average compute error between the host code and the device code. 

```C#
  float maxCallError = 0.0F;
  float maxPutError = 0.0F;
  float callL2Error = 0.0F;
  float putL2Error = 0.0F;
  float callL1Error = 0.0F;
  float putL1Error = 0.0F;
  for (int i = 0; i < OPT_N; ++i)
  {
      float callError = Math.Abs(callResult_net[i] - callResult_cuda[i]);
      float putError = Math.Abs(putResult_net[i] - putResult_cuda[i]);
      callL2Error += callError * callError;
      putL2Error += putError * putError;
      callL1Error += callError;
      putL1Error += putError;
      maxCallError = maxCallError > callError ? maxCallError : callError;
      maxPutError = maxPutError > putError ? maxPutError : putError;
  }

  callL1Error /= (float)OPT_N;
  putL1Error /= (float)OPT_N;
  callL2Error = Sqrtf(callL2Error) / (float)OPT_N;
  putL2Error = Sqrtf(putL2Error) / (float)OPT_N;

  Console.WriteLine("CALL ERRORS : Linf : {0:G17}, L2 : {1:G17}, L1: {2:G17}", maxCallError, callL2Error, callL1Error);
  Console.WriteLine("PUT ERRORS  : Linf : {0:G17}, L2 : {1:G17}, L1: {2:G17}", maxPutError, putL2Error, putL1Error);
```

<p> </p>  

<table ><tr><td width="230px">[[Conjugate Gradient]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right"><a href="https://github.com/altimesh/hybridizer-basic-samples/wiki/BlackScholesFloat4">BlackScholes with float4</a></td></tr></table>






