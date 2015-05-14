#Introduction#
The previous version of huji-rich used two-dimensional Voronoi tessellations as its basic calculation. It was time to improve this, and move to three-dimensional calculations. For that end, the 3D subproject (located in the `source/3D` directory) was created.

The 3D subproject contains a general 3D Voronoi tessellation interface that is compatible with the rest of the application. It also contains a specific implementation by wrapping the [tetgen (http://wias-berlin.de/software/tetgen/)] package. 

This document describes some of the considerations for the implementation.

#The public interface#
The rest of the huji-rich application access the 3D Voronoi package through a specific interface. This interface is located in `source/3D/GeometryCommon/Tessellation3D.hpp` as the abstract `Tessellation3D` class. The interface uses various general entities, all defined in `source/3D/GeometryCommon`:

* `Vector3D` - a simple implementation of a 3D vector
* `OuterBoundary3D` - a representation of a 3D box that defines the boundary of the tessellation.
* `Face` - a definition of a face of a 3D Voronoi cell. A face is a convex polygon.
* `Subcube` - The calculation requires the use of "Ghost Points" - points outside the 3D boundary. Ghost points can be located in one of 26 "subcubes". Imaging the 3D boundary replicated around the original box - 26 additional times. One time above the box, one time below the box, one time above and to the left of the box and so on - surrounding the box from all sides. Each of this replicated boxes is called a Subcube.

#`VectorRef`s and the `VectorRepository`#
Throughout the calculation we map vectors to other values. We wanted to use hash tables for this. Unfortunately, 3D vectors serve as lousy hash keys - hashing floating point values is a problem. So instead we've created a `VectorRepository` - a class that gives each vector a unique integer identifier. These vector references are very hashable.

The problem with the repository is that adding a new vector is an O(logN) operation, since the repository itself can't be a hash table, but is rather a tree structure (the standard `map` type). This may be an issue for further optimization.

#Hiding Tetgen#
We have decided we want to use [Tetgen (http://wias-berlin.de/software/tetgen/)] for implementation the Delaunay tessellation. However, we didn't want to limit ourselves to Tetgen, should a better implementation come along. For this we've created the `Delaunay` interface (defined in `sources/3D/Voronoi/Delaunay.hpp`) which hides the internal Delaunay implementation details. There's also a concrete implementation that wraps Tetgen, in the `TetGenDelaunay` class.

The Tetgen wrapper needs to access the `tetgen.h` header file, obviously. We didn't want to force our users to add this file to their include paths, so we used the quite handy [PIMPL idiom ("http://en.wikibooks.org/wiki/C%2B%2B_Programming/Idioms#Pointer_To_Implementation_.28pImpl.29")]