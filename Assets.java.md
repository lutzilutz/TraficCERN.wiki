Static class containing all data, graphics and sounds.
### Fields
- `int buttonW = 110, buttonH = 34` : dimensions of buttons
- `int buttonXStart = 20, buttonYStart = 30` : upper-left corner of the beginning of the buttons
- `int buttonSpacing = 10` : spacing between buttons
- `Color bgCol = new Color(50,50,50)` : color of the background
- `Color textCol = new Color(250,250,250)` : color of text and hovered buttons
- `Color idleCol = new Color(150,150,150)` : color of not hovered buttons
- `Font normalFont = new Font("Arial", Font.PLAIN, 12)` : font used for buttons and text
- `BufferedImage pauseIdle, pauseActive, playIdle, playActive, fastIdle, fastActive, fastFastIdle, fastFastActive` : all images for buttons
### Methods
- `void init()` : loads all images in their respective BufferedImage