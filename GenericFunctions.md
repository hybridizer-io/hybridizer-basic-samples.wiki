# Generic Functions

⚠️ Experimental — limited testing. Generic device functions parameterized by a type argument and a higher-order function.

Source: [src/6.Advanced/GenericFunctions/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/6.Advanced/GenericFunctions/Program.cs)

```csharp
class Vector<T> where T : struct
{
    readonly T[] _data;
    public Vector(T[] data) { _data = data; Length = data.Length; }

    [Kernel] public int Length { get; }
    [Kernel] public T this[int i] { get => _data[i]; set { _data[i] = value; } }
}

class Operations
{
    [Kernel]
    public static void Invoke<T>(Vector<T> v, int i, T val, Func<T, T, T> func) where T : struct
        => v[i] = func(v[i], val);

    [EntryPoint]
    public static void Add(Vector<float> v, float a)
        => Parallel.For(0, v.Length, i => Invoke(v, i, a, (x, y) => x + y));
}
```

What the sample probes:
- C# generics surviving codegen: hybridizer specializes per `T` and inlines.
- `Func<T,T,T>` lambda passed as an argument — see [[LambdaReduction]] for a more thorough lambda-codegen example.
- `[Kernel]` on properties and indexers, not just methods.

If you hit a codegen issue with a generic, fall back to concrete specializations via `[HybridRegisterTemplate]` (see [[GenericMemoryAccess]]).
