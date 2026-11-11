## \\ekm-fret-diagram-terse

```lilypond
\ekm-fret-diagram-terse DEFINITION
```
Draw a fret diagram according to [DEFINITION](Definition-String) as markup.
Fingering is always placed below.

Used properties:
- `fret-diagram-details top-fret-thickness` (3):
  A value > 1 draws the "…Nut" glyph.
- `fret-diagram-details finger-code` (#t):
  `'none` draws no fingering.
- `fret-diagram-details finger-style` (`'sans`)

| | |
|-|-|
| 3 strings | fretboard3String |
| | fretboard3StringNut |
| 4 strings | fretboard4String |
| | fretboard4StringNut |
| 5 strings | fretboard5String |
| | fretboard5StringNut |
| 6 strings | fretboard6String |
| | fretboard6StringNut |
| `.` | fretboardFilledCircle |
| `x` | fretboardX |
| `o` | fretboardO |

 


## Examples

```lilypond
\relative c'' {
  \textLengthOn

  e1 ^ \markup {
        \override #'(fret-diagram-details . (
                      (top-fret-thickness . 1)
                      (finger-code . none)))
        \ekm-fret-diagram-terse #"o;2-2;2-3;1-1;o;o;"
      }

  f1 ^ \markup {
        \override #'(fret-diagram-details . (
                      (finger-style . fingering)))
        \ekm-fret-diagram-terse #"1-1-(;3-3;3-4;2-2;1-1;1-1-);"
      }

  dis1 ^ \markup \ekm-fret-diagram-terse #"o;3-2-(;3-2-);"
}
```
![Fret diagrams examples](images/fret-diagrams-examples.svg)
