```
\ekmSmuflOn ARG
```

```
\ekmSmuflOff ARG
```

Turn the SMuFL support on and off, respectively, for one or more types
of graphical objects.

ARG is:
- a single symbol TYPE
- a list of symbols `'(TYPE ...)`
- a list of symbols `'(- TYPE ...)`
  meaning all types except for TYPE ...

These commands set/undo context and grob properties (usually the stencil)
in the current bottom context, except for `colon` and `segno`.

Any other symbol except the following is silently ignored.

| TYPE            | Graphical object |
|-----------------|------------------|
| `all`           | All following types
| `clef`          | Clefs and clef modifiers
| `time`          | Time signatures
| `notehead`      | Note heads
| `dot`           | Augmentation dots
| `flag`          | Flags and grace note slashes
| `rest`          | Rests and multi-measure rests
| `systemstart`   | System start delimiters
| `dynamic`       | Absolute dynamic marks
| `script`        | Scripts
| `textspan`      | Text span
| `trill`         | Trill span and trill pitch
| `lv`            | Laissez vibrer
| `colon`         | Colon bar lines (cannot be turned off)
| `segno`         | Segno bar lines (cannot be turned off)
| `percent`       | Percent repeats
| `tremolo`       | Tremolos
| `arpeggio`      | Arpeggios
| `tuplet`        | Tuplet numbers
| `fingering`     | Fingering instructions
| `stringnumber`  | String number indications
| `pedal`         | Piano pedals
| `fbass`         | Figured bass
| `lyric`         | Lyric text
| `chord`         | Chord name symbols


Example
-------

Demonstrates possible places for SMuFL switches:
a `\with` block, a `\layout` block, and in the music stream.
Note that `\ekmTremolo` works independent of the `tremolo` switch
which is turned on after that.

```lilypond
\score {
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

    \override Flag.style = #'default
    \ekmPitchedTrill #'slash #'bracket
    d2 \ekmStartTrillSpan #'(-4 . 0)
    e d4 c8. a16
    \stopTrillSpan

    \ekmTremolo unmeasured { c4:16 a: }

    \ekmSmuflOn #'tremolo
    { c4:16 a: }
  }
  \layout {
    \context {
      \Score
      \ekmSmuflOn #'(flag dot)
    }
  }
}
```
![SMuFL switches example](images/smufl-switches.svg)
