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
