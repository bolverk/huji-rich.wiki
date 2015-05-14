#Introduction#
The previous version of huji-rich used two-dimensional Voronoi tessellations as its basic calculation. It was time to improve this, and move to three-dimensional calculations. For that end, the 3D subproject (located in the `source/3D` directory) was created.

The 3D subproject contains a general 3D Voronoi tessellation interface that is compatible with the rest of the application. It also contains a specific implementation by wrapping the [tetgen](http://wias-berlin.de/software/tetgen/) package. 

This document describes some of the considerations for the implementation.

#The public interface#
The rest of the huji-rich application access the 3D Voronoi package through a specific interface. This interface is located in `source/3D/GeometryCommon/Tessellation3D.hpp` as the abstract `Tessellation3D` class. The interface uses various general entities, all defined in `source/3D/GeometryCommon`:

* `Vector3D` - a simple implementation of a 3D vector
* `OuterBoundary3D` - a representation of a 3D box that defines the boundary of the tessellation.
* `Face` - a definition of a face of a 3D Voronoi cell. A face is a convex polygon.
* `Subcube` - The calculation requires the use of "Ghost Points" - points outside the 3D boundary. Ghost points can be located in one of 26 "subcubes". Imaging the 3D boundary replicated around the original box - 26 additional times. One time above the box, one time below the box, one time above and to the left of the box and so on - surrounding the box from all sides. Each of this replicated boxes is called a Subcube.

#Why not use any of the available 3D Voronoi implementations?#
There are numerous existing and very well written 3D Voronoi implementations. In fact, Tetgen, which we decided to use internally, is one such fine example. Why write another one?

Because of parallelization. We want to run the 3D tessellation on multiple cores, and for that we needed the concept of Ghost Points. We needed to calculate the Delaunay Triangulation first, then add these ghost points and calculate the Voronoi Tessellation of the original points and the ghost points. 

#`VectorRef`s and the `VectorRepository`#
Throughout the calculation we map vectors to other values. We wanted to use hash tables for this. Unfortunately, 3D vectors serve as lousy hash keys - hashing floating point values is a problem. So instead we've created a `VectorRepository` - a class that gives each vector a unique integer identifier. These vector references are very hashable.

The problem with the repository is that adding a new vector is an O(logN) operation, since the repository itself can't be a hash table, but is rather a tree structure (the standard `map` type). This may be an issue for further optimization.

#Hiding Tetgen#
We have decided we want to use Tetgen for implementation the Delaunay tessellation. However, we didn't want to limit ourselves to Tetgen, should a better implementation come along. For this we've created the `Delaunay` interface (defined in `sources/3D/Voronoi/Delaunay.hpp`) which hides the internal Delaunay implementation details. There's also a concrete implementation that wraps Tetgen, in the `TetGenDelaunay` class.

The Tetgen wrapper needs to access the `tetgen.h` header file, obviously. We didn't want to force our users to add this file to their include paths, so we used the quite handy [PIMPL idiom]("http://en.wikibooks.org/wiki/C%2B%2B_Programming/Idioms#Pointer_To_Implementation_.28pImpl.29")

#Ghost points#
There are several techniques to calculate Ghost Points. We decided to hide them in a `Ghostbuster` class (in `source/3D/Ghostbusters.hpp` and `source/3D/Ghostbusters.cpp`) that has several implementations:

* RigidWallGhostbuster - a ghost buster that intelligently picks the points that need to be ghosted, and makes the box behave like a 'rigid wall' - Voronoi cells will fill the entire 3D box exactly.* BruteForceGhostBuster - a ghost buster that just duplicates each point 6 times (one in each direction). The result is a rigid wall box. We used it mainly for testing.
* FullBruteForceGhostbuster - a ghost buster that duplicates each point 26 times (once for each subcube). It was used for testing.
* PeriodicGhostBuster - a ghost buster that assumes the 3D box is duplicated in all directions.

#From Delaunay to Voronoi#
We run two Delaunay triangulations on a group of points. The first one is used to calculate the Ghost Points. The second one is run on the original group of points and on the ghost points, and is later turned into the corresponding Voronoi Tessellation.

At first we thought we'll just use Tetgen's Delaunay Triangulation's ability, run it twice and convert the result to the Voronoi Tessellation ourselves. This is why you'll find the `DelaunayVoronoi` class (in `DelaunayVoronoi.hpp`). This class is incomplete and is entirely commented out, because we realized we can just use Tetgen's Voronoi calculations on the second run. So we've created the `TetGenTessellation` that implements the `Tessellation3D` interface.

Since we want the user to choose which Ghost busting technique to use, we've made it a template class: `TetGenTessellation<GhostBusterType>` . To instantiate, just choose your GhostBuster type.

#C++ considerations#
Due to various reasons, we didn't want to force C++11 compatibility - the program needs to compile on C++03 compliant compilers. We also use Boost, but don't want any of the Boost libraries - just the Boost headers. This forced us to make several concessions:

1. No `auto` variable definitions.
2. No `std::unordered_set` and `std::unordered_map`, as these were unavailable in C++03. Instead we use the Boost variants: `boost::unordered::unordered_set` and `boost::unordered::unordered_map`.
3. We also can't use `std::hash`, so we have the more verbose explicit references to our hash classes.
4. Strict `std::vector` requirements - In C++11, a does not need to be [CopyAssignable](http://en.cppreference.com/w/cpp/concept/CopyAssignable) to be placed in a vector. We used this in the `Face` class which is immutable, so it doesn't have a copy constructor. The C++03 `std::vector` requires CopyAssignable types, so in C++03 we made a `const` public data member non-const. This is ugly but necessary.
