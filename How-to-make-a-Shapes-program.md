# Software

You can use any image creating software to make Shapes programs. You can use raster graphics or vector graphics software. Though I recommend using vector graphics software because it's mostly easier.

Raster graphics apps in no particular order:
* Krita
* GIMP
* Paint

Vector graphics apps:
* Inkscape
* Blender

# Tutorial

In this tutorial, I'm going to show you how to make a calculator in Shapes. I will be using Inkscape but you could use anything you want.

First, make layers for shapes, paths, and the background.

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_Kgec4H64Tt.png)

Choose some colors. There are a lot of nice ones on [Lospec](https://lospec.com/palette-list). I found a nice palette called [copper cut](https://lospec.com/palette-list/copper-cut)

Then, put the colors in the right place. Put shape colors in the left, path colors in the right, and background colors in the bottom. 

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_LRLm5rrQmR.png)

Make a start shape. Every shapes program must have this.

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_kjGyafpKAa.png)

Make an input shape to get the operation that will be done.

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_AO9dVFa3Ir.png)

Convert input.

The arrow shaped shape converts characters to their code. The rest subtracts 42 from the character code. The hexagon prints it.

This will convert `+` to 1, `-` to 3, `*` to 0, and `/` to 5. Which makes it easier to work with later.

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_nzwUUf1YRF.png)

Connect the shapes. The start shape must be connected to one shape and the program will just stop if it meets a [dead end](https://github.com/photon-niko/shapes/wiki/Parts-of-a-Shapes-program#paths-and-instruction-pointer).

When run, this will just get input and print the character code of the input subtracted by 42.

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_qgfcEyZiJA.png)

Make shapes for getting input numbers.

The swap shapes are there to keep the operation code on top of the stack.

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_5v3EdqGrwi.png)

Make shapes for branching. This is why I love Shapes. Branching actually shows up as branches.

The branch would move the instruction pointer to the first branch (from the top) if `+` is inputted, second branch if `-` is inputted, etc. 

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_7fiVO9RGvi.png)

Add shapes that do the operations. Put a pop shape, a swap shape, and an operation shape on each branch.

The pop shape is there because number shapes also push the number of holes it has, so we need to get rid of it. The swap shape is for ordering the operand properly so inputting `/`, 4, and 2, won't give you 0.5

The operation shape is different for each branch so it would actually do different things when different operations are chosen.

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_bgWsHcBG0v.png)

Make shapes for outputting the result and ending the program. The rectangles are junctions. They don't do anything besides moving the instruction pointer. Which is good for crossing paths.

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_dPWj6W9xok.png)

Tidy it up and add details. This is entirely optional but I like doing it.

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/inkscape_cTMW3lzAc2.png)

And ta-da! A calculator!

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/tutorial.png)

Here it is in action

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/calculator-tutorial/calculator-in-action.gif)

# Things to avoid

These are some things to avoid doing when making Shapes programs. Some times the parser would think some shapes are what they are not

* Beveled corners. If you want computer to think it is not circular, make the corners sharp.
* Too small shapes or too small image resolution. This could lead to the parser thinking they are entirely different shapes.