# How to Compile (Windows Vista 32bit)
(2024, March 2nd)

This is a very rough guide on how to compile ABS-Fractal-Explorer v1.0.2 on a Windows Vista 32bit system. You will also need an internet connection.

## 0. Recommended Software
7-Zip: https://7-zip.org
<br>Very handy for unzipping/extracting files. Latest version works on Windows Vista 32bit

Notepad++ (6.2.3): https://notepad-plus-plus.org/downloads/
<br>A decent text editor that supports syntax highlighting. Most recent version won't work, but version 6.2.3 does work on Windows Vista 32bit. Not sure if Version 7.X.X or later works

## 1. MinGW Setup
This is the original MinGW, **not** MinGW64. To download, go to the link mentioned in the Wikipedia page https://en.wikipedia.org/wiki/MinGW, which is osdn.net/projects/mingw at the time of writing. The website may take awhile to respond, you may have to reload the webpage, or go back to it later if you can't connect. You go through the download steps and install it, then you wait awhile for everything to download from the same slow to respond website.

Once you are in the MinGW Installation Manager, select `Basic Setup` on the far left, then Right-Click and `Mark for Installation` the following items: `mingw-developer-toolkit-bin`, `mingw32-base-bin`, `mingw32-base-bin`, `mingw32-gcc-g++-bin`, and `msys-base-bin`.

## 2. Path/Environment Variables
Go to something like `C:\MinGW\bin` in Command Prompt as an Admin, and then run `mklink make mingw32-make.exe`.
Follow these directions `Start --> Computer --> Right Click --> Properties --> Advanced System Settings --> Advanced --> Environment Variables`, Then click on `Environment Variables`, afterwards click on the row that says `Path` under `System variables` and click `Edit`. You will see some dialog box, go to the end of it, which might display something like `;%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\`, type `;C:\MinGW\bin` at the end of it.

Not sure what to do next, so I will add it in later.