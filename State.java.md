An abstract class representing a state of the software.
### Fields
- `Simulation simulation` : a link to the simulation.
- `static State currentState = null` : represents the current state of the software. It is a static field.
### Methods
- `State(Simulation simulation)` : constructor of the class, linking it to the simulation.
- `static void setState(State state)` : set the current state with `state`.
- `static State getState()` : returns the current state.
- `abstract void tick()` : abstract method, being call at each tick of the software.
- `abstract void tick(int n)` : abstract method, being call `n` times at each tick of the software.
- `abstract void render(Graphics g)` : abstract method, being call at each tick of the software to render its content on the `g` Graphics.
