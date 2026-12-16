```lilypond
\ekmSmuflOn #'time
```
Draw SMuFL time signatures.

> It supports fractional and complex time signatures,
> and the Scheme syntax as introduced in LilyPond 2.26,
> and multiple C time signatures introduced in LilyPond 2.27.
>
> Esmuflily's own previous syntax is still available for older LilyPond.
> See `\ekmCompoundMeter` further below.

 


## \\ekm-compound-meter

```lilypond
\ekm-compound-meter TIME-SIGNATURE
```
Draw a numeric time signature as markup.
Sets a large plus between fractions, and a small plus within numerators.

It provides some additional property values:
- `denominator-style`:
  `'diagonal` or `'slash` draws fractions with a large slash.
- `nested-fraction-orientation`:
  `'diagonal` or `'slash` draws nested fractions with a slash
  or as a precomposed glyph.
- `note-head-style`:
  Any style of a [note head](Note-Heads)
  or of a [precomposed note](Note-Heads#note-markup).

Used properties:
- `font-size` (0)
- `denominator-style` ('default)
- `nested-fraction-mixed` (#t)
- `nested-fraction-orientation` ('default)
- `nested-fraction-relative-font-size` ('())
- `note-dots-direction` (CENTER)
- `note-flag-style` ('())
- `note-head-style` ('metronome)
- `note-staff-position` (-2)
- `bar-thickness` (0.25) used if no slash glyph is available.
- `xy-padding` (0.1)

| | |
|-|-|
| `4/4` | timeSigCommon |
| `2/2` | timeSigCutCommon |
| plus | timeSigPlus |
|  | timeSigPlusSmall |
| slash | timeSigFractionalSlash |
|  | timeSigSlash |

See [\\ekm-number](Basic-Markup-Commands#ekm-number)
for time signature digits and precomposed fractions,
and for the properties `bar-thickness` and `xy-padding`.

 


## \\ekmSenzaMisuraTimeSignature

```lilypond
\ekmSenzaMisuraTimeSignature STYLE
```
Set a SMuFL time signature for `\senzaMisura`.
See [\\ekmCadenzaOn](#cadenza-signatures) for STYLE (usually `"X"`).

 


## \\ekmCompoundMeter

```lilypond
\ekmCompoundMeter TIME-SIGNATURE
```
Set a numeric time signature.
A numerator can contain nested fractions for the SMuFL precomposed glyphs.
If specified in a pair, e.g. `(1 . 1/2)`, this is treated
as a single number without a plus sign.

> [!WARNING]
> This function is deprecated and should be used only with
> LilyPond prior to 2.26.
> The Scheme syntax of TIME-SIGNATURE, the style of nested fractions,
> and the beaming behavior are different.

The same output as with
```lilypond
\ekmCompoundMeter #'((2 4) ((1 . 1/2) 4))
```
can be achieved for LilyPond 2.26 with
```lilypond
\override Timing.TimeSignature.nested-fraction-orientation =
  #'diagonal
\time #'((2 . 4) (3/2 . 4))
\set Timing.beamExceptions = #'()
\set Timing.beatBase = #1/8
\set Timing.beatStructure = 4,3
```

 


## Examples

```lilypond
\new Staff \with {
  \ekmSmuflOn #'time
}
\relative c'' {
  \time #'((1 . 4) (3 . 8))
  \repeat unfold 5 c8

  \once \override Timing.TimeSignature.denominator-style =
    #'diagonal
  \time #'((1 . 4) (3 . 8))
  \repeat unfold 5 c8

  \override Timing.TimeSignature.nested-fraction-orientation =
    #'horizontal
  \time #'(5/2 . 4)
  c2 r8

  \override Timing.TimeSignature.nested-fraction-orientation =
    #'diagonal
  \time #'(5/2 . 4)
  c2 r8
}
```
![Time signatures example 1](images/time-signatures-example-1.svg)

```lilypond
\new Staff \with {
  \ekmSmuflOn #'time
}
\relative c'' {
  \override Timing.TimeSignature.denominator-style =
    #'note
  \time #'(((1 2 3) . 8) (2 . 8/3))
  \repeat unfold 12 c8
}
```
![Time signatures example 2](images/time-signatures-example-2.svg)

 


Cadenza Signatures
------------------

```lilypond
\ekmCadenzaOn STYLE
```
Start a cadenza like `\cadenzaOn` and set a SMuFL time signature.

| STYLE | |
|-|-|
| `"X"` | timeSigX |
| `"~"` | timeSigOpenPenderecki |

![Cadenza signatures: X ~](images/time-signatures-cadenza.svg)
