Represents a cell of a road, round-about or crossroad.
### Fields
- `boolean isOccupied` : tells if the cell is occupied by a `Vehicle`.
- `int isOccupiedNext` : tells the next state of the cell.
- `Cell inCell` : link to the cell coming in this one (e.g. road entrance).
- `Cell previousCell` : link to the previous cell on the road.
- `Cell nextCell` : link to the next cell on the road.
- `Cell outCell` : link to the cell going out of the road (e.g. road exit).
- `Vehicle vehicle` : link to the `Vehicle` in this cell.
- `String roadName` : contains the name of the actual road.
- `int position` : contains the index of the cell on its road (0=start).
- `int typeOfRoad` : contains the type of the road.
- `double x, y` : the x and y position of the cell on screen (display only).
- `boolean isUnderground` : tells if the cell is underground, and thus shouldn't display its vehicle (display only).
### Methods
- `Cell()` : default constructor of the class.
- `Cell(String name)` : constructor of the class with the name of the road.
- `void evolve()` : update the state of the cell with the `isOccupiedNext` field.
- `void display()` : display the cell on the terminal.
### Getters and setters
Then the methods are only getters and setters for some fields.