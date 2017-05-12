The Newton fractal is a boundary set in the complex plane which is characterized by Newton's method applied to a fixed polynomial or transcendental function. We iterate this until we find a result or until we reach the "maxiter" : Z<sub>n+1</sub> = (2 Z<sub>n</sub><sup>3</sup> + 1) / 3 Z<sub>n</sub><sup>2<sup>

To begin, we compute the Newton Fractal on a grid who got to [-1.5, 1.5] in the x-axis and [-1.5, 1.5] in the y-axis, we use some constant to compute this easier.

```C#
  const int maxiter = 1024; //nb max of iteration 
  const int N = 2048; // nb pixel of a image side
  const float fromX = -1.5f; // translation of the X coordinate to correspond to the grid
  const float fromY = -1.5f; // translation of the Y coordinate to correspond to the grid
  const float size = 3.0f; // size of axes.
  const float h = size / (float)N; // multiplicative constant to set a pixel on the grid
  const float tol = 0.0000001f; //tolerance between the result and the exact value
```
We also create a static wrapper object to use it in every function without passing it through the parameters.

```C#
  private static dynamic wrapper;
```


**The result is the following (darker the color is, faster it converge) :**  
<img alt="newton fractal" src ="https://img4.hostingpics.net/pics/274810newton.png" align="middle">

<p> </p>  

<table ><tr><td width="230px">[[Sobel]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Naive Matrix]]</td></tr></table>