```
\ekmSmuflOn #'fbass
```
Draw SMuFL bass figures with `\figuremode`.
Some raised/diminished figures use precomposed glyphs
which ignore the property `figuredBassPlusDirection`.

| | |
|-|-|
| `0` | figbass0 |
| `1` | figbass1 |
| `2` | figbass2 |
| `3` | figbass3 |
| `4` | figbass4 |
| `5` | figbass5 |
| `6` | figbass6 |
| `7` | figbass7 |
| `8` | figbass8 |
| `9` | figbass9 |
| `!` | figbassNatural |
| `-` | figbassFlat |
| `+` | figbassSharp |
| `--` | figbassDoubleFlat |
| `++` | figbassDoubleSharp |
| `---` | figbassTripleFlat |
| `+++` | figbassTripleSharp |
| `\+` | figbassPlus |
| `/` | figbassCombiningRaising |
| `\\` | figbassCombiningLowering |
| `2\+` | figbass2Raised |
| `4\+` | figbass4Raised |
| `5\+` | figbass5Raised1 |
| `5\\` | figbass5Raised2 |
| `5/` | figbass5Raised3 |
| `6\\` | figbass6Raised |
| `6\+` | figbass6Raised2 |
| `7\+` | figbass7Raised1 |
| `7\\` | figbass7Raised2 |
| `7/` | figbass7Diminished |
| `9\\` | figbass9Raised |


## Examples

```lilypond
\new Staff
<<
  \relative c'' {
    b1
    b4 b b b
  }
  \figures {
    <7! 6+ 4->1

    \set figuredBassAlterationDirection = #RIGHT
    \set figuredBassPlusDirection = #RIGHT

    <6\+ 5/>4
    <9\+>
    <5+>
    <6 4->
  }
>>
\layout {
  \context {
    \Score
    \ekmSmuflOn #'fbass
    \override StaffSymbol.line-count = #1
  }
}
```
![Figured bass examples](images/figured-bass-examples.svg)
