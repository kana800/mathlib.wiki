### User-Interface and Usage

<todo mention graph>
<todo mention coordinate table>
<todo mention plotting>

#### Console Representation

The **coordinates** of the **console** are represented as mentioned below:

```cpp
   tlft   tmid    trgt
   x----------------x
   |       mm       |
   x----------------x
   blft   bmid    brgt
---
tlft -> top left point
tmid -> top mid point
trgt -> top right point
---
mmid -> mid point
---
blft -> bot left point
bmid -> bot mid point
brgt -> bot right point
---
``` 

The **graph** will be **plotted** according to the following **coordinates**. The origin of the **graph** will stand at the point `mmid` and lines will be **plotted/drawn** according to the `XRANGE` and `YRANGE` mentioned in `lineargrapher.h`. The **coordinates** are configured according the size of the console. Check out the function `InitConsoleCoordinates(COORD winsize)`.

The function `InitConsole()` *creates* the console and *initialize* all the necessary variables and the main entry point of the `linear grapher` is the `MainConsole()`. The flowchart below explain algorithm for the `MainConsole()`

<p style="text-align: center" align="center">
  <img src="https://github.com/kana800/mathlib/blob/main/lineargrapher/.images/mainconsole.png" alt="main console">
  <p align="center">
	Quick overview of the MainConsole() algorithm.
  </p>
</p>



---

#### Graph

The graph *drawing* process is handled by the function `drawGraph(COORD winSize)` in `lineargrapher.c`; 

As mentioned about the ranges for the graph are determined by `XRANGE` and `YRANGE`; There are several problems that need to be tackle when dealing with something like this.

- What would happen if the console size is too big and the since the `XRANGE` and `YRANGE` are small wouldnt this make the **graph** drawn much smaller ?
- What would happen if the user changes the size of the console ?

#### User-Input



---



### Coordinates, Containers and Linear-Grapher

- Coordinate Structure:
```c
coord_t {
	int x;
        int y; 
};
```
This structure holds the coordinates;

- Coordinate Container:
```c
coordcontainer_t {
	coord_t * data; /*points to the coordinate data*/
	struct CoordContainer* next; /*points to the next struct*/
}
```

Coordinate Container is custom data structure that holds all the 
coordinates that the user inputs to the system. 

The **coordinate container** will imitate a **singly linked list**. 
This will allow me to control the size of the data structure the way I prefer.

<details>
<summary>Why not use Variable Length Array ?</summary>

> I simply don't know how many `coord_t` struct the user is going to input
the grapher and `copying` and `allocating` memory again and again when a
certain size limit is reached.

> One option is to let the user input the number of **coordinates** that they
are going to input at the start.

- [More about VLA](https://blog.joren.ga/vla-pitfalls)
- [Notes on VLA and other DS]()
</details>

- Global Container:
The size of the `coordcontainer_t` will be **tracked** by the 
linear grapher `GlobalContainer`. 

```c
GlobalContainer {
	coordcontainter_t* HEAD;
	int size;
} glbcontainer_t;
```

#### Adding a Coordinate to the Container

When user adds a coordinate through the `addcoordinate` (`lineargrapher.h`);
The `CreateCoordinateContainer` in `coordcontainer.h` will create a `coord_t`
typed coordinate and allocate memory for it.

<p style="text-align: center" align="center">
  <img src="https://github.com/kana800/mathlib/blob/main/lineargrapher/.images/addcoordinateflow.png" alt="adding coordinates">
  <p align="center">
	visual representation of the coordinate <i>adding</i> process.
  </p>
</p>

<todo Removing coordinate from the container>

### Parser, Scanner and `Input String`

To add the coordinates to the table; I thought of getting the user input and then **parse** input and call the appropriate function. For example if `add (4,3)` was the inputted by the user. It will _add the coordinate_ `(4,3)` _to the table_ 


---