```
\ekmSmuflOn #'arpeggio
```
Draw SMuFL arpeggios.

The style can be set with
```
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

----

```
\ekmArpeggioNormal
```
```
\ekmArpeggioArrowUp
```
```
\ekmArpeggioArrowDown
```
Use these commands instead of `\arpeggioNormal` etc.
which turn off the SMuFL support.
