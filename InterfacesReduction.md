# Interfaces Reduction

Same reduction kernel, parameterized by an **interface** instead of a generic. The interface's methods must be marked `[Kernel]` on both the interface declaration AND every implementation.

Source: [src/6.Advanced/InterfacesReduction/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/6.Advanced/InterfacesReduction/Program.cs)

```csharp
interface ILocalReductor
{
    [Kernel] float neutral { get; }
    [Kernel] float func(float x, float y);
}

class AddLocalReductor : ILocalReductor
{
    [Kernel] public float neutral => 0.0F;
    [Kernel] public float func(float x, float y) => x + y;
}

class MaxLocalReductor : ILocalReductor
{
    [Kernel] public float neutral => float.NegativeInfinity;
    [Kernel] public float func(float x, float y) => Math.Max(x, y);
}
```

Under the hood: hybridizer specializes the kernel per concrete implementation type, the same way [[GenericMemoryAccess]] does for generics. The virtual dispatch is resolved at codegen time, so the PTX has no indirect branches. **Interface methods called from the kernel must be `[Kernel]`-annotated** on the interface itself — codegen needs the marker to know the call site is a device-callable target.

This idiom is the most readable for users coming from a typical OO background. Use it when you want to write things like `Reduce<AddLocalReductor>(...)` and `Reduce<MaxLocalReductor>(...)` at the call site. For maximum expressiveness (passing the operator as a lambda), see [[LambdaReduction]].
