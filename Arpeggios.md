```lilypond
\ekmSmuflOn #'arpeggio
```
Draw SMuFL arpeggios.

The style can be set with
```lilypond
\override Arpeggio.style = #STYLE
```

| STYLE | |
|-|-|
| `'default` | wiggleArpeggiatoUp |
|  | wiggleArpeggiatoDown |
|  | wiggleArpeggiatoUpArrow |
|  | wiggleArpeggiatoDownArrow |
| `'swash` | : |
|  | wiggleArpeggiatoUpSwash |
|  | wiggleArpeggiatoDownSwash |


## \\ekmArpeggio...

```lilypond
\ekmArpeggioNormal
```
```lilypond
\ekmArpeggioArrowUp
```
```lilypond
\ekmArpeggioArrowDown
```
Use these commands instead of `\arpeggioNormal` etc.
which turn off the SMuFL support.
