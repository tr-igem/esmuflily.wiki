## \\ekm-fermata

```lilypond
\ekm-fermata STYLE
```
Draw a fermata as markup.

Used property:
- `direction`

| STYLE | |
|-|-|
| `'default` | fermataAbove |
|  | fermataBelow |
| `'short` | fermataShortAbove |
|  | fermataShortBelow |
| `'long` | fermataLongAbove |
|  | fermataLongBelow |
| `'veryshort` | fermataVeryShortAbove |
|  | fermataVeryShortBelow |
| `'verylong` | fermataVeryLongAbove |
|  | fermataVeryLongBelow |
| `'henzeshort` | fermataShortHenzeAbove |
|  | fermataShortHenzeBelow |
| `'henzelong` | fermataLongHenzeAbove |
|  | fermataLongHenzeBelow |


## \\ekm-eyeglasses

```lilypond
\ekm-eyeglasses DIRECTION
```
Draw eyeglasses as markup.

| DIRECTION | |
|-|-|
| any value | miscEyeglasses |

DIRECTION can be used by fonts that provide differently oriented eyeglasses,
e.g. [Ekmelos](https://github.com/tr-igem/ekmelos).


## \\ekm-metronome

```lilypond
\ekm-metronome COUNT
```
Draw COUNT metronome strokes (tickings) as markup.

Used property:
- `word-space`


## \\ekmMetronome

```lilypond
\ekmMetronome MUSIC
```
Attach metronome strokes to each note, chord, or rest in MUSIC
as a horizontally centered markup above the staff,
using `\ekm-metronome`.
The number of strokes equals the number of quarter note values
of the respective duration (possibly rounded up).


### Examples

```lilypond
\relative c'' {
  \ekmMetronome {
    c4
    c2.
  }

  \time 6/4
  \ekmMetronome r4
  \ekmMetronome r1*5/4
}
```
![Other symbols - metronome examples](images/other-symbols-metronome-examples.svg)
