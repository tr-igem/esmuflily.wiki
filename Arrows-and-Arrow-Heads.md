```
\ekm-arrow STYLE ORIENTATION
```
Draw an arrow or arrow head of STYLE according to [ORIENTATION](Orientation) as markup.

Arrows can have glyphs for several orientations.
The remaining orientations are achieved by flipping or rotating
through 90° or 45°.

STYLE: \
`
black
white
open
black-head
white-head
open-head
`

These styles have glyphs for the 8 orientations `N` … `NW`.

----

```
\ekm-arrow-head AXIS DIRECTION FILLED
```
Draw an arrow head as markup, i.e. `black-head` if FILLED is a true value,
else `open-head`.
