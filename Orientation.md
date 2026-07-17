Some commands accept an ORIENTATION value. \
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

The commands [\\ekm-arrow](Arrows-and-Arrow-Heads#ekm-arrow)
and [\\ekm-beater](Percussion-Symbols#ekm-beater) support all 12 orientations.
Missing musical symbols are completed by flipping or rotating.
Missing bilateral musical symbols are substituted with those
for `N`, `NE`, `E`, `SE`.

> Currently, only the arrow style `simple` used with
> [Ekmelos](https://github.com/tr-igem/ekmelos)
> has glyphs for all 12 orientations.
