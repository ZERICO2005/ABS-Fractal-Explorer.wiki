`.FracExp` files store Fractal metadata which can be opened in ABS-Fractal-Explorer.

![ABS-Fractal-Data-256x256](https://github.com/ZERICO2005/ABS-Fractal-Explorer/assets/71151164/0eb282ca-ac6c-4a34-beab-a50e872f33a1)

# What are FracExp Files?

FracExp files are used to share Fractals with others. With the default key-binds, pressing `H` will save the current Fractal as a FracExp file. FracExp files will store a Fractals metadata, which includes coordinates, iterations, the Fractal ID number, the Type of Fractal, along with other parameters.

The following functionality is not currently available, and will be added in a future update: 
~~The files can store additional data such as the file creation time, and the authors name (The user must opt in for the authors information to be stored in the FracExp file). FracExp files are additionally capable of storing multiple Fractals, storing user-defined Fractal names and descriptions, and preforming file integrity checks.~~

It is not recommended to manually edit a raw FracExp file unless you know what you are doing.

# Opening FracExp Files
In Windows, one can associate `.FracExp` files with ABS-Fractal-Explorer by Right-Clicking on the file, then selecting `Open with -> Choose another app -> More apps -> Look for another app on this PC`, then after locating the `.exe` for ABS-Fractal-Explorer, one can select `Always use this app to open .FracExp files`. Afterwards clicking on a `.FracExp` file should automatically open it in ABS-Fractal-Explorer

When running ABS-Fractal-Explorer via the terminal, FracExp files can be passed in as additional arguments.

***
See Also:
* [FracExpKB](https://github.com/ZERICO2005/ABS-Fractal-Explorer/wiki/Key%E2%80%90binds-and-Controls#fracexpkb-files) key-bind files
* [FracExpConfig](https://github.com/ZERICO2005/ABS-Fractal-Explorer/wiki/FracExpConfig-Files) config files