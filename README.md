# Maze

Implementation of the Maze project.

## Part 1. Implementation of the Maze project

You need to implement a Maze program that can generate and render perfect mazes and caves:
- The program must be developed in C language
- When writing a program, you must use the standard code writing style for the selected language
- The program code must be located in the src folder
- The program must be built with Makefile which contains standard set of targets for GNU-programs: all, install, uninstall, clean, tests. Installation directory could be arbitrary, except the building one
- The program should implement a console-based user interface
- The program has an option to load the maze from a file, which is set in the format described [above](#maze-description)
- Maximum size of the maze is 50x50
- The loaded maze must be rendered on the screen in the console in pseudo-graphics
- "Wall" thickness is 1 character
- The size of the maze cells themselves is calculated so that the maze occupies the entire field allotted to it.

## Part 2. Generation of a perfect maze

Add the ability to automatically generate a perfect maze. \
A maze is considered perfect if it is possible to get from each point to any other point in exactly one way.
- You must generate the maze according to **Eller's algorithm**
- The generated maze must not have isolations and loops
- Prepare full coverage of the perfect maze generation module with unit-tests
- The user enters only the dimensionality of the maze: the number of rows and columns
- The generated maze must be saved in the file format described [above](#maze-description)
- The created maze should be displayed on the screen as specified in the [first part](#part-1-implementation-of-the-maze-project)

## Part 3. Solving the maze

Add the ability to show the solution to _any_ maze currently shown on the screen:
- The user sets the starting and ending points
- The route, which is the solution, must be displayed with "a line" 1 character thick, passing through the middle of all the cells in the maze through which the solution runs.
- The color of the solution line must be different from the color of the walls, and the field
- Prepare full coverage of the maze solving module with unit-tests