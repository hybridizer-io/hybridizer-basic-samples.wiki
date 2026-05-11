# Utils

Helpers shared by the samples, packaged in `src/0.Utils/Utilities/`. Reference the project from your sample csproj:

```xml
<ProjectReference Include="..\..\0.Utils\Utilities\Utilities.csproj" />
```

```csharp
using Hybridizer.Basic.Utilities;
```

Source: [src/0.Utils/Utilities/](https://github.com/hybridizer-io/hybridizer-basic-samples/tree/master/src/0.Utils/Utilities)

## NaiveMatrix

Flat row-major `float[]` matrix with row/column sugar.

```csharp
NaiveMatrix a = new NaiveMatrix();       // 1024 × 1024
NaiveMatrix b = new NaiveMatrix(5, 5);   // 5 × 5
a.FillMatrix();                          // random in [0,1)
b.FillMatrix(1.0f, 1.0f);                // all ones
float v = b[4];                           // flat-index access
b.WriteMatrix();                          // print to console
```

Used by [[Naive Matrix]] and [[Shared Matrix]].

## VectorOperation

Element-wise `Add`, `Substract`, scalar `Multiply`.

```csharp
float[] a = {1,2,3,4,5}, b = {10,20,30,40,50};
var add = VectorOperation.AddVector(a, b);           // {11,22,33,44,55}
var sub = VectorOperation.SubstractVector(b, a);      // {9,18,27,36,45}
var mul = VectorOperation.Multiply(5, a);             // {5,10,15,20,25}
```

## VectorReader

Random / splat / Matrix-Market loaders.

```csharp
var rnd  = VectorReader.GetRandomVector(10);
var flat = VectorReader.GetSplatVector(10, 4.0f);
var mtx  = VectorReader.ReadVectorFromFile("path.mtx");
```

## Random extensions

`Random.NextFloat()`, `NextFloat2()`, `NextFloat4()` with optional bounds. Used by [[BlackScholes float4]] for batched test data.

## SatelliteLoader

Locates the `<ProjectName>_CUDA.dll` generated next to the calling assembly. The samples all use:

```csharp
HybRunner runner = SatelliteLoader.Load().SetDistrib(...);
```

rather than hard-coding the filename via `HybRunner.Cuda("Foo_CUDA.dll")`. Easier to refactor / rename.
