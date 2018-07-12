It is the same object as `UITextButton` but with image displayed instead of text. It can contains two pairs of images if the button should change when clicked (as the famous play/pause button, switch between play and pause).
### Fields
- `BufferedImage imgIdle1, imgActive1, imgIdle2, imgActive2` : the pairs (not hovered, hovered) of images, if two pairs, then display switch between 1 and 2 when clicked
- `ClickListener clicker` : a link to the current `ClickListener`
- `boolean isActivable = true` : tells if the button is activable, _id est_ clickable
- `boolean isVisible = true` : tells if the button is displayed (useful for sub-buttons)
- `boolean oneMode = true` : tells if the button as only one mode, or two
- `boolean isMode1 = true` : tells the current mode, 1 or 2
### Methods
- `UIImageButton(float x, float y, int width, int height, BufferedImage imgIdle, BufferedImage imgActive, ClickListener clicker)` : constructor for only one pair of images (no second mode)
- `UIImageButton(float x, float y, int width, int height, BufferedImage imgIdle1, BufferedImage imgActive1, BufferedImage imgIdle2, BufferedImage imgActive2, ClickListener clicker)` : constructor for two pairs of images (mode 1 or 2)
- `void tick()` : the tick method, being called at each step of time
- `void render(Graphics g)` : the render method, renders the button and its image
- `void onClick()` : called when button is clicked
- `void switchMode()` : switch between mode 1 and 2
- `void setVisible(boolean isVisible)` : setter for `isVisible`
- `void switchActivable()` : `switch the `isActivable` value
- `void setActivable(boolean isActivable)` : setter for `isActivable`