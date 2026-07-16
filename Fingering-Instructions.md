```lilypond
\ekmSmuflOn #'fingering
```
Draw SMuFL fingering instructions specified with a digit or with `\finger`,
as well as right-hand fingerings specified with `\rightHandFinger`,
both using `\ekm-finger`.

> The `\thumb` command always produces normal LilyPond output.
> Use `\finger "th"` to draw the corresponding SMuFL glyph.


## \\ekm-finger

```lilypond
\ekm-finger DEFINITION
```
Draw a fingering instruction according to [DEFINITION](Definition-String) as markup.
If DEFINITION has the prefix `*` the italic style of some symbols
(digits and brackets) is drawn.

| | |
|-|-|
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

See [\\ekm-number](Basic-Markup-Commands#ekm-number)
for fingering digits.


## \\ekmPlayWith

```lilypond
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
