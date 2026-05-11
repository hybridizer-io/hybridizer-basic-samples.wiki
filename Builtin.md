# Builtin

Map a .NET method to a CUDA intrinsic via a `.builtins` XML file. Here `System.Threading.Interlocked.Add(ref int, int)` is bound to CUDA's `atomicAdd`.

Source: [src/1.Simple/Builtin/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/1.Simple/Builtin/Program.cs) and [sample.builtins](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/1.Simple/Builtin/sample.builtins).

`sample.builtins`:

```xml
<BuiltInFunction DeclaringType="System.Threading.Interlocked" MethodName="Add">
  <MethodParameters>
    <string>System.Int32&amp;</string>
    <string>System.Int32</string>
  </MethodParameters>
  <IntrinsicFunction><Name>atomicAdd</Name></IntrinsicFunction>
</BuiltInFunction>
```

Kernel:

```csharp
[EntryPoint]
public static void Run(int N, [In] int[] a, int[] result)
{
    Parallel.For(0, N, i => { Interlocked.Add(ref result[0], a[i]); });
}
```

The .csproj passes `--builtins "hybridizer.cuda.builtins;sample.builtins"` to the hybridizer CLI, so the custom map is loaded alongside the default CUDA builtins.

`hybridizer.cuda.builtins` (shipped with the tool) is what binds `Console.Out.Write`, `Math.*`, `int3` swizzles, etc. — see what's already mapped before defining your own.
