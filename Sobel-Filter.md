**The Sobel operator** is used in image processing and computer vision, particularly within edge detection algorithms where it creates an image emphasising edges.

For this example with use this image (with this sample only grey level images work -- 1 byte pixels):  
![lena](https://github.com/altimesh/hybridizer-basic-samples/blob/master/HybridizerBasicSamples/2.Imaging/Sobel/Sobel/lena512.bmp?raw=true "Lena")

As for [[Mandelbrot]], in this sample we operate on linear storage (1D array) to apply Sobel filter, distributing work on a 2D grid. We therefore distributed work this way: 

```C#
        [EntryPoint]
        public static void ComputeSobel(byte[] outputPixel, byte[] inputPixel, int width, int height, int from, int to)
        {
            for (int i = from + threadIdx.y + blockIdx.y * blockDim.y; i < to; i += blockDim.y * gridDim.y)
            {
                for (int j = threadIdx.x + blockIdx.x * blockDim.x; j < width; j += blockDim.x * gridDim.x)
                {
                    int pixelId = i * width + j;

                    int output = 0;
                    if (i != 0 && j != 0 && i != height - 1 && j != width - 1)
                    {
                        byte topl = inputPixel[pixelId - width - 1];
                        byte top = inputPixel[pixelId - width];
                        byte topr = inputPixel[pixelId - width + 1];
                        byte l = inputPixel[pixelId - 1];
                        byte r = inputPixel[pixelId + 1];
                        byte botl = inputPixel[pixelId + width - 1];
                        byte bot = inputPixel[pixelId + width];
                        byte botr = inputPixel[pixelId + width + 1];

                        output = ((int)(topl + 2 * l + botl - topr - 2 * r - botr) +
                                        (int)(topl + 2 * top + topr - botl - 2 * bot - botr));
                        if (output < 0)
                        {
                            output = -output;
                        }
                        if (output > 255)
                        {
                            output = 255;
                        }

                        outputPixel[pixelId] = (byte)output;
                    }
                }
            }
        }
```



Firstly, we read the image and create an result image with the same size, we also create three 1D byte vectors to convert the image and compute the filter on it.

```C#
  Bitmap baseImage = (Bitmap)Image.FromFile("lena512.bmp");
  int height = baseImage.Height, width = baseImage.Width;
  Bitmap resImage = new Bitmap(width, height);

  byte[] outputPixelsC = new byte[width * height];
  byte[] inputPixels = new byte[width * height];
  byte[] outputPixels = new byte[width * height];  
```

We also need to convert the image into a byte vector (here a naive approach using the blue component):

```C#
  ReadImage(inputPixels, baseImage, width, height);

  public static void ReadImage(byte[] inputPixel, Bitmap image, int width, int height)
  {
      for (int i = 0; i < height; ++i)
      {
          for (int j = 0; j < width; ++j)
          {
              inputPixel[i * height + j] = image.GetPixel(i, j).B;
          }
      }
  }
```

Like previous examples create and initialize the hybrunner and wrapper objects to invoke device code.

```C#
  HybRunner runner = HybRunner.Cuda("Sobel_CUDA.dll").SetDistrib(20, 256);
  dynamic wrapper = runner.Wrap(new Program());
```

Now we can launch the `ComputeSobel()` function which get the EntryPoint attribute.

```C#
  wrapper.ComputeSobel(outputPixels, inputPixels, width, height, 0, height);
```

Finally, we can save the image.

```C#
  SaveImage("lena-sobel.png", outputPixels, width, height);

  public static void SaveImage(string nameImage, byte[] outputPixel, int width, int height)
  {
      Bitmap resImage = new Bitmap(width, height);
      int col = 0;
      for (int i = 0; i < height; ++i)
      {
          for (int j = 0; j < width; ++j)
          {
              col = outputPixel[i * height + j];
              resImage.SetPixel(i, j, Color.FromArgb(col, col, col));
          }
      }

      //store the result image.
      resImage.Save(nameImage, System.Drawing.Imaging.ImageFormat.Png);
  }
```

**The result is the following :**  
![lena sobel](https://github.com/altimesh/hybridizer-basic-samples/blob/master/HybridizerBasicSamples/2.Imaging/Sobel/Sobel/lena-sobel.bmp?raw=true "Lena Sobel")

<p> </p>  

<table ><tr><td width="230px">[[Printf]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Newton Fractal]]</td></tr></table>