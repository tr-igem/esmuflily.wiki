```
\ekm-fermata STYLE
```
Draw a fermata as markup.

STYLE: \
`
default
short
long
veryshort
verylong
henzeshort
henzelong
`

Used property:
- `direction`

----

```
\ekm-eyeglasses DIRECTION
```
Draw eyeglasses as markup.

----

```
\ekm-metronome COUNT
```
Draw COUNT metronome strokes (tickings) as markup.

Used property:
- `word-space`

----

```
\ekmMetronome MUSIC
```
Attach metronome strokes to each note, chord, or rest in MUSIC
as a horizontally centered markup above the staff,
using `\ekm-metronome`.
The number of strokes equals the number of quarter note values
of the respective duration (possibly rounded up).
