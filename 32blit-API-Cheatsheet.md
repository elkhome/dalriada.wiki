## Drawing Operations

This section uses functions within the `screen` class, as well as the `Point(x,y)` and `Rect(x,y,w,h)` structs.
`Point(x,y)` describes a nested pair of coordinates at point `x,y`. `Rect(x,y,w,h)` describes a rectangle whose top-left corner is at point `x,y`, with a width of `w` and a height of `h`.

### Fill Screen
`screen.clear()`

Fills all pixels on the screen.

### Draw Pixel
`screen.pixel(Point(x,y))`

Sets the pixel at `x,y` to the current pen color.

### Draw Rectangle
`screen.rectangle(Rect(x,y,w,h))`

Draw a filled rectangle with width `w` and height `h` at `x,y`.

### Draw Circle
`screen.circle(Point(x,y),r)`

Draw filled circle at `x,y` with radius `r`.

### Draw Triangle
`screen.triangle(Point(x1,y1),Point(x2,y2),Point(x3,y3))`

Draw a filled triangle of points `x1,y1`, `x2,y2`, and `x3,y3`.

### Draw Polygon
`screen.polygon(Point(x1,y1),Point(x2,y2),...)`

Draw a filled polygon defined by the points x1,y1 to xn, yn)

### Line, Angled
`screen.line(Point(x1,y1),Point(x2,y2))`

Draw a line from x1,y1 to x2,y2.

### Line, Horizontal
`screen.h_span(Point(x,y),l)`

Draw a horizontal line starting at x,y of length l. Much faster than screen.line().

### Line, Vertical
`screen.v_span(Point(x,y),l)`

Draw a vertical line starting at x,y of length l. Much faster than screen.line().

### Text, from point
`screen.text(message, font, Point(x,y), variable, alignment)`

Print the contents of message at position x,y, with the specified font and alignment. If variable is true or omitted, a variable-width font is used.

Included font options are:
* outline_font
* fat_font
* minimal_font
		
Alignment options are:
* top_left (default)
* top_center
* top_right
* center_left
* center_center
* center_right
* bottom_left
* bottom_center
* bottom_right

### Text, in rectangle
`screen.text(message, font, Rect(x,y,w,h), variable, alignment)`

Print the contents of message within a rectangle at x,y with a width of w and a height of h. Same as above.

### Sprite, single from sprite sheet index
`screen.sprite(i, Point(x,y), transformation)`

Draw the sprite at index in the current sprite sheet to position `x,y`.

Transformation options are:
* 0 (default)
* 1 (flip horizontal)
* 2 (flip vertical)
* 3 (flip horizontal and vertical)

### Sprite, rectangle from sprite sheet
`screen.sprite(Rect(xi,yi,w,h), Point(x,y), transformation)`

Draw a rectangle of sprites from the sprite sheet to position `x,y`. `Rect(xi,yi,w,h)` is defined in units of 8x8 sprites, where `Rect(0,1,2,3)` describes a rectangle two sprites wide and three sprites tall, starting with the 1st sprite in the 2nd row.

## Hardware

### Button, pressed
`if(buttons.pressed & b) {}`

Returns `true` if the button `b` has just been pressed. Only returns true once per key press.

Button options are:
* A
* B
* X
* Y
* DPAD_LEFT
* DPAD_RIGHT
* DPAD_UP
* DPAD_DOWN

### Button, held
`if(buttons.state & b) {}`

Returns `true` as long as the button `b` is pressed.

### Button, released
`if(buttons.released & b) {}`

Returns `true` once when the button `b` is released.