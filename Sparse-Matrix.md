This project is separate in three files, the Sparse Matrix class, the Sparse Matrix reader and the program.
This project is used for multiply a sparse matrix by a vector. We use [Vector Reader](https://github.com/altimesh/hybridizer-basic-samples/wiki/Utils#vector-reader) to create some vector.

### Sparse Matrix class

SparseMatrix is a class that materialize a matrix, but it doesn't store the null number.  
This class have 3 attribut :  
- `data`: a float array that store all non null numbers.
- `indices`: a uint array that store the column number of each element second is the number of element on each line.
- `rows`: a uint array that store the number of non null number on each line since the begin of the matrix.

This class have two method:
- The first is a constructor that create a sparse matrix from a dictionary<uint, float> array .
- The second is `Laplacian_1D(uint rowsCount)` that return a laplacian sparse matrix, the parameter is the number of row( it's a square matrix).  

### Sparse Matrix Reader

This file regroup the method to create a sparse matrix from a .mtx file and it can only create a general, symmetric or skew-symmetric matrix. You can download some .mtx files [here](http://yifanhu.net/GALLERY/GRAPHS/search.html).  

the important function is `ReadMatrixFromFile(string filePath)` which return a dictionary<uint, float> array that can be used to create a sparse matrix.

### Program



<p> </p>  

<table ><tr><td width="230px">[[Shared Matrix]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Conjugate Gradient]]</td></tr></table>