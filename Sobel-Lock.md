This samples demonstrates two features : 
* usage of unsafe code
* direct calls to CUDA runtime API

To illustrate those features, we took [[Sobel Filter]] and instead of using Read/Set pixel methods, we freeze the input image using [LockBits method](https://msdn.microsoft.com/en-us/library/5ey6h79d(v=vs.110).aspx).

```C#
Bitmap baseImage = (Bitmap)Image.FromFile("lena512.bmp");
PixelFormat format = baseImage.PixelFormat;
var lockedSource = baseImage.LockBits(new Rectangle(0, 0, baseImage.Width, baseImage.Height), ImageLockMode.ReadOnly, format)
IntPtr srcData = lockedSource.Scan0;
```

Once done, we can [pin](http://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__MEMORY.html#group__CUDART__MEMORY_1ge8d5c17670f16ac4fc8fcb4181cb490c) source and destination memory for CUDA usage : 
```C#
cuda.HostRegister(srcData, imageBytes, (uint) cudaHostAllocFlags.cudaHostAllocMapped);
cuda.HostRegister(destData, imageBytes, (uint)cudaHostAllocFlags.cudaHostAllocMapped);
IntPtr d_input, d_result;
cuda.HostGetDevicePointer(out d_input, srcData, cudaGetDevicePointerFlags.cudaReserved);
cuda.HostGetDevicePointer(out d_result, destData, cudaGetDevicePointerFlags.cudaReserved);

```

We can call our generated kernel the way we are used to:

```C#
runner.Wrap(new Program()).ComputeSobel(d_result, d_input, baseImage.Width, baseImage.Height);
```

and then unregister host pointers and unlock images:

```C#
// unregister pinned memory
cuda.HostUnregister(destData);
cuda.HostUnregister(srcData);

// unlock images
resImage.UnlockBits(lockedDest);
baseImage.UnlockBits(lockedSource);
```

<table ><tr><td width="230px">[[Sobel 2D]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Newton Fractal]]</td></tr></table>
