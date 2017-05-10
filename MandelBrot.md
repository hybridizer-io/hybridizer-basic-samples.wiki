**The Mandelbrot set** is a set of complex numbers for which the function f(z) = z<sup>2</sup> + c does not diverge when iterated from z = 0.

To begin, we compute the mandelbrot on a grid who got to [-2.0, 2.0] in the x-absis and [-2.0, 2.0] in the y-absis, we use some constant to compute this easier.
```C#
  const int maxiter = 256; //nb max of iteration 
  const int N = 1024; // nb pixel of a image side
  const float fromX = -2.0f; // translation of the X coordinate to correspond to the grid
  const float fromY = -2.0f; // translation of the Y coordinate to correspond to the grid
  const float size = 4.0f; // size of axes.
  const float h = size / (float)N; // multiplicative constant to set a pixel on the grid
```


**The result is the following:**

<img src="https://img15.hostingpics.net/pics/461243mandelbrot.png">

<p align="right"> [[Home]]</p>