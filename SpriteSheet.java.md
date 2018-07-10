### Fields
- `BufferedImage sheet` : store the `BufferedImage` of this spritesheet
### Methods
- `SpriteSheet(BufferedImage sheet)` : constructor of the class
- `BufferedImage crop(int x, int y, int width, int height)` : crop a part of the sheet, with upper-left corner at position `x` and `y`, and with size `width` and `height`