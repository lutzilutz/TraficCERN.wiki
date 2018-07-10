### Fields
- `boolean leftPressed` : store if left mouse button is pressed
- `boolean rightPressed` : store if right mouse button is pressed
- `int mouseX` : store `x` position of mouse pointer on screen
- `int mouseY` : store `y` position of mouse pointer on screen
- `UIManager uiManager` : store link to the `UIManager`
### Methods
- `MouseManager()` : constructor
- `void setUIManager(UIManager uiManager)` : setter for `uiManager`
- `boolean isLeftPressed()` : getter for `leftPressed`
- `boolean isRightPressed()` : getter for `rightPressed`
- `int getMouseX()` : getter for `mouseX`
- `int getMouseY()` : getter for `mouseY`
- `void mousePressed(MouseEvent e)` : called when mouse button is pressed. Store pressed buttons with `leftPressed` and `rightPressed`
- `void mouseReleased(MouseEvent e)` : called when mouse button is released. Change state of `leftPressed` and `rightPressed`.
- `void mouseMoved(MouseEvent e)` : called when mouse pointer moves. Store new position in `mouseX` and `mouseY`
- `void mouseDragged(MouseEvent e)` : called when mouse drags. Unused.
- `void mouseClicked(MouseEvent e)` : called when mouse clicks (pressed then released). Unused.
- `void mouseEntered(MouseEvent e)` : called when mouse enters an area. Unused.
- `void mouseExited(MouseEvent e)` : called when mouse exits an area. Unused.