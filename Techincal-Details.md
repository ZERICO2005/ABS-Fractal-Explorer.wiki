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

# Image Aspect Ratio
The central 1:1 square of radius `1.0 / 10.0^zoom` will always be visible no matter what aspect ratio the screen/window is. This can be helpful if you are wanting to take photos or screenshots because the center 1:1 square is guaranteed to be inside the picture/frame. If you are using a wide aspect ratio, extra pixels are added to the left and right sides of the screen; and if you are using a tall aspect ratio, the extra pixels are instead added to the top and bottom.

You can see a demonstration of how the aspect ratio calculation works when viewing the Mandelbrot Set. If you go to Real: -1.0, Imag: 0.0, and zoom in ~0.602 or log10(4). You will find a perfect circle with a radius of 1/2 that should touch the borders of the window. If you resize the window to various aspect ratios, the circle will not be cropped or go out of view.

# Previous Fractal Engines
## Scratch
I created my first fractal on May 21st 2021 in Scratch. I later developed the Scratch project into a [Mandelbrot Fractal Explorer](
https://scratch.mit.edu/projects/527482985/). It has 10 different fractals to explore. Scratch however is not the fastest for rendering Fractals, there was a reason I included a digit for hours in the timer.

![Scratch Demo](https://github.com/ZERICO2005/ABS-Fractal-Explorer/assets/71151164/2983ba70-01ec-462d-9cee-567d0299e0d7)

## JavaScript
JavaScript was significantly faster than Scratch, but was a bit more complicated. Since I couldn't figure out how to get an image to display, I printed a long list of numbers for the image data instead. I would then use Scratch to convert the list of numbers into an image as shown in this [video](https://youtu.be/cbsztdYy97U?si=RNTTA6YlNkRTvDnO).

Later on I was able to get the fractal to render into a canvas. Where I rendered some fractals at 8192x6144 1024i.
## Java
Java was used to render the [75 Mandelbrot Variants](https://youtu.be/HeUpSzC1vzU?si=9Bq7lSvvK7BFDrBr) video using CPU multi-threading. I did not know how to save images at the time, so I took screenshots of the output window. Over time I added more features, such as saving images and rendering video sequences. The Java Fractal Engine was also used to test experimental rendering techniques.
## C++
I started to learn how to code in C++/C by porting the Fractal rendering code from Java. The code was roughly ~1.4x faster than Java if I recall correctly.
## OpenGL
C++ and OpenGL were used to render the [330 Cubic Fractals](https://youtu.be/NDi_4DVy8-E?si=hxtB2bwAqwMlTng7) video. The GPU was significantly faster at rendering Fractals, however it was a bit painful to code. It took me a very long time before I could get OpenGL to be setup properly in Visual Studio 2019. After awhile I found some "Ray Tracing" demo that I was able to repurpose into a Fractal renderer. I understood zero of the OpenGL code, the tutorials didn't really help at all, like why do I need to render triangles to display a 2D image?

I had to split the high quality renders into 144 pieces otherwise OpenGL would crash. The morphs did not have to be split since they were rendered at lower quality. I predicted the video would take anywhere from 20-120 hours to render, so I let my PC run during the night. I then would wake up to the surprise that OpenGL crashed through the night. A few of the morph transitions effectively blew up to infinity, which meant that the portion of the screen taken up by the interior parts of the fractal went up too, meaning more pixels to be rendered at the full 4096 iterations causing OpenGL to crash. So now I had to split the image into 2 before going to bed which slowed down rendering by 30%. All the frames of the video rendered in a combined 28.8 hours.

I gave up with linking libraries and headers in C++ so I did the text overlays in Java where importing stuff was comparatively trivial. Other than a few renders the OpenGL engine was not used often as it was too hard to modify the OpenGL back-end code I did not understand.
## OpenCL
I wanted to make a proper Fractal Exploration application that anyone could download. So I coded up a CPU renderer recycling the Engine used for [Super Sweeper 0.77.0 Windows Edition](https://youtu.be/coVxjzWJ1ko?si=MArTX-gWdpxD6K5a), which already had SDL2 setup to display a byte array image. I then wanted more speed so I looked back into GPU rendering where I learned about OpenCL. OpenCL was straightforward and easy compared to OpenGL. Because of GPU acceleration, ABS-Fractal-Explorer runs great even on my decade old laptop with its Intel HD 4000.

I mainly coded in features without thinking about how everything would connect together. So now I have to refactor a bunch of things. The diagram below is from August 27th 2023 when I was coding ABS-Fractal-Explorer version 1.0.4. Based on version 1.0.8, version 1.1.0 will probably release with a similar structure. Current goals for version 1.0.9 are to get asynchronous threads (So I/O and rendering can happen independently), and to properly integrate Dear ImGUI into the UI instead of having it in a separate window.

![image](https://github.com/ZERICO2005/ABS-Fractal-Explorer/assets/71151164/f6290c6e-add9-44c3-9e1e-082b79bd4d53)
