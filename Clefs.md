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

Transposition and style are drawn with the fingering italic symbols
for digits, parentheses, and brackets, and with the following
special symbols.

| | |
|-|-|
| `"8"` | clef8 |
| `"15"` | clef15 |

 


## Clef modes and attributes

```lilypond
\ekmClefMode #MODE
```
Set a mode for the subsequent normal, change, and cue clefs.

MODE is one of:

- `'liga`

  Draw a clef including the modifier,
  either a precomposed glyph or the modifier is combined with a clef
  which is either a special glyph for ligating or the pure clef glyph.

- `'arrow`

  Similar to `'liga`, but the modifier is combined with the arrow variant
  of the G, C, or F clef.

- `'sorabji`

  Draw a Sorabji octave indicator instead of a usual modifier
  for the transposition 8 or 15.
  It is placed on the middle staff line, either next to the clef or
  stand-alone in a change clef (assuming that only the transposition
  is changing). Use the clef attribute `+` to draw the clef as well.

  > The Sorabji glyphs will be added in [SMuFL 1.5](https://github.com/w3c/smufl/issues/236)
  > but are already define in [Ekmelos](https://github.com/tr-igem/ekmelos).

- `'schaeffer`

  Draw the Schaeffer clef instead of a treble (G) or bass (F) clef.
  In a change clef, it is combined with the reversed "previous clef"
  (assuming that this is a change between treble and bass).
  Use the clef attribute `-` to omit the previous clef.

- `'default`

  Draw clef and modifier separately as usual in LilyPond.


### \\ekmClefNormal

```lilypond
\ekmClefNormal
```
Set the `'default` clef mode.


### Clef attributes

The clef name specified with a `\clef` or `\cueClef` command
can have one of the following suffixes.

- `+` or `-`

  In `'sorabji` mode, it draws / omits the clef.

  In `'schaeffer` mode, it draws / omits the "previous clef".

- `^` or `_`

  Draws the up / down arrow variant of the G, C, or F clef without a modifier.
  This is independent of the `'arrow` mode.


## Examples

```lilypond
\new Staff \with {
  \ekmSmuflOn #'clef
}
\fixed c' {
  \ekmClefMode #'liga

  \clef "treble^3"
  c'1

  \cueClef "bass_6"
  c,,1

  \ekmClefMode #'arrow

  \cueClefUnset
  c'1

  \clef "bass_6"
  c,,1

  \ekmClefMode #'sorabji

  \clef "bass^8"
  c1

  \ekmClefMode #'schaeffer

  \clef "treble"
  c'1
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

- GLYPHNAME \[ _change \]
- GLYPHNAME_TRANSPOSITION_STYLE \[ _change \]
- GLYPHNAME_TRANSPOSITION_STYLE_ATTRIBUTE \[ _change \]

GLYPHNAME is the glyph name of the clef, e.g. `clefs.G` (not G).

STYLE is the parenthesis style of the modifier,
see [\\ekm-clef-modifier](#ekm-clef-modifier).

ATTRIBUTE is the [clef attribute](#clef-attributes).

- `on` or `off` for suffix `+` / `-`.
- `arrow` for suffix `^` / `_`.

MODE is the [clef mode](#clef-modes-and-attributes).

- `'default` ignores TRANSPOSITION and STYLE in NAME and draws a pure clef glyph.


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
