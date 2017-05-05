```C#
    [EntryPoint("run")]
    public static void Run(int N, double[] a, double[] b)
    {
        Parallel.For(0, N, i => { a[i] += b[i]; })
    }
```