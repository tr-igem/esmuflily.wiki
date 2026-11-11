```lilypond
\ekmSmuflOn #'trill
```
Draw trill spans assembled from SMuFL multi-segment glyphs,
and SMuFL trill pitches.


## \\ekmStartTrillSpan

```lilypond
\ekmStartTrillSpan TEMPO
```
Start a trill span with the style `'trill`.
See also [Multi-segment spanner](Multi-Segment-Spanner). \
Produces LilyPond output if `trill` [switch](SMuFL-Switches) is off.

TEMPO is a number or a pair of numbers (rounded to integer)
for the segments of the spanner, usually in the range 4 to -4.

`\startTrillSpan` is equivalent to `\ekmStartTrillSpan #0`
and to `\ekmStartSpan #'trill #0 ##f`.


## \\ekmPitchedTrill

```lilypond
\ekmPitchedTrill NOTEHEAD-STYLE PARENS-STYLE MAIN-NOTE AUXILIARY-NOTE
```
Draw a trill pitch.
Requires `trill` [switch](SMuFL-Switches) on.

NOTEHEAD-STYLE: See [Note Heads](Note-Heads).

For variable accidentals on AUXILIARY-NOTE see [Cosmuflily](Cosmuflily).

`\pitchedTrill` is equivalent to `\ekmPitchedTrill #'default #'default`.

| PARENS-STYLE | |
|-|-|
| `'default` | accidentalParensLeft |
|  | accidentalParensRight |
| `'bracket` | accidentalBracketLeft |
|  | accidentalBracketRight |

![Trill spans and pitches parens: default bracket](images/trill-spans-and-pitches-parens.svg)

 


## Example

Draws a trill with a SMuFL accidental in three ways.

```lilypond
ekmUse = #'(trill)
\include "cosmufl.ily"

\relative c'' {
  % use markup
  c1 \ekmStartSpan
      #'trill
      #'(-4 . 2)
      #`(,(markup #:concat
            (#:ekm-char #xE566
              #:general-align Y -0.7
                #:fontsize -2
                  #:ekm-char #xE262))
          . 0)
  c2. d4 \stopTrillSpan

  % use a ligature
  c1 \ekmStartSpan
      #'trill
      #'(-4 . 2)
      #'((#xE262 #xE566) . 0)
  c2. d4 \stopTrillSpan

  % use a Cosmuflily command
  c1 \ekmStartTrillSpanAccidental
      #'(-4 . 2)
      #1/2
  c2. d4 \stopTrillSpan
}
```
![Trill spans and pitches - accidentals example](images/trill-spans-and-pitches-accidentals-example.svg)
