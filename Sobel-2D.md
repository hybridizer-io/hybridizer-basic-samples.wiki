# Sobel 2D

Same Sobel as [[Sobel Filter]], but the buffers are `byte[,]` (rank-2) instead of flat 1D. Hybridizer marshals multidimensional arrays natively — no manual `i * width + j` indexing in the kernel.

Source: [src/2.Imaging/Sobel_2D/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/2.Imaging/Sobel_2D/Program.cs)

```csharp
[EntryPoint]
public static void ComputeSobel(byte[,] outputPixel, byte[,] inputPixel)
{
    int size = inputPixel.GetLength(0);
    for (int i = threadIdx.y + blockIdx.y * blockDim.y; i < size; i += blockDim.y * gridDim.y)
    for (int j = threadIdx.x + blockIdx.x * blockDim.x; j < size; j += blockDim.x * gridDim.x)
    {
        if (i == 0 || j == 0 || i == size - 1 || j == size - 1) continue;

        int output = Math.Abs(inputPixel[i-1, j-1] + 2*inputPixel[i, j-1] + inputPixel[i+1, j-1]
                            - inputPixel[i-1, j+1] - 2*inputPixel[i, j+1] - inputPixel[i+1, j+1])
                   + Math.Abs(inputPixel[i-1, j-1] + 2*inputPixel[i-1, j] + inputPixel[i-1, j+1]
                            - inputPixel[i+1, j-1] - 2*inputPixel[i+1, j] - inputPixel[i+1, j+1]);
        outputPixel[i, j] = (byte) Math.Min(255, output);
    }
}
```

`.GetLength(rank)` works on the device. Multi-dimensional arrays are first-class — no project setting required.
