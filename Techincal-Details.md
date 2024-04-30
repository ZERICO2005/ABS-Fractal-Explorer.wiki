This page covers the technical details and limits of ABS-Fractal-Explorer.
# Maximum Zoom
Unfortunately, computers do not have infinite precision, and will eventually run out of decimal places when zooming in. There is a tradeoff to be made between speed and precision:
* Greater precision will allow one to zoom further at the expense of rendering speed.
* Lower precision will allow one to render faster and with higher quality at the cost of being limited in how far one can zoom in.

ABS Fractal Explorer supports multiple levels of precision from 32bit to 128bit floats. Their approximate maximum zoom is based on the smallest representable number greater than 1.0:
```
fp32:  ~10.0^5.7
fp64:  ~10.0^14.4
fp80:  ~10.0^17.7
fp128: ~10.0^32.5 (Although it is very slow to render with)
```
The CPU supports all precision levels while the GPU only supports fp32 and fp64.

Some GPU's can preform fp16 operations a bit faster than fp32 due to special hardware; but when the smallest representable number greater than 1.0 is around ~1.001 (1.0009765625), it quickly starts to become a major limiting factor. Resulting in an incredible maximum zoom of 10^1.8.

# Image Aspect Ratio
The central 1:1 square of radius `1.0 / 10.0^zoom` will always be visible no matter what aspect ratio the screen/window is. This can be helpful if you are wanting to take photos or screenshots because the center 1:1 square is guaranteed to be inside the picture/frame. If you are using a wide aspect ratio, extra pixels are added to the left and right sides of the screen; and if you are using a tall aspect ratio, the extra pixels are instead added to the top and bottom.

You can see a demonstration of how the aspect ratio calculation works when viewing the Mandelbrot Set. If you go to Real: -1.0, Imag: 0.0, and zoom in ~0.602 or log10(4). You will find a perfect circle with a radius of 1/2 that should touch the borders of the window. If you resize the window to various aspect ratios, the circle will not be cropped or go out of view.

***

See Also:
* [History and Development Trivia](https://github.com/ZERICO2005/ABS-Fractal-Explorer/wiki/History-and-Development-Trivia)
* [Settings List](https://github.com/ZERICO2005/ABS-Fractal-Explorer/wiki/Settings)