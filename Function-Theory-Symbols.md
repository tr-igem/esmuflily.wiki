## \\ekm-func

```lilypond
\ekm-func DEFINITION
```
Draw a function theory symbol according to [DEFINITION](Definition-String) as markup.
The definition string consists of several parts which are all optional:

`Paren Function , Bass , Soprano ^ Extra … Paren`

- The bass symbol is placed below the function symbol.
- The soprano symbol is placed above the function symbol.
- The extra symbols are stacked vertically and raised to the right
  of the function symbol.
- A leading/trailing parenthesis, bracket, or brace is placed
  separately before/after the entire symbol.

Used properties:
- `font-size` (0) for the function symbol.
- `func-size` (-4) relative to the font size for bass, soprano,
  and extra symbols.
- `func-skip` (2.5) for vertical distances.
- `func-space` (0.3) for horizontal space around the function symbol.


## \\ekmFunc

```lilypond
\ekmFunc DEFINITION
```
Set a function theory symbol as a music expression,
for use in a `Lyrics` context.
The symbol is drawn with a 4 steps smaller font size
compared to `\ekm-func`.

[DEFINITION](Definition-String) is a string as described above,
with a further optional suffix:

- `-` starts an extender line after the symbol.
- `.` stops an extender line at the symbol.
- `+` inserts the symbol between notes with `\set stanza`.
- `*` dito but with the 4 steps larger font size of `\ekm-func`.

> The `Lyrics` context requires the `Text_spanner_engraver`
> to draw extender lines.


## \\ekmFuncList

```lilypond
\ekmFuncList DEFINITION-LIST
```
Set a sequence of function theory symbols as music expressions,
for use in a `Lyrics` context.

DEFINITION-LIST is a list of strings as for `\ekmFunc`.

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
| `~` |  |

`b # bb x = ` draw the standard accidentals for chord symbols.

`~ ` draws a space with the dimensions of functionZero.
This is useful for empty extra symbols.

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
