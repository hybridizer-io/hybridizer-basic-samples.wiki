**The Sobel operator** is used in image processing and computer vision, particularly within edge detection algorithms where it creates an image emphasising edges.

For this example with use this image (with this sample only black and white images work):  
![lena](https://github.com/altimesh/hybridizer-basic-samples/blob/master/HybridizerBasicSamples/2.Imaging/Sobel/Sobel/lena512.bmp?raw=true "Lena")

Firstly, we read the image and create an result image with the same size, we also create 3 1D byte vectors to convert the image and easily compute it.

```C#
  Bitmap baseImage = (Bitmap)Image.FromFile("lena512.bmp");
  int height = baseImage.Height, width = baseImage.Width;
  Bitmap resImage = new Bitmap(width, height);

  byte[] outputPixelsC = new byte[width * height];
  byte[] inputPixels = new byte[width * height];
  byte[] outputPixels = new byte[width * height];  
```
After we need to convert the image into the vector,we use the function `ReadImage()`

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

Like previous examples create and initialize the hybrunner et wrapper object to compute device code.

```C#
  HybRunner runner = HybRunner.Cuda("Sobel_CUDA.dll").SetDistrib(20, 256);
  dynamic wrapper = runner.Wrap(new Program());
```

Now we can launch the `ComputeSobel()` function which get the EntryPoint attribut without forgetting to time the computing.

```C#
  wrapper.ComputeSobel(outputPixels, inputPixels, width, height);

  watch.Start();
  ComputeSobel(outputPixelsC, inputPixels, width, height);
  watch.Stop();
```

Then, we can save the image.

```C#
  SaveImage("lena-sobel.bmp", outputPixels, width, height);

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