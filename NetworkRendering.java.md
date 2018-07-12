Static class (_id est_ no instance is created) in charge of rendering the network. The two main methods are : `render()` and `renderAllBGs()`.

- `renderAllBGs()` is called at initialization of the network. It uses `renderBG()` to render all possible background (regarding the display buttons). After rendering all road elements, `renderBG()` uses `renderIDs()` if needed and then `renderButtonsHeader()`.
- `render()` is called for each frame. It renders the vehicles with `renderVehicles()`, then the informations (step, time, speed) with `renderInformations()`, and finally the x,y position of each element for debug purpose with `renderElementCenter()`.

## Methods
### One-time methods
- `void renderAllBGs(Network n, BufferedImage[] backgrounds)` : calls `renderBG()` with all possible combinations of displays for the network `n`. All these backgrounds are printed on the array `backgrounds`.
- `void renderBG(Network n, Graphics g, boolean drawColors, boolean drawWire, boolean drawRoadID)` : renders the network `n` according to `drawColors`, `drawWire` and `drawRoadID` on the graphics `g`
- `void renderIDs(Network n, Graphics g)` : renders the IDs of the road elements of the network `n` on the graphics `g`
- `void renderButtonsHeader(Network n, Graphics g)` : renders the header of each buttons group (controls, speed, visuals)
### Every-frame methods
- `void render(Network network, Graphics g)` : calls the other methods for the network `n` and the graphics `g`
- `void renderVehicles(Network n, Graphics g)` : renders the vehicles of the network `n` on the graphics `g`
- `void renderElementCenter(Network n, Graphics g)` : renders the center of all road elements on the graphics `g` (debug purpose)
- `void renderInformations(Network n, Graphics g)` : renders the informations of the simulation (step, time, speed) of the network `n` on the graphics `g`
- `void display(Network n)` : displays the network `n` in the terminal (limited method)