Extended text
-------------

Some commands accept an EXTEXT value, or a pair or list of EXTEXT values. \
EXTEXT can be:

- A single code point (integer).
  Calls `\ekm-char`.

  ```
  #xE046
  ```

- A list of a single code point followed by font features:
  - One or more strings.
  - A number in the range 0 to 31 of a stylistic alternate.
    Higher values are treated as code points (see below).
  - A negative number to draw a path instead of the font glyph.
    -1 draws a filled path.
    Any other negative number -N draws the outline with thickness N
    scaled to the current font size.

  Calls `\ekm-charf`.

  ```
  #'(#xE242 "salt 2")
  #'(#xE242 2)
  #'(#xE242 -1)
  ```

- A list of one or more code points.
  Calls `\ekm-chars`.

  ```
  #'(#xE262 #xE566 #xEAA6 #xEAA5)
  ```

- Any markup.

  ```
  #"poco a poco"
  #(markup #:box #:ekm-char #xED19)
  ```

  > The commands `\ekmTremolo` and `\ekmStem`
  > interpret some strings as names of symbols.

- `#f` which draws the empty-stencil.


Definition string
-----------------

Some commands and properties accept a DEFINITION value.
This is a string of one or more tokens,
each consisting of one or more characters.
Their corresponding symbols are stacked in a line.
Any other character in the string produces a warning
and only the text created so far is drawn.

### Shared tokens

These tokens are always applicable.
Their default symbols emulate some Unicode whitespace.

| Token     | Default symbol  | Unicode |
|-----------|-----------------|---------|
| \<space\> | `\hspace #1`    | SPACE
| `_`       | `\hspace #0.17` | HAIR SPACE
| `__`      | `\hspace #0.78` | THIN SPACE
| `___`     | `\hspace #2`    | EN SPACE
| `____`    | `\hspace #4`    | EM SPACE
| `'`       | `#f` (nothing)  | ZERO WIDTH NO-BREAK SPACE


Orientation
-----------

Some commands accept an ORIENTATION value.
This is the sum of
- Axis: X, Y, or ±0.5 for diagonal.
- Direction: ±1, or -3 for "bilateral" orientations.

The following symbols are defined for the 12 possible values.
An unsupported value is substituted with `N`.

| Symbol | Value | Axis | Direction |
|--------|-------|------|-----------|
| `N`    | 2     | Y    | UP
| `NE`   | 1.5   | 0.5  | UP
| `E`    | 1     | X    | RIGHT
| `SE`   | 0.5   | -0.5 | RIGHT
| `S`    | 0     | Y    | DOWN
| `SW`   | -0.5  | 0.5  | DOWN
| `W`    | -1    | X    | LEFT
| `NW`   | -1.5  | -0.5 | LEFT
| `NS`   | -2    | Y    | -3
| `NESW` | -2.5  | 0.5  | -3
| `EW`   | -3    | X    | -3
| `SENW` | -3.5  | -0.5 | -3

The commands `\ekm-arrow` and `\ekm-beater` support all 12 orientations.
Missing symbols are completed by flipping or rotating.
Missing bilateral symbols are substituted with the symbols
for `N`, `NE`, `E`, `SE`.

> Currently, only the arrow style `simple` used with
> [Ekmelos](https://github.com/tr-igem/ekmelos)
> has glyphs for all 12 orientations.
