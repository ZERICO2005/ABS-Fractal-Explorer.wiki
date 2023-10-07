# FracExp Files

`.FracExp` files store Fractal metadata which can be opened in ABS-Fractal-Explorer.

## What are FracExp Files?

FracExp files are used to share Fractals with others. With the default key-binds, pressing `H` will save the current Fractal as a FracExp file. FracExp files will store a Fractals metadata, which includes coordinates, iterations, the Fractal ID number, the Type of Fractal, along with other parameters.

The files can store additional data such as the file creation time, and the authors name (The user must opt in for the authors information to be stored in the FracExp file). FracExp files are additionally capable of storing multiple Fractals, storing user-defined Fractal names and descriptions, and preforming file integrity checks.

## Opening FracExp Files
In Windows, one can associate `.FracExp` files with ABS-Fractal-Explorer by Right-Clicking on the file, then selecting `Open with -> Choose another app -> More apps -> Look for another app on this PC`, then after locating the `.exe` for ABS-Fractal-Explorer, one can select `Always use this app to open .FracExp files`. Afterwards clicking on a `.FracExp` file should automatically open it in ABS-Fractal-Explorer

When running ABS-Fractal-Explorer via the terminal, FracExp files can be passed in as additional arguments.

## History:
FracExp files used to just be a Struct binary file. At first it was just a 64bit hash to check for corruption followed by the parameters, but later it also included the ABS-Fractal-Explorer version number for future proofing. Afterwards it included a version number for the FracExp file itself, because it is possible that it may change and update at a different rate to the software itself. The first versions of the FracExp file were used between versions <Needs conformation> 1.0.3 - 1.0.5 before major changes to ABS-Fractal-Explorer broke their functionality.

The hashing function was _"extremely sophisticated"_ by preforming a few rounds of an algorithm similar to `hash += number; hash ^= number; hash = CircularShift(hash,5);`.

In the transition from version 1.0.8 to version 1.0.9 (2023/10/06), FracExp files would be rewritten to be human readable. The revision to the file format included capabilities to store multiple fractals and additional metadata such as the files creation time or author. Multiple 256bit hashes are used to detect different types of manual changes to the file. Prior to 1.0.9, there were plans to open multiple Fractals by passing multiple FracExp files into the terminal.

