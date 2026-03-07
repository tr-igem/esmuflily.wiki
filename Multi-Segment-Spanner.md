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

STYLE: \
`
trill
vibrato
vibrato-small
vibrato-smallest
vibrato-large
vibrato-largest
circular
circular-constant
wavy
square
sawtooth
beam
`

The style `trill` starts a [trill span](Trill-Spans-and-Pitches).
A second style can be added to draw other glyphs, e.g. `trill-vibrato-large`.
Any other style starts a text span.
An undefined style like `dashed-line` produces normal LilyPond output.

TEMPO is a number or a pair of numbers (rounded to integer)
for the segments of the spanner.
0 is the main (medium) segment.
Positive values mean faster (narrower) segments.
Negative values mean slower (wider) segments.
A pair `'(A . B)` draws all segments from A through B,
evenly distributed over the spanner.
The available range of numbers depends on the style.

ATTACHMENT is an [EXTEXT](Extended-Text)
or a pair '(EXTEXT-LEFT . EXTEXT-RIGHT) for the edge symbols.
A single EXTEXT is equivalent to `'(EXTEXT . 0)`.
It must be specified in a pair if itself is a list.

`#f` draws the standard glyph on the left and right edge
according to the style.

----

```
\ekmStartSpanMusic STYLE TEMPO ATTACHMENT MUSIC
```
Start a text span or trill span at MUSIC. \
This is a music function that doesn't require the `textspan`
or `trill` [switch](SMuFL-Switches) on.
