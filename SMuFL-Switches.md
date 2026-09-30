## \\ekmSmuflOn, \\ekmSmuflOff

```lilypond
\ekmSmuflOn ARG
```
```lilypond
\ekmSmuflOff ARG
```
Turn the SMuFL support on and off, respectively, for one or more types
of graphical objects.

ARG is:
- a single symbol `TYPE`
- a list of symbols `'(TYPE ...)`
- a list of symbols `'(- TYPE ...)`
  meaning all types except for TYPE ...

These commands set/undo context and grob properties (usually the stencil)
in the current bottom context, except for `colon` and `segno`
which cannot be turned off.

Any other symbol except the following is silently ignored.

| TYPE            | Graphical object |
|-----------------|------------------|
| `all`           | All following types
| `systemstart`   | [System start delimiters](System-Start-Delimiters)
| `colon`         | [Colon bar lines](Colon-and-Segno-Bar-Lines)
| `segno`         | [Segno bar lines](Colon-and-Segno-Bar-Lines)
| `clef`          | [Clefs and clef modifiers](Clefs)
| `time`          | [Time signatures](Time-Signatures)
| `metronome`     | [Metronome marks](Metronome-Marks)
| `notehead`      | [Note heads](Note-Heads)
| `dot`           | [Augmentation dots](Augmentation-Dots)
| `flag`          | [Flags and grace note slashes](Flags-and-Grace-Note-Slashes)
| `rest`          | [Rests and multi-measure rests](Rests)
| `script`        | [Scripts and expressive marks](Scripts-and-Expressive-Marks)
| `dynamic`       | [Absolute dynamic marks](Dynamics)
| `lv`            | [Laissez vibrer](Laissez-Vibrer)
| `tremolo`       | [Tremolo marks](Tremolo-Marks)
| `arpeggio`      | [Arpeggios](Arpeggios)
| `percent`       | [Percent repeats](Percent-Repeats)
| `textspan`      | [Text spans](Multi-Segment-Spanner)
| `trill`         | [Trill spans and pitches](Trill-Spans-and-Pitches)
| `tuplet`        | [Tuplet numbers](Tuplet-Numbers)
| `fingering`     | [Fingering instructions](Fingering-Instructions)
| `stringnumber`  | [String number indications](String-Number-Indications)
| `pedal`         | [Piano pedals](Piano-Pedals)
| `fbass`         | [Figured bass](Figured-Bass)
| `lyric`         | [Lyric text](Lyrics)
| `chord`         | [Chord name symbols](Chord-Name-Symbols)


## Example

Demonstrates possible places for SMuFL switches:\
a `\with` block, a `\layout` block, and in the music stream.

Note that `\ekmTremolo` works independent of the `tremolo` switch
which is turned on after that.

```lilypond
\new Staff \with {
  \ekmSmuflOn #'trill
}
\relative c'' {
  \ekmSmuflOn #'notehead
  \override NoteHead.style = #'triangle
  c4 a
  \ekmSmuflOff #'notehead
  \revert NoteHead.style

  \autoBeamOff
  a8
  \override Flag.style = #'straight
  a <a d> a16 <a d>
  \revert Flag.style

  \ekmPitchedTrill #'slash #'bracket
  d2 \ekmStartTrillSpan #'(-4 . 0)
  e d4 c8. a16
  \stopTrillSpan

  \ekmTremolo unmeasured
  { c4:16 a: }

  \ekmSmuflOn #'tremolo
  { c4:16 a: }
}
\layout {
  \context {
    \Score
    \ekmSmuflOn #'(flag dot)
  }
}
```
![SMuFL switches example](images/smufl-switches.svg)
