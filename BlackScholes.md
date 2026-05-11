# BlackScholes

Black–Scholes European-option pricing. ~`1M * Environment.ProcessorCount` independent options priced per launch — classic embarrassingly-parallel GPU workload. Shows the `[IntrinsicFunction]` + `[Kernel]` split for math intrinsics that need single-precision CUDA mappings.

Source: [src/4.Finance/BlackScholes/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/4.Finance/BlackScholes/Program.cs)

```csharp
[EntryPoint]
public static void BlackScholes(float[] callResult, float[] putResult,
                                float[] stockPrice, float[] optionStrike, float[] optionYears,
                                int lineFrom, int lineTo)
{
    for (int i = lineFrom + blockDim.x * blockIdx.x + threadIdx.x; i < lineTo; i += blockDim.x * gridDim.x)
    {
        float sqrtT = Sqrtf(optionYears[i]);
        float f1 = (Logf(stockPrice[i] / optionStrike[i])
                    + (RISKFREE + 0.5f * VOLATILITY * VOLATILITY) * optionYears[i])
                 / (VOLATILITY * sqrtT);
        float f2 = f1 - VOLATILITY * sqrtT;
        float CNDF1 = CND(f1), CNDF2 = CND(f2);
        float expRT = Expf(-RISKFREE * optionYears[i]);
        callResult[i] = stockPrice[i] * CNDF1 - optionStrike[i] * expRT * CNDF2;
        putResult[i]  = optionStrike[i] * expRT * (1.0f - CNDF2) - stockPrice[i] * (1.0f - CNDF1);
    }
}
```

CND (cumulative normal distribution) is approximated with a degree-5 polynomial in 1/(1 + 0.2316419·|f|). The `Sqrtf`/`Logf`/`Expf` helpers are marked `[IntrinsicFunction("sqrtf" /* etc. */)]` so the generated PTX uses single-precision device functions rather than promoting through double.

The driver runs the same kernel on .NET (via `Parallel.For`) and on GPU, then computes L1/L2/Linf error vectors so you can confirm parity. See [BlackScholes float4](BlackScholesFloat4) for a vectorized variant.
