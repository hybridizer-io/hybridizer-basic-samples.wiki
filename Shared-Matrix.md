Like the [[Naive Matrix]] project, this project is used to multiply two matrices each other, but we use an other concept to proceed to the compute, In this project you will see how you can use the shared memory with the hybridizer.

The initialization is the same than the [[Naive Matrix]] until, the sixth `SetDistrib` parameters now will have the value of the shared memory size we want to allocate.

```C#
  HybRunner runner = HybRunner.Cuda("SharedMatrix_CUDA.dll").SetDistrib(4, 5, 32, 32, 1, 1024*2*8);
  dynamic wrapper = runner.Wrap(new Program());
```


<p> </p>  

<table ><tr><td width="230px">[[Naive Matrix]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Sparse Matrix]]</td></tr></table>