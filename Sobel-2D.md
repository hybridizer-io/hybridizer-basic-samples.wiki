We support multidimensional arrays. As such, we slightly modified the [[Sobel]] example to use 2D arrays. 
This is logical for image processing, since we don't have to compute indices ourselves anymore. 

The only modifications are the following:

* buffers are now 2D arrays:   
```C#
byte[,] inputPixels = new byte[size, size];  
byte[,] outputPixels = new byte[size, size];
```

We therefore modified the main kernel this way: 

```C#
[EntryPoint]
public static void ComputeSobel(byte[,] outputPixel, byte[,] inputPixel)
{
    int size = inputPixel.GetLength(0);
    for (int i = threadIdx.y + blockIdx.y * blockDim.y; i < size; i += blockDim.y * gridDim.y)
    {
        for (int j = threadIdx.x + blockIdx.x * blockDim.x; j < size; j += blockDim.x * gridDim.x)
        {   
            int output = 0;
            if (i > 0 && j > 0 && i < size - 1 && j < size - 1)
            {
                byte topl = inputPixel[i-1, j-1];
                byte top = inputPixel[i, j-1];
                ...
```

This code (indices and GetLength method) will be mapped to an internal representation of 2D arrays as long as the option "multidimensional array support" is activated in the project properties:

![visual studio option](http://www.altimesh.com/wp-content/uploads/2017/10/multidimensionalarraysupport.png)

<table ><tr><td width="230px">[[Sobel filter]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right"><a href="https://github.com/altimesh/hybridizer-basic-samples/wiki/BlackScholesFloat4">BlackScholes with float4</a></td></tr></table>