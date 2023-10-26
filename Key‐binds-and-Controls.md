This page covers the default key-binds are in ABS-Fractal-Explorer, how to setup custom key-binds in ABS-Fractal-Explorer, along with importing custom key-binds with FracExpKB files.
# Default Key-binds and Controls:
	Primary:
		WASD: Panning/Moving
		E/Q: Zooming In/Out
		T/G: Increase/Decrease Maximum Iterations
		R: Reset Coordinates and Zoom
		Y: Open/Close Settings Panel
	Secondary:
		J/L: Change starting Z.real value
		I/K: Change starting Z.imag value
		U/O: Reset Z.real/Z.imag to 0.0
	Transformations:
		Left/Right: Rotate Fractal
		Up/Down: Stretch Fractal
		F: Reset transformations
	Fractal:
		Z: Change Fractal ID (0-1048575) (Type in number then press Enter)
		X: Change Fractal Type (2-5) (Quadratic-Quintic)
		C: View Julia Set
		V: Toggle starting Z value for Mandelbrot set
		H: Export Fractal Data (To the directory the EXE is located in)
		P: Take a screenshot (To the directory the EXE is located in)
	Cycling:
		[/]: Decrement/Increment by Formula ID
		-/+: Decrement/Increment by Fractal Family
	Rendering:
		;/': Decrement/Increment Super Sampling (Higher Quality)
		</>: Decrement/Increment Sub-Sampling (Faster Rendering)
		M: fp32 GPU Rendering (Max Zoom: ~10.0^5.7) (Fastest) 
		N: fp64 CPU Rendering (Max Zoom: ~10.0^14.4)
		B: fp80 CPU Rendering (Max Zoom: ~10.0^17.7)

# How to change Key-binds in ABS-Fractal-Explorer
Please be aware that custom key-binds are currently **not** available in public releases of ABS-Fractal-Explorer

In ABS-Fractal-Explorer v1.1.0 onwards, one can edit the key-binds in settings panel. The keys are color coded based on the function they preform.

To set a key-bind, select a function from the drop-down menu, then click on a key on the keyboard that you want to want to bind the function to. Afterwards you can press the `Bind function to key` button to update the key-bind.

A list of every function you can bind a key to can be found [here](https://github.com/ZERICO2005/ABS-Fractal-Explorer/wiki/Key%E2%80%90bind-Function-List). Please be aware that each function can only be bound to a **single** key, and that each key can only be bound to a **single** function.

![Key-bind editor](https://img.itch.zone/aW1nLzEzMzcxNzA5LnBuZw==/original/tLK4qy.png)

# FracExpKB Files
`.FracExpKB` files are used to share/transfer custom key-binds between different computers or other users. They can be exported from the settings panel.

One thing to be aware of is that some devices don't have a number pad, or some of the other keys from the ANSI QWERTY Keyboard Layout. The settings panel will also state how compatible your key-binds are.

The raw FracExpKB file may be edited in a text editor, but it is not recommended. Editing FracExpKB files can allow for one to add SDL_Scancodes not available through the keyboard graphic.

# Frequently Asked Questions

## Can I bind the Mouse Buttons?
The mouse buttons are not currently able to be bound to functions.

## Why can't I bind a Function/Key to multiple Keys/Functions?
Keys/Functions can't be bound to multiple Keys/Functions because of the way the key-binding feature were implemented. The functionality may be added in a future update.

## Can I export/save my key-binds?
Exporting/saving key-binds is currently not possible. It will be added in a future release of ABS-Fractal-Explorer with FracExpKB files.

## Is it possible to bind keys not shown on the Keyboard Graphic?
It is currently not possible to bind keys that are not shown on the Keyboard Graphic within ABS-Fractal-Explorer itself. They can be added by manually editing a FracExpKB file.

## Can I bind the FN key?
Unfortunately, the FN key does not register as a Keyboard Scan-code, it is handled internally by the keyboard so it can't be detected by the operating system.

## Why does the Print-Screen/System-Request key not work/register on the Keyboard Graphic?
The Print-Screen/System-Request key are likely improperly implemented in the code which may be why neither of them work.

The keys won't register under _SDL_SCANCODE_PRINTSCREEN_ or _SDL_SCANCODE_SYSREQ_, and it is possible that the issue could be fixed by switching to using _SDL_Keycodes_ in a future version.

## Can I bind the power button to a function?
**_YES_**

If your keyboard has a power button on it, it may or may not be able to generate a SDL_SCANCODE_POWER scancode. 

***

See Also:
* [Key-bind Function List](https://github.com/ZERICO2005/ABS-Fractal-Explorer/wiki/Key%E2%80%90bind-Function-List)
* [SDL2 Scancodes](https://wiki.libsdl.org/SDL2/SDL_Scancode)
* [Settings List](https://github.com/ZERICO2005/ABS-Fractal-Explorer/wiki/Settings)