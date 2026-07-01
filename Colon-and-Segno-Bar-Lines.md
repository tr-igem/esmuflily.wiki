```
\ekmSmuflOn #'colon
```
Draw SMuFL colon bar lines.

----

```
\ekmSmuflOn #'segno
```
Draw SMuFL segno bar lines.

Note that both, `colon` and `segno`
are set independently of a context and cannot be turned off.

| | |
|-|-|
| `:` | repeatDots |
| `S` | segnoSerpent1 |


## Example

```lilypond
\new PianoStaff \with {
  \ekmSmuflOn #'segno
}
<<
  \new Staff \relative c'' {
    c1 \bar "S.|:-S"
    % uses Ekmelos glyphs
    c1 \bar "s"
    c1 \bar ":|.$-$"
  }
  \new Staff \relative c' {
    d1 d d
  }
>>
```
![Colon and segno bar lines example](images/colon-and-segno-bar-lines-example.svg)
