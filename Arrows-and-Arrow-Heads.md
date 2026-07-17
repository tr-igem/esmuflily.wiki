## \\ekm-arrow

```lilypond
\ekm-arrow STYLE ORIENTATION
```
Draw an arrow or arrow head of STYLE according to [ORIENTATION](Orientation) as markup.

Arrows can have glyphs for several orientations.
The remaining orientations are achieved by flipping or rotating
through 90° or 45°.
All following six styles have glyphs for the 8 orientations `N` … `NW`.

| STYLE | |
|-|-|
| `'black` | arrowBlackUp |
| `'white` | arrowWhiteUp |
| `'open` | arrowOpenUp |
| `'black-head` | arrowheadBlackUp |
| `'white-head` | arrowheadWhiteUp |
| `'open-head` | arrowheadOpenUp |


## \\ekm-arrow-head

```lilypond
\ekm-arrow-head AXIS DIRECTION FILLED
```
Draw an arrow head as markup, i.e. `black-head` if FILLED is a true value,
else `open-head`.
