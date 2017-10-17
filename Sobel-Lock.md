This samples demonstrates two features : 
* usage of unsafe code
* direct calls to CUDA runtime API

To illustrate those features, we took [[Sobel Filter]] and instead of using Read/Set pixel methods, we freeze the input image using [LockBits method](https://msdn.microsoft.com/en-us/library/5ey6h79d(v=vs.110).aspx).

```C#
Bitmap baseImage = (Bitmap)Image.FromFile("lena512.bmp");
PixelFormat format = baseImage.PixelFormat;
var locked = baseImage.LockBits(new Rectangle(0, 0, baseImage.Width, baseImage.Height), ImageLockMode.ReadOnly, format);
IntPtr imageData = locked.Scan0;
```

Once done, we can allocate device memory by directly calling CUDA API : 
```C#
IntPtr d_input, d_result;
cuda.Malloc(out d_input, imageBytes);
cuda.Malloc(out d_result, imageBytes);
cuda.Memcpy(d_input, imageData, imageBytes, cudaMemcpyKind.cudaMemcpyHostToDevice);
```

We can call our generated kernel the way we are used to:

```C#
runner.Wrap(new Program()).ComputeSobel(d_result, d_input, baseImage.Width, baseImage.Height);
```

and then move memory back:

```C#
cuda.Memcpy(dest, d_result, imageBytes, cudaMemcpyKind.cudaMemcpyDeviceToHost);
cuda.DeviceSynchronize();
```

<table ><tr><td width="230px">[[Sobel 2D]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Newton Fractal]]</td></tr></table>
