# Generic Reduction

Reduction with a custom atomic operator. Defines an `Atomics` helper class that maps `Interlocked.CompareExchange` loops to native CUDA atomics (`atomicAdd`, `atomicMax`, …) via `[IntrinsicFunction]`. The reduction kernel itself works in any operator the helper exposes.

Source: [src/6.Advanced/GenericReduction/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/6.Advanced/GenericReduction/Program.cs)

```csharp
[IntrinsicInclude("intrinsics.cuh")]
internal class Atomics
{
    [IntrinsicFunction("atomicAdd")]
    public static float Add(ref float target, float val)
    {
        // CAS-based fallback for the .NET path (used when the kernel is
        // called from C# rather than compiled to PTX)
        while (true)
        {
            float current = target;
            float next = current + val;
            float original = Interlocked.CompareExchange(ref target, next, current);
            if (original == current) return next;
        }
    }

    [IntrinsicFunction("atomicMax")]
    public static float Max(ref float target, float val) { /* same pattern */ }
}
```

The `[IntrinsicFunction]`-decorated body is the .NET fallback; codegen replaces calls to `Atomics.Add` with `atomicAdd` in PTX. `[IntrinsicInclude("intrinsics.cuh")]` ensures the generated CUDA source includes any device-side header the intrinsic depends on (e.g. for vector-typed atomics).

This pattern lets you write one reduction kernel that works for sum, max, min, etc. — see [[InterfacesReduction]] and [[LambdaReduction]] for two different "swap the operator" styles.
