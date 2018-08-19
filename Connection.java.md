Represents a connection in a road at its `position`. It implements the `Cloneable` interface.
### Fields
- `String name` : name of the road having a connection.
- `int position` : position in the road where is the connection.
### Methods
- `Connection(String name, int position)` : constructor of the class.
- `Connection clone()` : returns a Connection that is a clone of the instance.
- `void print()` : overrides `System.out.print()` to display the fields.
- `void println()` : overrides `System.out.println()` to display the fields.
### Getters and setters
Then the methods are only getters and setters for `name` and `position`.