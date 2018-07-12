Represent an user interface button, with text on it.
### Fields
- `String text` : the text displayed on the button
- `ClickListener clicker` : a link to the current `ClickListener`
- `boolean isActivable = true` : tells if the button is activable, _id est_ clickable
- `boolean isVisible = true` : tells if the button is displayed (useful for sub-buttons)
### Methods
- `UITextButton(float x, float y, int width, int height, String text, ClickListener clicker)` : the constructor of the class
- `void tick()` : the tick method, being called at each step of time
- `void render(Graphics g)` : the render method, renders the button and its text
- `void onClick()` : called when the button is pressed (should stay empty)
- `void setVisible(boolean isVisible)` : setter for `isVisible`
- `void switchActivable()` : switch the `isActivable` value
- `void setActivable(boolean isActivable)` : setter for `isActivable`