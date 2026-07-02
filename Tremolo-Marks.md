```
\ekmSmuflOn #'tremolo
```
Draw SMuFL tremolo marks on stems.

The style can be set with
```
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

![Tremolo marks: beam-like fingered](images/tremolo-marks.svg)

----

```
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
