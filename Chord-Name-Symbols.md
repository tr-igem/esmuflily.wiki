```lilypond
\ekmSmuflOn #'chord
```
Draw SMuFL chord name symbols.

| | |
|-|-|
| `dim` | csymDiminished |
| `m7.5-` | csymHalfDiminished |
| `maj7` | csymMajorSeventh |
| `aug` | csymAugmented |
| `-` | csymMinor |

 


## Examples

```lilypond
someChords = \chordmode {
  c1:aug
  c:dim
  c:maj7

  % use cosmufl.ily to draw SMuFL accidentals
  ces
  <c' e' ges' b'>
}

<<
  \new ChordNames { \someChords }
  \someChords
>>
\layout {
  \context {
    \Score
    \ekmSmuflOn #'chord
  }
}
```
![Chord name symbols examples](images/chord-name-symbols-examples.svg)
