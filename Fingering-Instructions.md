```
\ekmSmuflOn #'fingering
```
Draw SMuFL fingering instructions specified with a digit or with `\finger`,
as well as right-hand fingerings specified with `\rightHandFinger`,
both using `\ekm-finger`.

> The `\thumb` command always produces normal LilyPond output.
> Use `\finger "th"` to draw the corresponding SMuFL glyph.

----

```
\ekm-finger DEFINITION
```
Draw a fingering instruction according to [DEFINITION](Definition-String) as markup.
If the first character is `*` the `'italic` style symbols are drawn,
else the `'default` symbols.

| | |
|-|-|
| `'default` | |
| `0` | fingering0 |
|  | : |
| `5` | fingering5 |
| `6` | fingering6 |
|  | : |
| `9` | fingering9 |
| `(` | fingeringLeftParenthesis |
| `)` | fingeringRightParenthesis |
| `[` | fingeringLeftBracket |
| `]` | fingeringRightBracket |
| `.` | fingeringSeparatorMiddleDot |
| `,` | fingeringSeparatorMiddleDotWhite |
| `/` | fingeringSeparatorSlash |
| `~~` | fingeringSubstitutionAbove |
| `~` | fingeringSubstitutionBelow |
| `-` | fingeringSubstitutionDash |
| `M` | fingeringMultipleNotes |
| `th` | stringsThumbPosition |
| `ht` | stringsThumbPositionTurned |
| `T` | fingeringTUpper |
| `t` | fingeringTLower |
| `p` | fingeringPLower |
| `i` | fingeringILower |
| `m` | fingeringMLower |
| `a` | fingeringALower |
| `c` | fingeringCLower |
| `x` | fingeringXLower |
| `e` | fingeringELower |
| `o` | fingeringOLower |
| `q` | fingeringQLower |
| `s` | fingeringSLower |
| `R` | keyboardPlayWithRH |
| `RE` | keyboardPlayWithRHEnd |
| `L` | keyboardPlayWithLH |
| `LE` | keyboardPlayWithLHEnd |
| `'italic` | |
| `0` | fingering0Italic |
|  | : |
| `9` | fingering9Italic |
| `(` | fingeringLeftParenthesisItalic |
| `)` | fingeringRightParenthesisItalic |
| `[` | fingeringLeftBracketItalic |
| `]` | fingeringRightBracketItalic |
| `.` | fingeringSeparatorMiddleDot |
| `,` | fingeringSeparatorMiddleDotWhite |
| `/` | fingeringSeparatorSlash |
| `~~` | fingeringSubstitutionAbove |
| `~` | fingeringSubstitutionBelow |
| `-` | fingeringSubstitutionDash |

----

```
\ekmPlayWith HAND START MUSIC
```
Draw the symbol for the fingering token `R`, `RE`, `L`, or `LE`
(see above) alongside the notes in MUSIC.

HAND is `RIGHT` or `LEFT`.

START is `#t` for the start symbol placed to the left,
or `#f` for the end symbol placed to the right.


## Examples

```lilypond
\relative c'' {
  \ekmSmuflOn #'fingering

  c4 - 2
  c - \finger "*4~~3"
  a _ \finger "th"
  < a - \finger "t" a' - \finger "(m_/_i)" >

  c, \rightHandFinger #1
  e \rightHandFinger #2
  g \rightHandFinger #3
  c \rightHandFinger #4

  \ekmPlayWith #RIGHT ##t c
  \ekmPlayWith #RIGHT ##f g
  \ekmPlayWith #LEFT ##t c
  \ekmPlayWith #LEFT ##f g
}
```
![Fingering instructions examples](images/fingering-instructions-examples.svg)
