This project is a utility project, which gathers the common class/method from different projects.  
To use the class/methode from this project you'll need to add a reference from this project and this using directive : 
```C#
    using Hybridizer.Basic.Utilities
```

### Naive Matrix Class

This class is a simple matrix class with one attribute: an 1D float Array and two properties: the height and the width of the matrix.  
You can create an Matrix with your height and width or use the default constructor to have a 1024*1024 matrix. 
```C#
    NaiveMatrix a = new NaiveMatrix();
    NaiveMatrix b = new NaiveMatrix(256,256); //use a matrix 5*5
```
The matrix can be filled with some random float that are between two values (default is between 0 and 1), you can access on a value with the following syntax : matrix[indice]
```C#
    a.FillMatrix(); 
    b.FillMatrix(1.0f,1.0f);
    float c = b[4] ;
```
You can WIte the matrix on the console.
```C#
    b.WriteMatrix();

    /* the display will be the following:
     * 1  1  1  1  1
     * 1  1  1  1  1
     * 1  1  1  1  1
     * 1  1  1  1  1
     * 1  1  1  1  1 */
```

### Random Extension
This class is an extension to the random class, we implement a random for float, float2 and float4 type . There is a default value that are between 0 and 1.
```C#
    Random a = new random(Guid.NewGuid().GetHashCode()); 
    float f1 = a.NextFloat();
    float2 f2 = a.NextFloat2();
    float4 f4 = a.nextFloat4(10.0f,15.0f);
```

### Vector Operation

### Vector Reader