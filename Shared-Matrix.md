Like the [[Naive Matrix]] project, this project is used to multiply two matrices each other, but here we use shared memory.

This sample demonstrates usage of shared memory, and thread synchronization functionalities. 

As in CUDA SDK, we allocate a shared buffer to store blocks of input matrices. This is done in C# with a `SharedMemoryAllocator<T>`. 

```C#
  SharedMemoryAllocator<float> allocator = new SharedMemoryAllocator<float>();
            
  float[] cacheA = allocator.allocate(blockDim.y * blockDim.x);
  float[] cacheB = allocator.allocate(blockDim.y * blockDim.x);
```

The rest of the algorithm is similar to what is done in CUDA SDK. We first populate a shared memory cache, then put a barrier on the block, and write back the computed data: 

```C#
  for (int by = blockIdx.y; by < size / blockDim.y; by += gridDim.y)
  {
      for (int bx = blockIdx.x; bx < size / blockDim.x; bx += gridDim.x)
      {
          int tx = threadIdx.x, ty = threadIdx.y;
 
          int i = by * blockDim.y + ty;
          int j = bx * blockDim.x + tx;

          if (i >= size || j >= size)
          {
              return;
          }

          float Pvalue = 0;
          for (int blockIdread = 0; blockIdread < size / blockDim.x; ++blockIdread)
          {
              cacheA[ty * blockDim.y + tx] = A[i * size + (blockIdread * blockDim.x + tx)];
              cacheB[ty * blockDim.y + tx] = B[(blockIdread * blockDim.x + ty) * size + j];

              SyncThreads();

              for (int k = 0; k < blockDim.x; ++k)
              {
                  Pvalue += cacheA[ty * blockDim.x + k] * cacheB[k * blockDim.x + tx];
              }

              SyncThreads();
          }
                    
          result[i * size + j] = Pvalue;
      }
  }
```

<p> </p>  

<table ><tr><td width="230px">[[Naive Matrix]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Sparse Matrix]]</td></tr></table>