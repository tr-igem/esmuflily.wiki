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

> The commands `\ekmArpeggioArrowUp`, `\ekmArpeggioArrowDown`,
> and `\ekmArpeggioNormal` are deprecated.
> The corresponding LilyPond commands `\arpeggioArrowUp` etc.
> now support SMuFL output.
