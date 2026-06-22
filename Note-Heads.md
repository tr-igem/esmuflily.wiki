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


## Shape Note Heads

All forms in LilyPond are supported, but some note heads of Feta
don't have exact matches in SMuFL, e.g.
the thin shapes of `\southernHarmonyHeads`
and the reversed shapes for stem up of `\funkHeads`.


## Note Name Note Heads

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


## Note Clusters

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


## Note Markup

```
\ekm-note DURATION DIRECTION
```
Draw a note with DURATION and stem DIRECTION as markup.
DIRECTION can be fractional for another stem length or 0 for no stem.

The property `style` can be any style of a note head
or of a precomposed note.
In the latter case, no extra stem or flag is drawn,
only the sign of DIRECTION is respected, and `flag-style` is ignored.

Used properties:
See `\ekm-note-by-number`.

----

```
\ekm-note-by-number LOG DOT-COUNT DIRECTION
```
Draw a note with duration LOG, DOT-COUNT augmentation dots,
and stem DIRECTION as markup.

LOG is usually in the range -1 to 10.

Used properties:
- `font-size` (0)
- `style` ('())
- `flag-style` ('())
- `dots-direction` (0)

Precomposed note style: \
`
note
metronome
`
