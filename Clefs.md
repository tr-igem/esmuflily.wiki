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

 


## Clef modifiers

```lilypond
\ekmLigaClefsOn
```
```lilypond
\ekmLigaClefsOff
```
Turn the ligated mode for normal, change, and cue clefs on and off,
respectively.

In the ligated mode, a clef is drawn including the modifier,
either a precomposed glyph or the modifier is combined with a clef
which is either a special glyph for ligating or the pure clef glyph.
Else, clef and modifier are drawn separately as usual in LilyPond.

Transposition and style are drawn with the fingering italic symbols
for digits, parentheses, and brackets, and with the following
special symbols.

| | |
|-|-|
| `"8"` | clef8 |
| `"15"` | clef15 |


## Examples

```lilypond
\new Staff \with {
  \ekmSmuflOn #'clef
}
\fixed c' {
  \ekmLigaClefsOn

  \clef "treble_3"
  c'1

  \cueClef "treble^6"
  c'1

  \cueClef "bass^8"
  c1

  \cueClefUnset
  c'1

  \clef "treble^6"
  c'1

  \clef "bass^8"
  c1
}
```
![Clef modifiers examples](images/clef-modifiers-examples.svg)

 


Clef Markup
-----------

### \\ekm-clef

```lilypond
\ekm-clef NAME MODE
```
Draw a clef with or without a modifier according to NAME (a string)
and MODE (a symbol) as markup.

NAME is one of:

  - "GLYPHNAME"
  - "GLYPHNAME_change"
  - "GLYPHNAME_TRANSPOSITION_STYLE"
  - "GLYPHNAME_TRANSPOSITION_STYLE_change"

GLYPHNAME is the glyph name of the clef, e.g. `clefs.G` (not G).

STYLE is the parenthesis style of the modifier,
see [\\ekm-clef-modifier](#ekm-clef-modifier).

MODE is the ligated mode:

  - `'default` ignores TRANSPOSITION and STYLE in NAME and draws a pure clef glyph.
  - `'liga` draws a ligated clef.


### \\ekm-clef-modifier

```lilypond
\ekm-clef-modifier TRANSPOSITION STYLE
```
Draw a clef modifier with TRANSPOSITION (a number or string)
and STYLE (a symbol) as markup.

| STYLE |  |
|-------|-----------|
| `'default`        | No parentheses
| `'parenthesized`  | \(…\)
| `'bracketed`      | \[…\]
