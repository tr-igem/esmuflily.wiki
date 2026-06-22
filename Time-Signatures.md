```
\ekmSmuflOn #'time
```
Draw SMuFL time signatures.

> Note:
> It supports fractional and complex time signatures,
> and the Scheme syntax as introduced in LilyPond 2.26.
> Esmuflily's own previous syntax is still available for older LilyPond.
>
> See `\ekmCompoundMeter` further below.

----

```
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

See the [basic markup command](Basic-Markup-Commands) `\ekm-number`
for time signature digits and precomposed fractions,
and for the properties `bar-thickness` and `xy-padding`.

----

```
\ekmCompoundMeter TIME-SIGNATURE
```
Set a numeric time signature.
A numerator can contain nested fractions for the SMuFL precomposed glyphs.
If specified in a pair, e.g. `(1 . 1/2)`, this is treated
as a single number without a plus sign.

> Note:
> This function is deprecated and should be used only with
> LilyPond prior to 2.26.
> The Scheme syntax of TIME-SIGNATURE, the style of nested fractions,
> and the beaming behavior are different.

Example

```
\ekmCompoundMeter #'((2 4) ((1 . 1/2) 4))
```
For LilyPond 2.26, the same output can be achieved with:
```
\override Timing.TimeSignature.nested-fraction-orientation =
  #'diagonal
\time #'((2 . 4) (3/2 . 4))
\set Timing.beamExceptions = #'()
\set Timing.beatBase = #1/8
\set Timing.beatStructure = 4,3
```


## Cadenza Signatures

```
\ekmCadenzaOn STYLE
```
Start a cadenza like `\cadenzaOn` and set a SMuFL signature.

STYLE: \
`
"X"
"~"
`
