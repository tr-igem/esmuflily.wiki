Markup Commands
---------------

### \\ekm-func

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
- `font-size` (0) for FUNCTION.
- `func-size` (-6) for BASS, SOPRANO, and EXTRA.
- `func-skip` (1.6) Vertical space of BASS, SOPRANO, and EXTRA.
- `func-raise` (1.5) Raise of EXTRA.
- `func-space` (0.3) Horizontal space around FUNCTION.

 


### \\ekm-func-column

```lilypond
\ekm-func-column PIVOT DEFINITION-UP DEFINITION-DOWN
```
Draw a centered column of two function theory symbols as markup.

PIVOT true draws a pivot chord symbol in between.

[DEFINITION-UP/-DOWN](Definition-String) is a string as with
[\\ekm-func](#ekm-func) or a list of such definition strings.

A colon `:` in the string draws the part up to including the `:`
with LilyPond's `sans` font.

DEFINITION-DOWN can be `#f` to draw a single symbol.

In case of two symbols, they are drawn with [\\ekm-func](#ekm-func)'s
property `func-raise` set to 0 to avoid too high symbols
when combined with a pivot.

Used properties:
- `font-size` (0)
- `y-padding` (1.6)

 


Music Functions
---------------

They are intended for use in a Lyrics context.

> [!IMPORTANT]
> The `Text_spanner_engraver` must be included to draw lines or pivot spans.

### \\ekmFunc

```lilypond
\ekmFunc DEFINITION
```
Set a function theory symbol or a column of two symbols
as a music expression.

[DEFINITION](Definition-String) is a string as with [\\ekm-func-column](#ekm-func-column)
or a sequence of two such definition strings in the form `"UP|DOWN"`
for a column.

DEFINITION can have an additional suffix:

- `-` starts a line after the symbol.
- `~` starts a pivot span. Requires a column of two symbols.
- `.` stops a line or pivot span at the symbol.
- `!` draws a pivot. Requires a column of two symbols.
- `+` inserts the symbol between notes with `\set stanza`.
- `*` dito but with the font size of `\ekm-func`.

The font size relative to [\\ekm-func](#ekm-func) (except for suffix `*`)
can be set with:
```scheme
#(set! ekm:func-size SIZE)
```
The standard value is -4.

 


### \\ekmFuncList

```lilypond
\ekmFuncList DEFINITION-LIST
```
Set a sequence of function theory symbols as music expressions.

DEFINITION-LIST is a list of [DEFINITIONs](Definition-String)
as with [\\ekmFunc](#ekmFunc).

 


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

 


## Examples

Use `\ekm-func` and `\ekm-func-column` in text scripts to attach
function theory symbols to chords and spacer rest.
It sets `\textLengthOn` and `TextScript.staff-padding` for a consistent
vertical alignment.

```lilypond
\fixed c' {
  \textLengthOn

  \override TextScript.staff-padding = #6
  <c e g bes>2 _ \markup \ekm-func "D^7 "
  <e g bes! c'> _ \markup \ekm-func "(D,3^7)"

  \override TextScript.staff-padding = #9
  <c e g c'>4 _ \markup \ekm-func "T___"
  <g, e g c'> _ \markup \ekm-func "D^4^6"
  s _ \markup \ekm-func "^-^-"
  <g, d g b> _ \markup \ekm-func "^3^5"

  \override TextScript.staff-padding = #5
  \override TextScript.font-size = #-4
  <f a c'>4 _ \markup \ekm-func "IV"
  <d f a d'> _ \markup \ekm-func-column ##t "ii" "a:iv"
  <e a c'>2 _ \markup \ekm-func "[i^4^6]"
}
```
![Function theory symbols example](images/function-theory-symbols-example-1.svg)
