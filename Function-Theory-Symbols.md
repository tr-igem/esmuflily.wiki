## \\ekm-func

```lilypond
\ekm-func DEFINITION
```
Draw a function theory symbol according to [DEFINITION](Definition-String) as markup.
The definition string consists of several parts which are all optional:

`BRACKET FUNCTION , BASS , SOPRANO ^ EXTRA ... BRACKET`

- The BASS symbol is placed below the FUNCTION symbol.
- The SOPRANO symbol is placed above the FUNCTION symbol.
- The EXTRA symbols are stacked vertically and raised to the right
  of the FUNCTION symbol.
- A leading / trailing BRACKET `( [ { } ] )`
  is placed separately before / after the entire symbol.

Used properties:
- `font-size` (0) for the FUNCTION symbol.
- `func-size` (-4) relative to the font size for BASS, SOPRANO,
  and EXTRA symbols.
- `func-skip` (2.5) for vertical distances.
- `func-space` (0.3) for horizontal space around the FUNCTION symbol.

 


## \\ekm-func-column

```lilypond
\ekm-func-column PIVOT DEFINITION-UP DEFINITION-DOWN
```
Draw a centered column of two function theory symbols as markup.

PIVOT true draws a pivot chord symbol in between.

[DEFINITION-UP/-DOWN](Definition-String) is a string as with `\ekm-func`
or a list of such definition strings.

Used properties:
- `font-size` (0)
- `padding` (1.6)

 


## \\ekmFunc

```lilypond
\ekmFunc DEFINITION
```
Set a function theory symbol or a column of two symbols
as a music expression
for use in a `Lyrics` context.
The symbol is drawn with a 4 steps smaller font size
compared to `\ekm-func`.

[DEFINITION](Definition-String) is a string as with `\ekm-func`
or a sequence of two such definition strings `"UP|DOWN"`
for a column drawn with `\ekm-func-column`.

DEFINITION can have an additional suffix:

- `-` starts a line after the symbol.
- `~` starts a pivot span. Requires a column of two symbols.
- `.` stops a line or pivot span at the symbol.
- `!` draws a pivot. Requires a column of two symbols.
- `+` inserts the symbol between notes with `\set stanza`.
- `*` dito but with the 4 steps larger font size of `\ekm-func`.

> [!IMPORTANT]
> The `Text_spanner_engraver` must be included in the `Lyrics` context
> to draw lines or pivot spans.

 


## \\ekmFuncList

```lilypond
\ekmFuncList DEFINITION-LIST
```
Set a sequence of function theory symbols as music expressions,
for use in a `Lyrics` context.

DEFINITION-LIST is a list of [DEFINITIONs](Definition-String)
as with `\ekmFunc`.

 


| | |
|-|-|
| `T` | functionTUpper |
| `Tg` |  |
| `Tp` |  |
| `t` | functionTLower |
| `D` | functionDUpper |
| `/D` |  |
| `Dp` |  |
| `DD` | functionDD |
| `/DD` | functionSlashedDD |
| `d` | functionDLower |
| `S` | functionSUpper |
| `Sg` |  |
| `Sp` |  |
| `SS` | functionSSUpper |
| `s` | functionSLower |
| `ss` | functionSSLower |
| `F` | functionFUpper |
| `G` | functionGUpper |
| `g` | functionGLower |
| `I` | functionIUpper |
| `i` | functionILower |
| `K` | functionKUpper |
| `k` | functionKLower |
| `L` | functionLUpper |
| `l` | functionLLower |
| `M` | functionMUpper |
| `m` | functionMLower |
| `N` | functionNUpper |
| `n` | functionNLower |
| `P` | functionPUpper |
| `p` | functionPLower |
| `r` | functionRLower |
| `V` | functionVUpper |
| `v` | functionVLower |
| `<` | functionLessThan |
| `>` | functionGreaterThan |
| `-` | functionMinus |
| `+` | functionPlus |
| `o` | functionRing |
| `(` | functionParensLeft |
| `)` | functionParensRight |
| `[` | functionBracketLeft |
| `]` | functionBracketRight |
| `{` | functionAngleLeft |
| `}` | functionAngleRight |
| `..` | functionRepetition1 |
| `..+` | functionRepetition2 |
| `:` | repeatDots |
| `b` | csymAccidentalFlat |
| `#` | csymAccidentalSharp |
| `bb` | csymAccidentalDoubleFlat |
| `x` | csymAccidentalDoubleSharp |
| `=` | csymAccidentalNatural |
| `?` |  |

`b # bb x = ` draw the standard accidentals for chord symbols.

`? ` draws a space with the dimensions of functionZero.
Useful for empty extra symbols.

See [\\ekm-number](Basic-Markup-Commands#ekm-number)
for function theory digits.

 


## Example

Uses `\ekm-func` in text scripts to attach function theory symbols
to chords and spacer rest.
It sets `\textLengthOn` and `TextScript.staff-padding` for a consistent
vertical alignment.

```lilypond
\relative c' {
  \textLengthOn

  \override TextScript.staff-padding = #6
  <e g bes! c>1 _ \markup \ekm-func "(D,3^7)"

  \override TextScript.staff-padding = #11
  <c e g c>4 _ \markup \ekm-func "T___"
  <g e' g c> _ \markup \ekm-func "D^4^6"
  s _ \markup \ekm-func "^-^-"
  <g d' g b> _ \markup \ekm-func "^3^5"
}
```
![Function theory symbols example](images/function-theory-symbols-example-1.svg)
