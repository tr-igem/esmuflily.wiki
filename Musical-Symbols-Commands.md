## Clefs

```
\ekmSmuflOn #'clef
```
Draw SMuFL clefs and clef modifiers.

Additional SMuFL clefs: \
`
bridge
accordion
percussion
varpercussion
semipitched
varsemipitched
indiandrum
`

----

```
#(set! ekm:clef-change-font-size '(SPECIAL-SIZE . NORMAL-SIZE))
```
Set the relative font size for change clefs.
The standard value is `(1.5 . -2)`.


## Time Signatures

```
\ekmSmuflOn #'time
```
Draw SMuFL time signatures.

----

```
\ekmCompoundMeter TIME-SIGNATURE
```
Set the numeric time signature.

----

```
\ekm-compound-meter TIME-SIGNATURE
```
Draw the numeric time signature as markup.

Compound meters use the large plus sign between fractions and
the small plus sign between the numbers in a numerator.
Some rational numbers can be part of a numerator.
If specified in a pair, e.g. `(1 . 1/2)`, this is treated
as a single number without a plus sign in between.


### Cadenza Signatures

```
\ekmCadenzaOn STYLE
```
Start a cadenza like `\cadenzaOn` and set a SMuFL signature.

STYLE: \
`
"X"
"~"
`


## Staff Dividers and Separators

```
\ekmStaffDivider DIRECTION
```
Draw the next barline with an indicator to split or recombine
the staff and set a `\break`.

DIRECTION specifies the type of indicator (arrow).

----

```
system-separator-markup = \ekmSlashSeparator SIZE
```
Draw a system separator mark, corresponding to SIZE
(set within a `\paper` block).

SIZE: 0, 1, >1


## Note Heads

```
\ekmSmuflOn #'notehead
```
Draw SMuFL note heads.
The `harmonic` and `cross` glyphs are also used with commands
like `\harmonic` and `\xNote`.

The style can be set with `\override NoteHead.style = #STYLE`.

STYLE: \
`
default
harmonic
harmonic-black
harmonic-white
harmonic-mixed
harmonic-wide
diamond
cross
plus
xcircle
withx
slashed
backslashed
slash
slash-muted
circled
circled-large
triangle
triangle-up
triangle-down
arrow
arrow-up
arrow-down
round
round-large
round-dot
round-dot-large
round-slashed
round-slashed-large
square
square-large
baroque
`


### Shape Note Heads

All forms in LilyPond are supported, but some note heads of Feta
don't have exact matches in SMuFL, e.g.
the thin shapes of `\southernHarmonyHeads`
and the reversed shapes for stem up of `\funkHeads`.


### Note Name Note Heads

```
\ekmNameHeads
```
```
\ekmNameHeadsMinor
```
```
\ekmNameHeadsTi
```
```
\ekmNameHeadsTiMinor
```
Draw note heads with solfège (easy play) note names. \
Require `notehead` [switch](SMuFL-Switches) on.


### Note Clusters

```
\ekmMakeClusters MUSIC
```
Draw clusters instead of chords in MUSIC, consisting of a bottom
and a top note head, and ignoring inner notes of the chords
("Cowell clusters").

STYLE: \
`
default
harmonic
square
`


### Note Head Markup

```
\ekm-note-by-number STYLE LOG DOTS DIRECTION
```
Draw a note with augmentation dots as markup.
It does not support stem lengths.

STYLE: \
`
note
metronome
` \
or one of the [note head](#note-heads) styles.

LOG is usually in the range -1 to 10.


## Augmentation Dots

```
\ekmSmuflOn #'dot
```
Draw SMuFL augmentation dots.


## Flags and Grace Note Slashes

```
\ekmSmuflOn #'flag
```
Draw SMuFL flags and grace note slashes with `\slashedGrace`.

The style can be set with `\override Flag.style = #STYLE`.

STYLE: \
`
default
`


## Rests

```
\ekmSmuflOn #'rest
```
Draw SMuFL rests and multi-measure rests,
as well as SMuFL time signature digits for multi-measure rest numbers.

The style can be set with `\override Rest.style = #STYLE`.

STYLE: \
`
default
classical
z
`


### Rest Markup

```
\ekm-rest-by-number LOG DOTS
```
Draw a rest with augmentation dots as markup.
The dots are vertically centered, contrary to `\rest-by-number`.

LOG is in the range -3 to 10.

Used properties:
- `font-size` (0)
- `ledgers` ('(-1 0 1))
- `style` ('())

----

```
\ekm-multi-measure-rest-by-number MEASURES
```
Draw a multi-measure rest as markup,
with the number placed centered above unless it is 1.

Used properties:
- `font-size` (0)
- `expand-limit` (10)
- `style` ('())
- `word-space`
- `width` (8)
- `multi-measure-rest-number` (#t)

----

```
\ekm-rest DURATION
```
Draw either a rest or a multi-measure rest as markup.


## System Start Delimiters

```
\ekmSmuflOn #'systemstart
```
Draw SMuFL system start delimiters, using `\ekm-system-start`.

----

```
\ekm-system-start STYLE HEIGHT
```
Draw a system start delimiter of HEIGHT in staff units as markup.

STYLE: \
`
brace
bracket
`

Used property:
- `font-size` (0)


## Dynamics

```
\ekmSmuflOn #'dynamic
```
Draw SMuFL absolute dynamic marks, using `\ekm-dynamic`.

----

```
\ekm-dynamic DEFINITION
```
Draw a dynamic symbol according to [DEFINITION](Definition-String) as markup.

DEFINITION must be either a single token or a sequence of the letters
f, m, n, p, r, s, z, whose corresponding symbols are concatenated.
This is slightly different from the usual interpretation
of definition strings.

----

```
\ekmParensDyn STYLE DYNAMIC-MARK
```
Draw the absolute dynamic mark parenthesized.

STYLE: \
`
default
bracket
brace
angle
`

----

```
\ekmParensHairpin STYLE
```
Draw the subsequent hairpin parenthesized.

STYLE: \
`
default
bracket
`


## Scripts and Expressive Marks

```
\ekmSmuflOn #'script
```
Draw SMuFL scripts for expressive marks
like articulations, ornamentations, performance indications,
fermatas, repeat signs, etc.

----

```
\ekmScript SCRIPT-NAME #'(EXTEXT-UP . EXTEXT-DOWN)
```
```
\ekmScript SCRIPT-NAME EXTEXT
```
Create a script from [EXTEXT](Extended-Text),
either a pair for up and down, or a single value for both directions.
If the latter is a list it must be enclosed in a list. \
Produces LilyPond output if `script` [switch](SMuFL-Switches) is off.

SCRIPT-NAME is the symbol of an existing script like
`accent`, `marcato`, `trill`, `turn`, `upbow`, `open`, `segno`, etc.
It determines the vertical positioning of the script.

----

```
\ekmScriptSmall SCRIPT-NAME #'(EXTEXT-UP . EXTEXT-DOWN)
```
```
\ekmScriptSmall SCRIPT-NAME EXTEXT
```
Create a script with a 3 steps smaller font size. \
Produces LilyPond output if `script` [switch](SMuFL-Switches) is off.


## Multi-segment Spanner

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
See also [Trill Spans and Pitches](#trill-spans-and-pitches).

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

The style `trill` starts a [trill span](#trill-spans-and-pitches).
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


## Trill Spans and Pitches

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
See also [Multi-segment Spanner](#multi-segment-spanner). \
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

NOTEHEAD-STYLE: See [Note Heads](#note-heads).

PARENS-STYLE: \
`
default
bracket
`

For variable accidentals on AUXILIARY-NOTE see
[Ekmelily](https://github.com/tr-igem/ekmelily).

`\pitchedTrill` is equivalent to `\ekmPitchedTrill #'default #'default`.


## Laissez Vibrer

```
\ekmSmuflOn #'lv
```
Draw SMuFL laissez vibrer ties.

----

```
\ekmLaissezVibrer SIZE
```
Draw a laissez vibrer tie after a note, corresponding to SIZE. \
Produces LilyPond output if `lv` [switch](SMuFL-Switches) is off.

SIZE: Any number.

`\laissezVibrer` is equivalent to `\ekmLaissezVibrer #0`.


## Breathing Signs and Caesuras

```
\ekmBreathing EXTEXT
```
Draw a breathing sign or caesura from [EXTEXT](Extended-Text).


## Colon and Segno Bar Lines

```
\ekmSmuflOn #'colon
```
Draw SMuFL colon bar lines.

----

```
\ekmSmuflOn #'segno
```
Draw SMuFL segno bar lines.

Note that both, `colon` and `segno`
are set independently of a context and cannot be turned off.


## Percent Repeats

```
\ekmSmuflOn #'percent
```
Draw SMuFL percent repeats.


## Tremolo Marks

```
\ekmSmuflOn #'tremolo
```
Draw SMuFL tremolo marks on stems.

The style can be set with `\override StemTremolo.shape = #STYLE`.

STYLE: \
`
beam-like
fingered
`

----

```
\ekmTremolo EXTEXT MUSIC
```
Draw a tremolo mark from [EXTEXT](Extended-Text) on the stems
of the tremolo notes in MUSIC, independent of the subdivision `:N`,
and independent of the `tremolo` switch.
A list of code points or a markup is centered horizontally, while
a single code point is assumed being a centered stem decoration.

Some strings are defined as names of symbols: \
`
buzzroll
penderecki
stockhausen
unmeasured
unmeasuredS
`


## Stem Decorations

```
\ekmStem EXTEXT MUSIC
```
Draw a symbol from [EXTEXT](Extended-Text) vertically centered
on the stems in MUSIC.
A list of code points or a markup is centered horizontally, while
a single code point is assumed being a centered stem decoration.

Some strings are defined as names of symbols: \
`
sprechgesang
halbGesungen
sussurando
damp
stringNoise
multiphonics
bowBehindBridge
bowOnBridge
bowOnTailpiece
fouette
vibrato
rimShot
crush
deadNote
swish
turnRight
turnLeft
turnRightLeft
`


## Arpeggios

```
\ekmSmuflOn #'arpeggio
```
Draw SMuFL arpeggios.

The style can be set with `\override Arpeggio.style = #STYLE`.

STYLE: \
`
default
swash
`

----

```
\ekmArpeggioNormal
```
```
\ekmArpeggioArrowUp
```
```
\ekmArpeggioArrowDown
```
Use these commands instead of `\arpeggioNormal` etc.
which turn off the SMuFL support.


## Ottavation

```
\set Staff.ottavationMarkups = #(ekm-ottavation STYLE)
```
Set the ottavation style.

STYLE: \
`
numbers
ordinals
simple-ordinals
ordinals-b
ordinals-bassa
numbers-ba
ordinals-ba
`

----

```
\ekm-ottavation DEFINITION
```
Draw an ottavation text according to [DEFINITION](Definition-String) as markup.


## Tuplet Numbers

```
\ekmSmuflOn #'tuplet
```
Draw SMuFL tuplet numbers as numerator only.
Set the first formatting function below,
so this switch is not required if one of these functions
is set explicitly.

----

```
ekm-tuplet-number::calc-denominator-text
```
```
ekm-tuplet-number::calc-fraction-text
```
```
(ekm-tuplet-number::non-default-tuplet-denominator-text NUM)
```
```
(ekm-tuplet-number::non-default-tuplet-fraction-text NUM DENOM)
```
```
(ekm-tuplet-number::append-note-wrapper FUNCTION DURATION)
```
```
(ekm-tuplet-number::fraction-with-notes NUM-DURATION DENOM-DURATION)
```
```
(ekm-tuplet-number::non-default-fraction-with-notes NUM NUM-DURATION DENOM DENOM-DURATION)
```
Tuplet formatting functions.
The last three draw `metronome` style notes for the specified durations.

----

```
(ekm-tuplet-number NUM DENOM)
```
Draw NUM:DENOM, or NUM only if DENOM is 0.
Use the actual tuplet fraction for NUM or DENOM if `#f` is specified.
It is called by the first four functions above,
i.e. they are equivalent to:
```
(ekm-tuplet-number #f 0)
(ekm-tuplet-number #f #f)
(ekm-tuplet-number NUM 0)
(ekm-tuplet-number NUM DENOM)
```


## Fingering Instructions

```
\ekmSmuflOn #'fingering
```
Draw SMuFL fingering instructions specified with a digit or with `\finger`,
as well as right-hand fingerings specified with `\rightHandFinger`,
both using `\ekm-finger`.

> The `\thumb` command always produces normal LilyPond output.
> Use `\finger "th"` to draw the corresponding SMuFL glyph.

----

```
\ekm-finger DEFINITION
```
Draw a fingering instruction according to [DEFINITION](Definition-String) as markup.
If the first character is `*` the `italic` style symbols are drawn,
else the `default` symbols.

----

```
\ekmPlayWith HAND START MUSIC
```
Draw the symbol for the fingering token `R`, `RE`, `L`, or `LE`
alongside the notes in MUSIC.

HAND is `RIGHT` or `LEFT`.

START is `#t` for the start symbol placed to the left,
or `#f` for the end symbol placed to the right.


## String Number Indications

```
\ekmSmuflOn #'stringnumber
```
Draw SMuFL string number indications specified with `\NUMBER`,
using `\ekm-string-number`.

> `\romanStringNumbers` overrides the SMuFL switch
> so that reverting with `\arabicStringNumbers`
> produces normal LilyPond output.

----

```
\ekm-string-number ARG
```
Draw a string number indication as markup.

ARG is a number or string.
For a number or a string representing a number,
either the defined symbol is drawn
or the number with the normal text font and a circle around.
Any other string, e.g. a Roman numeral, is drawn in italic style.


## Piano Pedals

```
\ekmSmuflOn #'pedal
```
Draw SMuFL piano pedals for sustain, sostenuto, and una corda,
using `\ekm-piano-pedal`.

----

```
\ekm-piano-pedal DEFINITION
```
Draw piano pedal symbols according to [DEFINITION](Definition-String) as markup.


## Harp Pedals

```
\ekm-harp-pedal DEFINITION
```
Draw a harp pedal diagram according to [DEFINITION](Definition-String) as markup.
Space between tokens is ignored.

----

```
\ekm-harp-change EXTEXT Y
```
Draw [EXTEXT](Extended-Text) as markup with an ellipse translated vertically by Y.
Used by change tokens such as `"o^"`.


## Fret Diagrams

```
\ekm-fret-diagram-terse DEFINITION
```
Draw a fret diagram according to [DEFINITION](Definition-String) as markup.
Fingering is always placed below.

Used properties:
- `fret-diagram-details top-fret-thickness` (3):
  A value > 1 draws the "…Nut" glyph.
- `fret-diagram-details finger-code` (#t):
  `'none` draws no fingering.
- `fret-diagram-details finger-style` (`'sans`)


## Accordion Registers

```
\ekm-accordion NAME
```
Draw an accordion register symbol as markup.

NAME has a prefix for the register style separated by a space.

- `"d …"`: Discant. `"d"` is the default prefix and can be omitted.
- `"sb …"`: Standard bass
- `"sb4 …"`: Standard bass, four reed
- `"sb5 …"`: Standard bass, five reed
- `"sb6 …"`: Standard bass, six reed
- `"fb …"`: Free bass
- `"sq …"`: Square

Most of the symbols use precomposed glyphs.
The others are composed using accdnCombRH3RanksEmpty (U+E8C6) etc.

> The module `(scm accreg)` is not required.

----

```
\ekmAccordion NAME
```
Set an accordion register symbol as a standalone music event.
This is equivalent to `<> ^ \markup \ekm-accordion NAME`.


## Accordion Ricochet

```
\ekmRicochet NUMBER
```
Draw a ricochet symbol as an expressive mark (script). \
Produces LilyPond output if `script` [switch](SMuFL-Switches) is off.

NUMBER: 2 - 6

----

```
\ekmStemRicochet NUMBER MUSIC
```
Draw a ricochet symbol vertically centered on the stems in MUSIC.

NUMBER: 2 - 6


## Falls and Doits

```
\ekmBendAfter STYLE DIRECTION
```
Draw a fall or doit (lift) symbol after a note.

STYLE: \
`
bend
rough
smooth
`

----

```
\ekmScoop DIRECTION MUSIC
```
Draw a scoop or plop symbol to the left of each note in MUSIC.


## Figured Bass

```
\ekmSmuflOn #'fbass
```
Draw SMuFL bass figures with `\figuremode`.
Some raised/diminished figures use precomposed glyphs
which ignore the property `figuredBassPlusDirection`.


## Lyrics

```
\ekmSmuflOn #'lyric
```
Draw the words in a lyric input mode (`\lyricmode` etc.)
with `\ekm-tied-lyric`.

> The characters `_` and `%` must be quoted
> in order to be passed on to this command.

----

```
\ekm-tied-lyric STRING
```
Draw STRING as markup, replacing the tokens `~ ~~ _ %`
with the corresponding glyphs.
The space between the adjoining words depends on the width of the
respective glyph, while the property `word-space` is ignored.

In the token `~?~` for narrow elision,
`?` can be any Unicode character, not only ASCII.


## Chord Name Symbols

```
\ekmSmuflOn #'chord
```
Draw SMuFL chord name symbols.


## Analytics Symbols

```
\ekm-analytics DEFINITION
```
Draw analytics symbols according to [DEFINITION](Definition-String) as markup.


## Function Theory Symbols

```
\ekm-func DEFINITION
```
Draw a function theory symbol according to [DEFINITION](Definition-String) as markup.
The definition string consists of several parts which are all optional:

`Paren Function , Bass , Soprano ^ Extra … Paren`

- The bass symbol is placed below the function symbol.
- The soprano symbol is placed above the function symbol.
- The extra symbols are stacked vertically and raised to the right
  of the function symbol.
- A leading/trailing parenthesis, bracket, or brace is placed
  separately before/after the entire symbol.

Used properties:
- `font-size` (0) for the function symbol.
- `func-size` (-4) relative to the font size for bass, soprano,
  and extra symbols.
- `func-skip` (2.5) for vertical distances.
- `func-space` (0.3) for horizontal space around the function symbol.

----

```
\ekmFunc DEFINITION
```
Set a function theory symbol as a music expression,
for use in a `Lyrics` context.
The symbol is drawn with a 4 steps smaller font size
compared to `\ekm-func`.

[DEFINITION](Definition-String) is a string as described above,
with a further optional suffix:

- `-` starts an extender line after the symbol.
- `.` stops an extender line at the symbol.
- `+` inserts the symbol between notes with `\set stanza`.
- `*` dito but with the 4 steps larger font size of `\ekm-func`.

> The `Lyrics` context requires the `Text_spanner_engraver`
> to draw extender lines.

----

```
\ekmFuncList DEFINITION-LIST
```
Set a sequence of function theory symbols as music expressions,
for use in a `Lyrics` context.

DEFINITION-LIST is a list of strings as for `\ekmFunc`.


## Arrows and Arrow Heads

```
\ekm-arrow STYLE ORIENTATION
```
Draw an arrow or arrow head of STYLE according to [ORIENTATION](Orientation) as markup.

Arrows can have glyphs for several orientations.
The remaining orientations are achieved by flipping or rotating
through 90° or 45°.

STYLE: \
`
black
white
open
black-head
white-head
open-head
`

These styles have glyphs for the 8 orientations `N` … `NW`.

----

```
\ekm-arrow-head AXIS DIRECTION FILLED
```
Draw an arrow head as markup, i.e. `black-head` if FILLED is a true value,
else `open-head`.


## Percussion Symbols

```
\ekm-beater STYLE ORIENTATION
```
Draw a percussion beater of STYLE according to [ORIENTATION](Orientation) as markup.

Percussion beaters can have glyphs for several orientations.
The remaining orientations are achieved by flipping or rotating
through 90° or 30°.

STYLE: \
`
xyl-soft
xyl-medium
xyl-hard
xyl-wood
glsp-soft
glsp-hard
timpani-soft
timpani-medium
timpani-hard
timpani-wood
yarn-soft
yarn-medium
yarn-hard
gum-soft
gum-medium
gum-hard
bass-soft
bass-medium
bass-hard
bass-metal
bass-double
stick
stick-snare
stick-jazz
hammer-wood
hammer-plastic
hammer-metal
wound-hard
wound-soft
metal
brass-mallets
triangle
triangle-plain
wire-brushes
superball
mallet
metal-hammer
hammer
hand
finger
fist
fingernails
`

Most of these styles have glyphs for the orientations `N,S,NE,NW` or `N,S`.


## Electronic Music Symbols

```
\ekm-fader LEVEL ORIENTATION
```
```
\ekm-midi LEVEL ORIENTATION
```
Draw a fader (volume control) and a MIDI controller, respectively,
as markup.

LEVEL is drawn as a label next to the control according to [ORIENTATION](Orientation).
`#f` draws no label.

- ≥ 0 is a percent value.
- < 0 is a decibel (dB) value, e.g. -6.0 is equivalent to 50.

For the thumb position, LEVEL is rounded to the nearest integral
percent value, limited to 100.
If a symbol is defined exactly for this value, this symbol is drawn.
Else if an empty control and a thumb symbol are defined,
they are combined.
Else the symbol for the value nearest to LEVEL is drawn.

Used properties:
- `label-format` (#f): `#f` uses "~a%" for percent and "~adB" for decibel values.
- `font-size` (0)
- `label-size` (-4) relative to the font size.
- `padding` (0.3)


## Other Symbols

```
\ekm-fermata STYLE
```
Draw a fermata as markup.

STYLE: \
`
default
short
long
veryshort
verylong
henzeshort
henzelong
`

Used property:
- `direction`

----

```
\ekm-eyeglasses DIRECTION
```
Draw eyeglasses as markup.

----

```
\ekm-metronome COUNT
```
Draw COUNT metronome strokes (tickings) as markup.

Used property:
- `word-space`

----

```
\ekmMetronome MUSIC
```
Attach metronome strokes to each note, chord, or rest in MUSIC
as a horizontally centered markup above the staff,
using `\ekm-metronome`.
The number of strokes equals the number of quarter note values
of the respective duration (possibly rounded up).
