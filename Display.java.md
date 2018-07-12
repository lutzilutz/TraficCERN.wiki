Class containing the frame and the canvas.
### Fields
- `JFrame frame` : the only `frame` of the software
- `Canvas canvas` : the `canvas` on which all prints are done
- `String title` : title of the `frame`
- `int width, height` : dimensions of the `frame`
### Methods
- `Display(String title, int width, int height)` : constructor of the class
- `void createDisplay()` : generate the `frame`, all options, and the `canvas`
- `Canvas getCanvas()` : getter for the `canvas`
- `JFrame getFrame()` : getter fot the `frame`