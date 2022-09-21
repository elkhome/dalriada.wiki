## Drawing Operations

### screen.clear()
Fills all pixels.

### screen.pixel(Point(x,y))
Sets the pixel at x,y to the current pen color.

### screen.rectangle(Rect(x,y,w,h))
Draw a filled rectangle with width w and height h at x,y.

screen.circle(Point(x,y),r)
Draw filled circle at x,y with radius r.

screen.polygon(Point(x1,y1),Point(x2,y2),...)
Draw a filled polygon defined by the points x1,y1 to xn, yn)

screen.line(Point(x1,y1),Point(x2,y2))
Draw a line from x1,y1 to x2,y2.

screen.h_span(Point(x,y),c)
Draw a horizontal line starting at x,y of length c. Much faster than screen.line().

screen.text(message, font, Point(x,y), variable, alignment)
Print the contents of message at position x,y, with the specified font and alignment. If variable is true or omitted, a variable-width font is used.

	Included font options are:
		outline_font
		fat_font
		minimal_font
		
	Alignment options are:
		top_left (default)
		top_center
		top_right
		center_left
		center_center
		center_right
		bottom_left
		bottom_center
		bottom_right

screen.text(message, font, Rect(x,y,w,h), variable, alignment)
Print the contents of message within a rectangle at x,y with a width of w and a height of h. Same as above.

screen.sprite(i, Point(x,y), transformation)
	Draw the sprite at index in the current sprite sheet to position x,y.
	
	Transformation options are:
		0 (default)
		1 (flip horizontal)
		2 (flip vertical)
		3 (flip horizontal and vertical)