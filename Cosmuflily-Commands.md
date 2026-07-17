"cosmufl.ily" defines the following additional commands.


## \\ekm-tuning

```lilypond
\ekm-tuning
```
Draw the selected tuning as markup.


## \\ekm-combine-accidental

```lilypond
\ekm-combine-accidental ALTERATION-1 ALTERATION-2 ARG
```
Combine markup ARG with the accidentals of ALTERATION-1 and 2
according to the selected notation style.

ALTERATION is a rational number,
an [alteration name](https://github.com/tr-igem/ekmelily/wiki/Languages-and-Note-names#alteration-names),
or `'none` which draws no accidental (empty-stencil).

If ALTERATION-2 is `'X` the accidental of ALTERATION-1 is placed
to the right of ARG with `x-padding`.
Else the accidentals are placed centered above and below ARG
with `y-padding`.

Used properties:
- `x-padding` (0.2)
- `y-padding` (0.1)
- `acc-size` (-1) relative to the font size.


## \\ekmScriptAccidental

```lilypond
\ekmScriptAccidental SCRIPT-NAME ALTERATION-1 ALTERATION-2
```
Create a script from SCRIPT-NAME
combined with the accidentals of ALTERATION-1 and 2.

> This does not work if SCRIPT-NAME is different from the internal name,
> such as `marcato` and `dmarcato`.

See also [Scripts and Expressive Marks](Scripts-and-Expressive-Marks).


## \\ekmStartTrillSpanAccidental

```lilypond
\ekmStartTrillSpanAccidental TEMPO ALTERATION
```
Start a trill span whose left edge symbol
is combined with the accidental of ALTERATION. \
Produces LilyPond output if `trill` [switch](SMuFL-Switches) is off.

See also [Trill Spans and Pitches](Trill-Spans-and-Pitches).


## Example

Uses the default tuning 24 and language "nederlands".
Selects the Stein/Zimmermann notation style (`stz`),
and turns on the SMuFL support for scripts and trill spans.
The `+` is optional, since the SMuFL switches won't be recognized
as language names.

```lilypond
ekmFont = "Bravura"
ekmUse = #'(stz + script trill)
\include "cosmufl.ily"

\score {
  \relative c'' {
    c2 ^ \ekmScriptAccidental #'trill #1/4 #'none
    c2 ^ \ekmScriptAccidental #'reverseturn #-3/4 #0
    R1

    c1 \ekmStartTrillSpanAccidental
      #'(-3 . 2)
      #'iseh
    c c2. d4
    \stopTrillSpan
  }
}
```
![Cosmuflily commands example](images/cosmuflily-commands.svg)
