```lilypond
\ekmSmuflOn #'clef
```
Draw SMuFL clefs and clef modifiers.

 

| | |
|-|-|
| `"G" "treble" "french" …` | gClef |
| `"GG"` | gClef8vbOld |
| `"tenorG"` | gClef8vbCClef |
| `"F" "bass" …` | fClef |
| `"C" "alto" …` | cClef |
| `"neomensural-c1" …` | cClefSquare |

![Clefs 1: G treble french  GG tenorG F bass  C alto  neomensural-c1 ](images/clefs-1.svg)

 

| | |
|-|-|
| `"bridge"` | bridgeClef |
| `"accordion"` | accdnDiatonicClef |
| `"percussion"` | unpitchedPercussionClef1 |
| `"varpercussion"` | unpitchedPercussionClef2 |
| `"semipitched"` | semipitchedPercussionClef1 |
| `"varsemipitched"` | semipitchedPercussionClef2 |
| `"indiandrum"` | indianDrumClef |

![Clefs 2: bridge accordion percussion varpercussion semipitched varsemipitched indiandrum](images/clefs-2.svg)

 

| | |
|-|-|
| `"tab"` | 6stringTabClef |
| `"4stringtab"` | 4stringTabClef |

![Clefs 3: tab 4stringtab](images/clefs-3.svg)

 


## Clef modifiers

Transposition and style are drawn with the fingering italic symbols
for digits, parentheses, and brackets, and with the following
special symbols, i.e. not with precomposed clef glyphs.

| | |
|-|-|
| `"8"` | clef8 |
| `"15"` | clef15 |


## Change clefs

They are drawn either with a special glyph
or with the normal glyph but smaller.
The relative font size for change clefs can be set with:
```lilypond
#(set! ekm:clef-change-font-size '(SPECIAL-SIZE . NORMAL-SIZE))
```
The standard value is `(1.5 . -2)`.

| | |
|-|-|
| `"G"` | gClefChange |
| `"F"` | fClefChange |
| `"C"` | cClefChange |

![Change clefs: G F C](images/clefs-change.svg)
