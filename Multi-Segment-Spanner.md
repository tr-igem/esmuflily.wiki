```
\ekmSmuflOn #'textspan
```
Draw text spans assembled from SMuFL multi-segment glyphs.

----

```
\ekmSmuflOn #'trill
```
Draw trill spans assembled from SMuFL multi-segment glyphs,
and SMuFL trill pitches. \
See also [Trill Spans](Trill-Spans-and-Pitches).

----

```
\ekmStartSpan STYLE TEMPO ATTACHMENT
```
Start a text span or trill span. \
Produces LilyPond output if `textspan` [switch](SMuFL-Switches) is off.

STYLE `'trill` starts a [trill span](Trill-Spans-and-Pitches).
A second style can be added to draw other glyphs, e.g. `'trill-vibrato-large`.
Any other style starts a text span.
An undefined style like `'dashed-line` produces normal LilyPond output.

TEMPO is a number or a pair of numbers (rounded to integer)
for the segments of the spanner.
0 is the main (medium) segment.
Positive values mean faster (narrower) segments.
Negative values mean slower (wider) segments.
A pair `'(A . B)` draws all segments from A through B,
evenly distributed over the spanner.
The available range of numbers depends on the style.

ATTACHMENT is an [EXTEXT](Extended-Text)
or a pair `'(EXTEXT-LEFT . EXTEXT-RIGHT)` for the edge symbols.
A single [EXTEXT](Extended-Text) is equivalent to `'(EXTEXT . 0)`.
It must be specified in a pair if itself is a list.

`#f` draws the standard glyph on the left and right edge
according to the style.

----

```
\ekmStartSpanMusic STYLE TEMPO ATTACHMENT MUSIC
```
Start a text span or trill span at MUSIC. \
This is a music function that doesn't need the `textspan`
or `trill` [switch](SMuFL-Switches) turned on.


| STYLE | |
|-|-|
| `'trill` | |
| left | ornamentTrill |
| `4` | wiggleTrillFastest |
|  | : |
| `0` | wiggleTrill |
|  | : |
| `-4` | wiggleTrillSlowest |
| `'vibrato` | |
| left | wiggleVibratoStart |
| `3` | wiggleVibratoMediumFastest |
|  | : |
| `0` | wiggleVibratoMediumFast |
|  | : |
| `-3` | wiggleVibratoMediumSlowest |
| `'vibrato-small` | |
| left | wiggleVibratoStart |
| `3` | wiggleVibratoSmallFastest |
|  | : |
| `0` | wiggleVibratoSmallFast |
|  | : |
| `-3` | wiggleVibratoSmallSlowest |
| `'vibrato-smallest` | |
| left | wiggleVibratoStart |
| `3` | wiggleVibratoSmallestFastest |
|  | : |
| `0` | wiggleVibratoSmallestFast |
|  | : |
| `-3` | wiggleVibratoSmallestSlowest |
| `'vibrato-large` | |
| left | wiggleVibratoStart |
| `3` | wiggleVibratoLargeFastest |
|  | : |
| `0` | wiggleVibratoLargeFast |
|  | : |
| `-3` | wiggleVibratoLargeSlowest |
| `'vibrato-largest` | |
| left | wiggleVibratoStart |
| `3` | wiggleVibratoLargestFastest |
|  | : |
| `0` | wiggleVibratoLargestFast |
|  | : |
| `-3` | wiggleVibratoLargestSlowest |
| `'circular` | |
| left | wiggleCircularStart |
| `4` | wiggleCircularSmall |
|  | : |
| `0` | wiggleCircular |
|  | : |
| `-4` | wiggleCircularLargest |
| right | wiggleCircularEnd |
| `'circular-constant` | |
| `2` | wiggleCircularConstantLarge |
| `1` | wiggleCircularConstant |
| `0` | wiggleCircularConstant |
| `-1` | wiggleCircularConstantFlipped |
| `-2` | wiggleCircularConstantFlippedLarge |
| `'wavy` | |
| `1` | wiggleWavyNarrow |
| `0` | wiggleWavy |
| `-1` | wiggleWavyWide |
| `'square` | |
| `1` | wiggleSquareWaveNarrow |
| `0` | wiggleSquareWave |
| `-1` | wiggleSquareWaveWide |
| `'sawtooth` | |
| `1` | wiggleSawtoothNarrow |
| `0` | wiggleSawtooth |
| `-1` | wiggleSawtoothWide |
| `'beam` | |
| `7` | beamAccelRit15 |
|  | : |
| `0` | beamAccelRit8 |
|  | : |
| `-7` | beamAccelRit1 |
| right | beamAccelRitFinal |


## Examples

```lilypond
\relative c'' {
  \ekmSmuflOn #'textspan

  c1 \ekmStartSpan
       #'vibrato
       #'(3 . -3)
       ##f
  c c \stopTextSpan

  \textSpannerDown
  d1 \ekmStartSpan
       #'wavy
       #'(0 . -6)  % this range uses Ekmelos glyphs
       #'((#xE651 #xE652) . #xE653)
  d d \break d d d d \stopTextSpan
  \textSpannerNeutral

  c1 \ekmStartSpan
       #'beam
       #'(-5 . 5)
       ##f
  c c \stopTextSpan
}
\layout {
  \context {
    \Score
    \omit BarNumber
  }
}
```
![Multi-segment spanner example](images/multi-segment-spanner-example.svg)
