```lilypond
\ekmSmuflOn #'flag
```
Draw SMuFL flags and grace note slashes with `\slashedGrace`.

The style can be set with
```lilypond
\override Flag.style = #STYLE
```

| STYLE | |
|-|-|
| `'default` | flag8thUp |
|  | : |
|  | flag1024thDown |
|  | graceNoteSlashStemUp |
|  | graceNoteSlashStemDown |

![Flags and grace note slashes: default ](images/flags-and-grace-note-slashes.svg)
