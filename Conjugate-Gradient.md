This project is the conjugate gradient method and it use a sparse matrix class to materialize a matrix.
The Conjugate Gradient is an iterative method which try to find a numerical solution of particular system of linear equation.

We use a sparse matrix like the other project but we use some `FloatResidentArray` and `IntResidentArray` instead of float and int arrays.  
 //Explication des resident array.  
Then as we use some ResidentArray, we need to create two function to refresh the ResidentArrays on the host and on the device.
```C#
  public void RefreshDevice()
  {
      indices.RefreshDevice();
      data.RefreshDevice();
      rows.RefreshDevice();
  }

  public void RefreshHost()
  {
      indices.RefreshHost();
      data.RefreshHost();
      rows.RefreshHost();
  }
```


In this project a lot of function get the `EntryPoint` attribute to allow to use them on the device.
And we use a function which is in an other dll then we create a function that call the function in the dll, the function that is in the dll get the DllImport attribut with few parameters to specify the desired function in the dll.
```C#
  public static float ScalarProd(FloatResidentArray X, FloatResidentArray Y, int N)
  {
      return inner_scalar_prod((float*) X.DevicePointer, (float*) Y.DevicePointer, N);
      //return ParallelEnumerable.Range(0, N).Sum(i => X[i] * Y[i]);
  }

  [DllImport("hybridizer_cuda_reduction.dll", CallingConvention = CallingConvention.Cdecl, EntryPoint = "ScalarProd_float")]
  public extern static float inner_scalar_prod(float* X, float* Y, int N);
```


<p> </p>  

<table ><tr><td width="230px">[[Sparse Matrix]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[BlackScholes]]</td></tr></table>