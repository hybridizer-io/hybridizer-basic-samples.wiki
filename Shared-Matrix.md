Like the [[Naive Matrix]] project, this project is used to multiply two matrices each other, but we use an other concept to proceed to the compute, In this project you will see how you can use the shared memory with the hybridizer.

The initialization is the same than the [[Naive Matrix]] until the creation of the Hybrunner object, the sixth `SetDistrib` parameters now will have the value of the shared memory size we want to allocate.

```C#
  HybRunner runner = HybRunner.Cuda("SharedMatrix_CUDA.dll").SetDistrib(4, 5, 32, 32, 1, 1024*2*8);
  dynamic wrapper = runner.Wrap(new Program());
```

Now we will call the `multiply` function with our two matrices.

```C#
  wrapper.Multiply(res_cuda, matrixA, matrixB, matrixA.Width);

  Multiply(res_net, matrixA, matrixB, matrixA.Width);
```

You will see some new features in the `multiply` function to use the shared memory. the first is the `SharedMemoryAllocator<typename>`, it allow the uses of the shared memory, you can create some array of the type you want that uses the shared memory with it. the array size is the product between the x block dimension and the y block dimension. Then we compute the matrices in blocks, not element by element.

```C#
  SharedMemoryAllocator<float> allocator = new SharedMemoryAllocator<float>();
            
  float[] cacheA = allocator.allocate(blockDim.y * blockDim.x);
  float[] cacheB = allocator.allocate(blockDim.y * blockDim.x);
```

After that we need a double loop to compute each block, and then we can memorize the thread index, we reallycompute in the third loop, we fill the cache with corresponding elements and we  call the `SyncThreads()` function, it's very important, with that function, we synchronize all the thread and wait if there are somme who don't finished to compute. Then we can compute the multiplication and resynchronize the threads after.  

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