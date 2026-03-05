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


## Note Head Markup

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
