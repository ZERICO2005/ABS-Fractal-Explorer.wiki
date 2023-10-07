This page is a compilation of information about Fractals.

# ABS-Fractals
## What are Fractal Families?
A Fractal Family refers to Fractals with the exact same ABS functions but different signage. The lower bits of the Formula ID control signage flips, while the higher bits control ABS Functions. Fractals that differ by only signage flips typically have similar properties or may be rotational duplicates of one another.
* Quadratic Fractals have 3 possible signage flips, forming a family size of 8.
* Cubic Fractals have 6 signage flips forming a family of 64.
* Quartics have 7 signage flips forming a family of 128.
* Quintics have 8 possible signage flips, forming a family size of 256.

## Quadratic ABS Fractals
Because there is only 256 Quadratic Fractals, they have been much easier to study and observe for patterns.

Each Quadratic Fractal family has a size of 8, and the family can either be asymmetrical or symmetrical. Asymmetrical families have 2 unique Fractals, each with 4 rotated duplicates included inside the family. Symmetrical families have 4 unique Fractals, the mirrored duplicate of each is also included within the family.

The Quadratic Fractals contain 42 asymmetrical, and 36 symmetrical Fractals. Doing the math `(42Asym * 4 + 36Sym * 2) = 240`, so are we missing 16 Fractals? An interesting quirk is that 40 asymmetrical, and 32 symmetrical Fractals have only one copy of their rotational duplicates, while 2 asymmetrical and 4 symmetrical Fractals have two copies of their rotational duplicates `(40Asym * 4 + 32Sym * 2) + (2Asym * 8 + 4Sym * 4) = 256`.
This anomaly arises because `(zr * zr + zi * zi)` will always be positive, and adding an ABS function outside won't change anything. The unnecessary ABS therefore doubles the times that 6 different Fractals appear.

See also:
* [75 Mandelbrot Variants](https://youtu.be/HeUpSzC1vzU) Video
* 75 Mandelbrot Variants [Conversion Table](https://github.com/ZERICO2005/ABS-Fractal-Explorer/wiki/75-Mandelbrot-Variants-Conversion-Table)

## Spotting Fractals within Fractals
Some Fractals contain other Fractals inside of them. Here are some methods for spotting them:
* Fractals can easily be found on the needle, they may even have the exact same coordinates as the Minibrots on the Mandelbrot set.
* Parts of a Fractal with a endless stream of bulbs converging towards the Imaginary or Real line is another way to look for other Fractals.
* One will have to go pretty close to the axis lines to get a good image of the Fractal. If you are far out from the axises, they could look distorted, or might not exist.
* On some Fractals I noticed a line of Fractals protruding from the bulb. Going closer to the axis lines showed more Fractals in a line.
* Using "dot patterns" is the other method that one can use to find additional Fractals.
	* The interior coloring is based off how close a point got to zero, and typically, the points that got pretty close to zero are the center of the Fractals, and the center of the bulbs protruding out of them.
	* To search for dot patterns, lower your iteration count, and look for some dots. If you see dots, turn up your iteration count.
		* If the dark spots get darker/sharper, then its likely converging towards the center of a Fractal. If you see more dots, you may be able to recognize the type of Fractal you are approaching.
		* If they dark spots don't start to dim or sharpen, and stay as more of a slightly dark blob, then it could mean a Fractal doesn't exist there. Turning up the iterations may confirm that the point has escaped.

If you would like a challenge, try finding how many Quadratic Fractals are contained within a singular Quadratic Fractal. There is [Four Fractals](https://youtu.be/gu1QfON0zxg) contained within the "Anchor" Fractal, can you find more?