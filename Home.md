Welcome to the shapes wiki!

> WARNING: i wrote this wiki when i was insane and sleep deprived. wiki rewriting in progress...

# Coloring

Before shapes and paths, colors! So the program knows what things means. Put colors for shapes on the far left edge. Put colors for paths on the far right edge. Put background colors in bottom edge. background colors will be ignore by the interpreter. Shape colors and path Colors can't have a color in common.

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/coloring.png)

# Shapes

There are soooooo many shapes! Shapes have sides. Shapes can be convex or concave. Shapes can be circular as well. Shapes can also have other shapes inside of them as holes. Words are hard so here are examples.

## Sides

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/sides.png)

## Circularness

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/circular.png)

## [Convex](https://en.wikipedia.org/wiki/Convex_polygon) or [concave](https://en.wikipedia.org/wiki/Concave_polygon)

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/convex-concave.png)

## Holes

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/holes.png)

## Niko Shape Notation

![](https://github.com/photon-niko/shapes/blob/main/wiki_assets/nsn.png)

As you can see, saying "concave four sided shape with a convex seven sided hole" every time, is not fun. 

Introducing, Niko Shape Notation (NSN)!

`{number of sides of shape} {is shape convex?}: {number of holes of shape}`

`{number of sides of shape} {is shape convex?}: {does the shape have any holes?}`

`{number of sides of shape} {is shape convex?}: {number of sides of first hole of shape} {is the first hole of shape convex?}, {number of sides of second hole of shape} {is the second hole of shape convex?}, ..., {number of sides of last hole of shape} {is the last hole of shape convex?}`

> 1 yes : 3 yes

Convex 1 sided shape with one convex 3 sided hole.

> 6 yes : 4 idk

Convex 6 sided shape with one 4 sided hole.

>  8 no : no

Concave 8 sided shape with no holes

> 7 no : yes

Concave 7 sided shape with more than zero holes

> 8 no : idk idk

Concave 8 sided shape with one any sided hole, convex or concave

> 6 yes : 3

Convex 6 sided shape with 3 holes 

> 6 yes : idk

Convex 6 sided shape with any number of holes

idk means it could be anything. If this answers "the number of holes", it means it could have any number of holes. If this answers "is shape convex?", the shape could be convex or concave.

> current wiki rewriting progress ^

# Path and Instruction pointer

Path connects shapes. By default, the Instruction pointer decides where to move by the following alfgotihtm:

 1. If this is start, go to only connecting shape.
 2. If not start, for every connecting point that is not where I came from, let p be the farthest path from the connecting point that I came from.
    1. for every shape connected with p, go to the nearest one
 3. If I can't go anywhere else but go back to where I am from, end program by dead end.

![1](https://github.com/photon-niko/shapes/blob/main/wiki_assets/mspaint_xPSqZmj3e5.png)
![2](https://github.com/photon-niko/shapes/blob/main/wiki_assets/mspaint_bMsZtDOqmEa.png)
![3](https://github.com/photon-niko/shapes/blob/main/wiki_assets/mspaint_0Qg2renkB9.png)
![4](https://github.com/photon-niko/shapes/blob/main/wiki_assets/mspaint_8vcyKzr19c.png)
![5](https://github.com/photon-niko/shapes/blob/main/wiki_assets/mspaint_BzndaDyZKJ.png)

# stack and data

there may or may not be (mostly likly there be) a global stack things get put into.

when i say stakc, unless specified otherwise, i am talking about The Global Stack

there are two data types: strings and numbers.

booleans are with numbers. false is 0, true is 1

there is noo easy way to print strings in Shapes :(

# Values

some shapes store values. default shape value is null basicly

# What shapes do

This might be th most important part

To make this easier. I will be using Niko Shape Notation.

> 1 yes : 3 yes

Convex circular shape with one convex 3 sided hole.

> 6 yes : 4 idk

Convex 6 sided shape with one 4 sided hole.

>  8 no : no

Concave 8 sided shape with no holes

> 7 no : yes

Concave 7 sided shape with more than zero holes

> 8 no : idk idk

Concave 8 sided shape with one any sided hole, convex or concave

> 6 yes : 3

Convex 6 sided shape with 3 holes 

> 6 yes : idk

Convex 6 sided shape with any number of holes

## Start

A convex circular shape with one three sided hole.

The program starts from here

There can be only one of this in a program. And it can only be connected to one thing.

## End 

1 yes : 4 yes

Ends the program.

## Junction

4 yes : no

Does nothing

## Number

5 yes : idk

value of this shape is the number of holes it has

pushes the number of holes the shape has to the global stack

## Basic stack discombabulating maybe idk

### Pop

6 no : no

pops top of stack and throws it away or eats it or something

### Dupe

3 yes : 3

copies top of stack and pushes it on to stack

### Length

2 no : no 

pushes length of gloabl stack on gloabl satac. *wow meta*

## Container

value of container is, well, value of container. value as in value that gets used by the control shape.

5 no : no

If container is empty, pop top of stack and put it in container. If contianer has something, push that on to stack and container is empty *sad contaainer noises*

## Control

3 yes : no

Instead of moving to other shape like normal, pop top of stak, and go to nearest shape with popped value. if there is none, just go to nearest shape with no value.

## Input Outptu

### Input

7 no : no

gets input with `<<<` and tries to convert it to int or float, if it isnt possible just dont convert it. and put it on stacc

7 no : 1 idk

read file as text file using the path at the top of the stack. pushes 0 to the stack if file is not found. pushes 1 to the stack if it cant read file as text

### Output

6 yes : no

pops top of stack and prints it out. if stacc empty, just print line

6 yes : 1

same with 6 yes : no but doesn't print new line

## Data conversion

### Check

4 yes : 5 yes

pops top of stack and pushes whether it's a number or not

### To string

4 no : no

Convert to string

### To num

4 no : 1

Try to convert to number

### To char

4 no : 2

pops value, if is string, pushes each char of string. if numm, push `chr(int(value))`

### Char to num

4 no : 3

if popped value is one length string push `ord(value)`, else puch back value

## Basically arithmatic

6 no : yes

pop a, pop b. pushes value depending by the number of holes it has, push:

| number of holes | operation |
|-----------------|-----------|
| 1               | a+b       |
| 2               | a-b       |
| 3               | a*b       |
| 4               | a/b       |
| 5               | a%b       |
| 6               | concat    |
| >6              | swap      |

sometimes the operation fails because of the non-mathcing data-types so it returns a and b to global stack

concat converts a and b to string and adds them as if `6 no : 1`

swap swaps a and b

## logical opeerations maybe i thikn


kinda like [arithmatic](https://github.com/PhotonNikko/shapes/wiki#basically-arithmatic), might push back popped values if data types dont match.

### gates

8 no : idk idk

pop 2 values

| number of side | python equivalent |
|----------------|-------------------|
| 1              | or                |
| 3              | not               |
| 4              | and               |

### compaerereererer

8 no : yes

| number of holes | operation |
|-----------------|-----------|
| 2               | <         |
| 3               | ==        |
| 4               | >         |

## mini stack

5 no : yes

pop value from global stack. 

if popped value is 0, pop value from mini stack and push it to global stack
if popped value is 1, pop value from global stack again and push it to mini stack.
if popped value is 2, push length of mini stack to global stack
else, just do nothing 

# Things to avoid

These are some things to avoid doing so computer don't think what you don't think. 

 1. Beveled corners. If you want computer to think it is not circular, make the corners sharp.
 2. connecting shapes on corners. This might make computer think a shae has more sides.

# Notes

## On the slowness of parsing

so slow, it's probably O(n^2)

This is most likely because of the part orf the parser trying to find whinch shape is connected to which. This might be able to be fixed by implementing a quadtree (i have no idea though) or another way to do it

### EDIT

Not slow anymore! The main branch is now super fast. See git history to see what I've done because I honestly don't know what I did.

## On file formats

Only works for .png files i think. havent tested others

## On my sanity 

I am very tired and a bit sleep deprived but im okay (maybe)