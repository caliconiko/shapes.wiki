Welcome to the shapes wiki!

# Coloring

Before shapes and paths, colors! So the program knows what things means. Put colors for shapes on the far left edge. Put colors for paths on the far right edge. Put background colors in bottom edge. background colors will be ignore by the interpreter. Shape colors and path Colors can't have a color is common.

# Shapes

There are soooooo many shapes! Shapes have holes, and sides. Shapes can be convex or concave. Shapes can be circular as well. Holes can have sides too. Words are hard so here are examples.

![](https://github.com/PhotonNikko/shapes/blob/main/mspaint_05T9kKmi2h.png)
Circular shape with a hole

![](https://github.com/PhotonNikko/shapes/blob/main/mspaint_1no8DDAQeX.png)
Four sided shape with a four sided hole and a three sided hole

![](https://github.com/PhotonNikko/shapes/blob/main/mspaint_dCh6CMi1Bk.png)
Probably blobby enough to be circular cuz computer stupid

# Path and Instruction pointer

Path connects shapes. By default, the Instruction pointer decides where to move by the following alfgotihtm:

 1. If this is start, go to only connecting shape.
 2. If not start, for every connecting point that is not where I came from, let p be the farthest path from the connecting point that I came from.
    1. for every shape connected with p, go to the nearest one
 3. If I can't go anywhere else but go back to where I am from, end program by dead end.

![1](https://github.com/PhotonNikko/shapes/blob/main/mspaint_xPSqZmj3e5.png)
![2](https://github.com/PhotonNikko/shapes/blob/main/mspaint_bMsZtDOqmE.png)
![3](https://github.com/PhotonNikko/shapes/blob/main/mspaint_0Qg2renkB9.png)
![4](https://github.com/PhotonNikko/shapes/blob/main/mspaint_bMsZtDOqmE.png)
![5](https://github.com/PhotonNikko/shapes/blob/main/mspaint_BzndaDyZKJ.png)
