```lilypond
\ekmSmuflOn #'metronome
```
Draw SMuFL notes in metronome marks specified with `\tempo`,
using [\\ekm-note-by-number](Note-Heads#ekm-note-by-number).

The default style of the notes is `'metronome`.
Another style can be set with
```lilypond
\override Score.MetronomeMark.style = #STYLE
```
It can be any style of a [note head](Note-Heads)
or of a [precomposed note](Note-Heads#ekm-note-by-number).
In the latter case, no extra stem or flag is drawn
and the property `flag-style` is ignored.

The direction is always UP.

 


Metronome Strokes
-----------------

### \\ekm-metronome

```lilypond
\ekm-metronome COUNT
```
Draw COUNT metronome strokes (tickings) as markup.

Used property:
- `word-space`


### \\ekmMetronome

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
