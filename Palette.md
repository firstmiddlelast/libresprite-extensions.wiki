* `length` read-write, gets/sets the length of the palette
* `get (i)` gets the color at the given palette index
* `set (i, color_or_r, g, b, a)` sets the given color at the given palette index
  * Arguments : `color_or_r` : either a color as an int, or the red component of an RGBA color. 0-255.
  * Arguments : `g`, `b` : if `color_or_r` is a red component of an RGBA color, `g` and `b` are the green and blue components (0-255). 
  * Arguments : `a` : if the color is given as RGBA components, A is the alpha component. Defaults to 255. 