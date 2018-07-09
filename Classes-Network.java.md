# Network.java
## Fields
### `Simulation sim`
Contains a link to the Simulation instance (managing the simulation itself)
### `ArrayList<Road> roads = new ArrayList<Road>()`
Contains all Roads of the network.
### `ArrayList<RoundAbout> roundAbouts = new ArrayList<RoundAbout>()`
Contains all RoundAbouts of the network.
### `ArrayList<CrossRoad> crossRoads = new ArrayList<CrossRoad>()`
Contains all CrossRoads of the network.
### `int cellWidth=10, cellHeight=cellWidth`
Dimensions of a Cell in the simulation.

## Methods
- `Network(Simulation sim)` : constructor of the Network, create the whole network
- `void display()` : display the network in the terminal, and the vehicles
- `void renderBG(Graphics g)` : render the background (network cells) before simulation, save it in a BufferedImage
- `void render(Graphics g)` : render the vehicles at a given time
- `void evolve()` : change the state of each Cell with their `nextState` field
- `void computeEvolution()` : compute the next state of each Cell
- `void addRoadtoRoads(Road r)` : ?