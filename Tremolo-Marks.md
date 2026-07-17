```lilypond
\ekmSmuflOn #'tremolo
```
Draw SMuFL tremolo marks on stems, except for beamed notes.

For cue notes, the tremolo marks are taken from style `'cue`
if provided by the selected font.
Else they are composed using the symbol with 1 flag of the current style
in a compressed shape.

The style can be set with
```lilypond
\override StemTremolo.shape = #STYLE
```

| STYLE | |
|-|-|
| `'beam-like` |  |
| :8 | tremolo1 |
|  | : |
| :128 | tremolo5 |
| `'fingered` |  |
| :8 | tremoloFingered1 |
|  | : |
| :128 | tremoloFingered5 |


## \\ekmTremolo

```lilypond
\ekmTremolo EXTEXT MUSIC
```
Draw a tremolo mark from [EXTEXT](Extended-Text) on the stems
of the tremolo notes in MUSIC, independent of the subdivision `:N`,
and independent of the `tremolo` switch.
A list of code points or a markup is centered horizontally, while
a single code point is assumed being a centered stem decoration.

Some strings are defined as names of symbols:

| | |
|-|-|
| `"buzzroll"` | buzzRoll |
| `"penderecki"` | pendereckiTremolo |
| `"stockhausen"` | stockhausenTremolo |
| `"unmeasured"` | unmeasuredTremolo |
| `"unmeasuredS"` | unmeasuredTremoloSimple |

![Tremolo mark symbols: buzzroll penderecki stockhausen unmeasured unmeasuredS](images/tremolo-mark-symbols.svg)


## Examples

```lilypond
\new Staff \with {
  \ekmSmuflOn #'tremolo
}
\relative c' {
  d1:32
  g4:32 b:16
  c8:16 b:16
  \ekmTremolo stockhausen g4:16
  <<
    {
      \override MultiMeasureRest.staff-position = #2
      R1*2
    }
    \new CueVoice \relative c' {
      d1:32
      g4:32 b:16
      c8:16 b:16
      \ekmTremolo stockhausen g4:16
    }
  >>
}
```
![Tremolo marks examples](images/tremolo-marks-examples.svg)
