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
- `+` inserts the symbol between notes with [\\ekmFuncInsert](#ekmFuncInsert).
- `*` dito but with the font size of [\\ekm-func](#ekm-func).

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

 


### \\ekmFuncInsert

```lilypond
\ekmFuncInsert ARG
```
Insert markup ARG between notes like a stanza number.

 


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

 


## Example 1

Uses `\ekm-func` and `\ekm-func-column` in text scripts to attach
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
![Function theory symbols example 1](images/function-theory-symbols-example-1.svg)

 


## Example 2

Uses `\ekmFuncList` in a Lyrics context to synchronise function theory
symbols to music. The context is aligned to a NullVoice context.
It requires the `Text_spanner_engraver` to draw a pivot chord symbol
spanned over several notes.

```lilypond
\score {
<<
  \new ChordNames \chordmode {
    c2 f g
    e:m a:m
    d g1
  }

  \new Staff
    \new Voice \fixed c' {
      <c e g>2 <c f a> <b, d g>
      <b, e g> <c e a>
      <d fis a> <d g b>1
    }

  \new Staff
  <<
    \new Voice \fixed c {
      \clef bass
      c2 f g
      e a
      d g,1
    }
    \new NullVoice = "funcaligner" \fixed c {
      c2 f g4
      g
      e2 a
      d g1
    }
    \new Lyrics \lyricsto "funcaligner" {
      \ekmFuncList #'(
        "C:|+"
        "I|" "IV|" "V__|"
        "|G:~"
        "iii|vi" "vi|ii."
        "|V" "|I"
      )
    }
  >>
>>
}

\layout {
  \context {
    \Lyrics
    \consists "Text_spanner_engraver"
  }
}
```
![Function theory symbols example 2](images/function-theory-symbols-example-2.svg)

 


## Example 3

J.S.Bach, BWV 851

Uses `\ekmFuncList` in a Lyrics context like [Example 2](#example-2).

```lilypond
\score {
  \new GrandStaff
  <<
    \new Staff
    <<
      \new Voice \relative c' {
        \key d \minor
        \time 3/4
        \voiceOne
        f8 d'~ d16[ c bes a] c[ bes a g]
        a4
      }
      \new Voice \relative c' {
        \voiceTwo
        d4 r r
        r8 f
      }
    >>

    \new Staff
    <<
      \new Voice \relative c {
        \clef bass
        \key d \minor
        \time 3/4
        r8 d e[ f g e]
        f16 d cis d
      }
      \new NullVoice = "funcaligner" {
        d8 r e f g r
        f r
      }
      \new Lyrics \lyricsto "funcaligner" {
        \ekmFuncList #'(
          "d:i"
          "bVII^5^6|F:V^5^6~"
          "bIII|I"
          "bVII^5^6|V^5^6"
          "i|vi."
        )
      }
    >>
  >>
}

\layout {
  \context {
    \Lyrics
    \consists "Text_spanner_engraver"
  }
}
```
![Function theory symbols example 3](images/function-theory-symbols-example-3.svg)
