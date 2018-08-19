Represents the core of the simulation. It is a Runnable class, meaning it runs a Thread, and is responsible to tick 60 times per second.
### Fields
- `Display display` : is the main window of the software.
- `String title` : the title of the window.
- `String versionID` : the ID of the version of the software.
- `int width, height` : the size of the window.
- `boolean running = false` : tells if the software is running, used to stop the Thread at the exit of the software.
- `BufferStrategy bs` : is the way graphical elements are prepared and then displayed on the screen.
- `Graphics g` : the main element on which all graphics are printed.
- `MouseManager mouseManager` : a link to the mouse manager.
- `KeyManager keyManager` : a link to the keyboard manager.
- `UIManager uiManager` : a link to the user-interface manager.
- `SimState simState` : the simulation state of the software.
- `MenuState menuState` : the menu state of the software.
### Methods
- `Simulation(String title, int width, int height)` : constructor of the Simulation, with given title and size.
- `void init()` : initialize the software : the log, the 3 managers (mouse, keys, UI) and the 2 states.
- `void tick(int n)` : tick the actual state `n` times in a 1/60 of second and the keyManager.
- `void render()` : main method rendering the graphics : manages the `BufferStrategy`, clear the screen, and then call `render()` on the actual state.
- `void run()` : main method of the `Thread`. It loops until closure of the software, ticking `render()` 60 times per second.
- `void start()` : starts the `Thread`.
- `void stop()` : stops the `Thread`.
### Getters and setters
Then the methods are only getters and setters for some fields.