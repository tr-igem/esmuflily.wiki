Cosmuflily = Esmuflily + Ekmelily

Combine Esmuflily with [Ekmelily](https://github.com/tr-igem/ekmelily)
which supports accidentals and key signatures in several tunings,
for a full [SMuFL](http://www.smufl.org/) support.


Usage
-----

Install from the Ekmelily folder
[ly](https://github.com/tr-igem/ekmelily/blob/main/ly)
the file for the desired tuning, e.g. "ekmel-24.ily",
and the main include file "ekmel-main.ily",
as well as the [Esmuflily files](Usage)
together with "cosmufl.ily".

Add the following lines near the top of your LilyPond input file.
`ekmFont` and `ekmUse` are optional but must be placed before `\include`.

```lilypond
ekmFont = "FONT"
ekmUse = USE
\include "cosmufl.ily"
```

USE is a sequence of tuning, notation style, and language
(each is optional),
followed by any number of SMuFL [switches](SMuFL-Switches),
either as a string separated by whitespace,
or as a list of symbols or strings.

Tuning can also be a number. It must be the first item if any.
The default is 24 (includes "ekmel-24.ily").

Style and language are recognized only if defined in the selected tuning.
The language name takes precedence in case of identical names
(`arabic` in tuning "arabic" and `thm` in tuning 53).
The default language is `nederlands` in most tunings.
The default style is `stc` (Stein/Couper) in tuning 24.

The SMuFL switches can be preceded by a `+`,
or by a `-` which turns on all but the specified switches.
The default is `all` (equivalent to a sole `-`).

"cosmufl.ily" includes
"esmufl.ily" and the Ekmelily file for the selected tuning,
and calls `\ekmStyle`, `\language`, and `\ekmSmuflOn` (in the Score context).

### USE Examples

- Set tuning 31, Standard style, language `nederlands`, and all switches. \
  `ekmUse = 31`

- Set tuning 24, Stein/Couper style, language `english`, and all switches. \
  `ekmUse = "english"`

- Set tuning 5-limit JI, Extended Helmholtz-Ellis style, language `nederlands`,
  and all switches. \
  `ekmUse = "5JI he"`

- Set tuning 24, Gould style, language `italiano`, and switch for note heads. \
  `ekmUse = #'(italiano go notehead)`

- Set tuning 72, Sims style, language `svenska`,
  and all switches except for colon and segno bar lines. \
  `ekmUse = #'(72 sims svenska - colon segno)`


Example
-------

Adaption of a sample from [LilySMuFL](https://github.com/backseatviolist/lilysmufl)
by Nathan Ho, Joram Berger
where `\niente` is replaced with `\n`.

```lilypond
\include "cosmufl.ily"

\relative c' {
  \clef alto
  \time 3/4
  c4-.(\f\< d4-. es4-.) |
  \time 4/4
  fis8.---\trill\sfz\> e!16\downbow d16->\n r16 r8 c2-\prall |
  \time 2/2
  \clef treble
  r2-\fermata c8( eeh8)-^ \tuplet 3/2 { eeh8( gisih8 b')-! } |
  c,,4. c8 c4.. c16 |
}
```
![Cosmuflily example](images/cosmuflily-example-1.svg)
