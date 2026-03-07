```
\ekmSmuflOn #'trill
```
Draw trill spans assembled from SMuFL multi-segment glyphs,
and SMuFL trill pitches.

----

```
\ekmStartTrillSpan TEMPO
```
Start a trill span with the style `trill`.
See also [Multi Segment Spanner](Multi-Segment-Spanner). \
Produces LilyPond output if `trill` [switch](SMuFL-Switches) is off.

TEMPO is a number or a pair of numbers (rounded to integer)
for the segments of the spanner, usually in the range 4 to -4.

`\startTrillSpan` is equivalent to `\ekmStartTrillSpan #0`
and to `\ekmStartSpan #'trill #0 ##f`.

----

```
\ekmPitchedTrill NOTEHEAD-STYLE PARENS-STYLE MAIN-NOTE AUXILIARY-NOTE
```
Draw a trill pitch.
Requires `trill` [switch](SMuFL-Switches) on.

NOTEHEAD-STYLE: See [Note Heads](Note-Heads).

PARENS-STYLE: \
`
default
bracket
`

For variable accidentals on AUXILIARY-NOTE see
[Ekmelily](https://github.com/tr-igem/ekmelily).

`\pitchedTrill` is equivalent to `\ekmPitchedTrill #'default #'default`.
