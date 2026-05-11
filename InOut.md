# InOut

Demonstrates `[In]` / `[Out]` parameter attributes (`System.Runtime.InteropServices`) and the marshalling they save.

Source: [src/1.Simple/InOut/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/1.Simple/InOut/Program.cs)

```csharp
[EntryPoint]
public static void NoAttributes(int[] dst, int[] src, int N)        // both copied in AND out
{ ... }

[EntryPoint]
public static void Attributes([Out] int[] dst, [In] int[] src, int N) // src only copied in, dst only copied out
{ ... }
```

Without attributes, the marshaller assumes worst case and copies arrays both H→D and D→H. With `[In]` the device→host copy is skipped; with `[Out]` the host→device copy is skipped. For a 4 M-int array this typically halves the wall time vs. the unannotated version.

The sample runs both kernels and prints elapsed time so you can see the difference.
