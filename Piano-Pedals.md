```lilypond
\ekmSmuflOn #'pedal
```
Draw SMuFL piano pedals for sustain, sostenuto, and una corda,
using `\ekm-piano-pedal`.


## \\ekm-piano-pedal

```lilypond
\ekm-piano-pedal DEFINITION
```
Draw piano pedal symbols according to [DEFINITION](Definition-String) as markup.

| | |
|-|-|
| `Ped.` | keyboardPedalPed |
| `P` | keyboardPedalP |
| `e` | keyboardPedalE |
| `d` | keyboardPedalD |
| `Sost.` | keyboardPedalSost |
| `S` | keyboardPedalS |
| `.` | keyboardPedalDot |
| `-` | keyboardPedalHyphen |
| `*` | keyboardPedalUp |
| `o` | keyboardPedalUpSpecial |
| `,` | keyboardPedalHalf2 |
| `'` | keyboardPedalHalf3 |
| `H` | keyboardPedalHalf |
| `^` | keyboardPedalUpNotch |
| `l` | keyboardLeftPedalPictogram |
| `m` | keyboardMiddlePedalPictogram |
| `r` | keyboardRightPedalPictogram |
| `(` | keyboardPedalParensLeft |
| `)` | keyboardPedalParensRight |

 


## Examples

```lilypond
\new Staff \with {
  \ekmSmuflOn #'pedal
}
\relative c'' {
  \set Staff.pedalSustainStrings = #'("P" "H" "o")

  c4 \sustainOn d
  c \sustainOff \sustainOn b
  c1 \sustainOff

  \set Staff.pedalSostenutoStyle = #'text
  \set Staff.pedalSostenutoStrings = #'("S-P" "(')" ".")

  c4 \sostenutoOn d
  c \sostenutoOff \sostenutoOn b
  c1 \sostenutoOff
}
```
![Piano pedals examples](images/piano-pedals-examples.svg)
