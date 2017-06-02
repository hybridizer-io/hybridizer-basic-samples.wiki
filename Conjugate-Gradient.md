This project is the conjugate gradient method and it use a sparse matrix class to materialize a matrix.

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

`ConjugateGradient` is an iterative function which try to find a numerical solution of particular system of linear equation.





<p> </p>  

<table ><tr><td width="230px">[[Sparse Matrix]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[BlackScholes]]</td></tr></table>