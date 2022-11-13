### Table Of Content

- User-Interface and Usage
- Console Console Console
- Coordinates, Containers and Linear-Grapher
- Parser, Scanner and `Input String`
- Development and Contribution

---

### User-Interface and Usage

<todo mention graph>
<todo mention coordinate table>
<todo mention plotting>

Usage is pretty straight forward; You can interact with the `linear-grapher` by **inputting** commands. 

Listed below are given set of commands:
<this is still work in progress; I am adding this for my own reference>
|command|Details|
|-------|-------|
|`add (x,y)`| add the coordinate `(x,y)` to the **table**|
|`remove <id>`|remove the coordinate with the given `<id>`|
|`plot (x,y) (a,b) (c,d) (e,f)`|plot coordinates to the **graph**|
|`plot <id>`|plot coordinate referenced by the `<id>` to the **graph**|
|`plot y=2x`|plot equation to the **graph**|

<todo add some pics here>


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