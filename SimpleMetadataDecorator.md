# Simple Metadata Decorator

Attach `IDecorator` instances to objects through a `ThreadLocalDictionary<string, IDecorator>`. The kernel picks a decorator by name and dispatches to its `Prop()` method — virtual dispatch resolved at codegen.

Source: [src/6.Advanced/SimpleMetadataDecorator/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/6.Advanced/SimpleMetadataDecorator/Program.cs)

```csharp
interface IDecorator
{
    [Kernel] int Prop();
}

public class A : IDecorator { [Kernel] public int Prop() { return 1; } }
public class B : IDecorator { [Kernel] public int Prop() { return 2; } }

class Element
{
    public double Data;
    public ThreadLocalDictionary<string, IDecorator> Decoration;
    public Element(double d) { Data = d; Decoration = new ThreadLocalDictionary<string, IDecorator>(10); }
}

[EntryPoint]
public static void Run(int N, Element[] a, [In] double[] b, string propertyFilter)
{
    for (int k = threadIdx.x + blockDim.x * blockIdx.x; k < N; k += blockDim.x * gridDim.x)
    {
        IDecorator d = a[k].Decoration[propertyFilter];
        a[k].Data = b[k] * d.Prop();
    }
}
```

What's interesting:
- **Reference types on the device.** Hybridizer supports a managed-style heap inside the kernel for cases like this — each `Element` has its own `ThreadLocalDictionary`.
- **`string` indexing.** The dictionary uses `string` as a key inside a kernel. Constant-string keys are interned at codegen time.
- **Polymorphism through interfaces.** Each registered concrete `IDecorator` (here `A`, `B`) is compiled and the call site dispatches via type id.

This sample is a stress test for managed-on-device features. Production kernels usually stay closer to value types and primitive arrays for performance.
