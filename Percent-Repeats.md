```lilypond
\ekmSmuflOn #'percent
```
Draw SMuFL percent repeats.

| | |
|-|-|
| | repeatBarSlash |
| | repeat1Bar |
| | repeat2Bars |

## Examples

```lilypond
\relative c'' {
  \ekmSmuflOn #'percent

  \repeat percent 2 { c2 }

  \repeat percent 2 { c4 d e d | c2 e }
}
```
![Percent repeats examples](images/percent-repeats-example.svg)
