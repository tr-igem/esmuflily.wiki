```lilypond
\ekmSmuflOn #'notehead
```
Draw SMuFL note heads.
The `harmonic` and `cross` glyphs are also used with commands
like `\harmonic` and `\xNote`.

The style can be set with
```lilypond
\override NoteHead.style = #STYLE
```

| STYLE | |
|-|-|
| `'default` | noteheadDoubleWhole |
|  | noteheadWhole |
|  | noteheadHalf |
|  | noteheadBlack |
| `'baroque` | noteheadDoubleWholeSquare |
|  | : |
| `'diamond` | noteheadDiamondDoubleWholeOld |
|  | noteheadDiamondWholeOld |
|  | noteheadDiamondHalfOld |
|  | noteheadDiamondBlackOld |

![Note heads 1: default baroque diamond](images/note-heads-1.svg)

 

| | |
|-|-|
| `'harmonic` | noteheadDiamondHalf |
| `'harmonic-black` | noteheadDiamondBlackWide |
|  | noteheadDiamondBlack |
| `'harmonic-white` | noteheadDiamondWhiteWide |
|  | noteheadDiamondWhite |
| `'harmonic-mixed` | noteheadDiamondDoubleWhole |
|  | noteheadDiamondWhole |
|  | noteheadDiamondHalf |
|  | noteheadDiamondBlack |
| `'harmonic-wide` | noteheadDiamondDoubleWhole |
|  | noteheadDiamondWhole |
|  | noteheadDiamondHalfWide |
|  | noteheadDiamondBlackWide |

![Note heads 2: harmonic harmonic-black harmonic-white harmonic-mixed harmonic-wide](images/note-heads-2.svg)

 

| | |
|-|-|
| `'cross` | noteheadXDoubleWhole |
|  | noteheadXWhole |
|  | noteheadXHalf |
|  | noteheadXBlack |
| `'xcircle` | noteheadCircleXDoubleWhole |
|  | noteheadCircleXWhole |
|  | noteheadCircleXHalf |
|  | noteheadCircleX |
| `'withx` | noteheadDoubleWholeWithX |
|  | noteheadWholeWithX |
|  | noteheadHalfWithX |
|  | noteheadVoidWithX |

![Note heads 3: cross xcircle withx](images/note-heads-3.svg)

 

| | |
|-|-|
| `'plus` | noteheadPlusDoubleWhole |
|  | noteheadPlusWhole |
|  | noteheadPlusHalf |
|  | noteheadPlusBlack |
| `'slash` | noteheadSlashWhiteDoubleWhole |
|  | noteheadSlashWhiteWhole |
|  | noteheadSlashWhiteHalf |
|  | noteheadSlashHorizontalEnds |
| `'slash-muted` | noteheadSlashWhiteMuted |
|  | noteheadSlashHorizontalEndsMuted |

![Note heads 4: plus slash slash-muted](images/note-heads-4.svg)

 

| | |
|-|-|
| `'triangle` | noteheadTriangleUpDoubleWhole |
|  | noteheadTriangleUpWhole |
|  | noteheadTriangleUpHalf |
|  | noteheadTriangleUpBlack |
|  | noteheadTriangleDownDoubleWhole |
|  | noteheadTriangleDownWhole |
|  | noteheadTriangleDownHalf |
|  | noteheadTriangleDownBlack |
| `'triangle-up` | |
| `'triangle-down` | |
| `'arrow` | noteheadLargeArrowUpDoubleWhole |
|  | noteheadLargeArrowUpWhole |
|  | noteheadLargeArrowUpHalf |
|  | noteheadLargeArrowUpBlack |
|  | noteheadLargeArrowDownDoubleWhole |
|  | noteheadLargeArrowDownWhole |
|  | noteheadLargeArrowDownHalf |
|  | noteheadLargeArrowDownBlack |
| `'arrow-up` | |
| `'arrow-down` | |

![Note heads 5: triangle arrow](images/note-heads-5.svg)

 

| | |
|-|-|
| `'slashed` | noteheadSlashedDoubleWhole1 |
|  | noteheadSlashedWhole1 |
|  | noteheadSlashedHalf1 |
|  | noteheadSlashedBlack1 |
| `'backslashed` | noteheadSlashedDoubleWhole2 |
|  | noteheadSlashedWhole2 |
|  | noteheadSlashedHalf2 |
|  | noteheadSlashedBlack2 |
| `'circled` | noteheadCircledDoubleWhole |
|  | noteheadCircledWhole |
|  | noteheadCircledHalf |
|  | noteheadCircledBlack |
| `'circled-large` | noteheadCircledDoubleWholeLarge |
|  | noteheadCircledWholeLarge |
|  | noteheadCircledHalfLarge |
|  | noteheadCircledBlackLarge |

![Note heads 6: slashed backslashed circled circled-large](images/note-heads-6.svg)

 

| | |
|-|-|
| `'round` | noteheadRoundWhite |
|  | noteheadRoundBlack |
| `'round-large` | noteheadRoundWhiteLarge |
|  | noteheadRoundBlackLarge |
| `'round-dot` | noteheadRoundWhiteWithDot |
|  | noteheadRoundBlack |
| `'round-dot-large` | noteheadRoundWhiteWithDotLarge |
|  | noteheadRoundBlackLarge |
| `'round-slashed` | noteheadRoundWhiteSlashed |
|  | noteheadRoundBlackSlashed |
| `'round-slashed-large` | noteheadRoundWhiteSlashedLarge |
|  | noteheadRoundBlackSlashedLarge |
| `'square` | noteheadSquareWhite |
|  | noteheadSquareBlack |
| `'square-large` | noteheadSquareBlackWhite |
|  | noteheadSquareBlackLarge |

![Note heads 7: round round-large round-dot round-dot-large round-slashed round-slashed-large square square-large](images/note-heads-7.svg)

 


Shape Note Heads
----------------

All forms in LilyPond are supported, but some note heads of Feta
don't have exact matches in SMuFL, e.g.
the thin shapes of `\southernHarmonyHeads`
and the reversed shapes for stem up of `\funkHeads`.

```lilypond
\sacredHarpHeads
```
| | |
|-|-|
| fa | noteShapeTriangleLeftDoubleWhole |
|  | noteShapeTriangleLeftWhite |
|  | noteShapeTriangleLeftBlack |
|  | noteShapeTriangleRightDoubleWhole |
|  | noteShapeTriangleRightWhite |
|  | noteShapeTriangleRightBlack |
| sol | noteShapeRoundDoubleWhole |
|  | noteShapeRoundWhite |
|  | noteShapeRoundBlack |
| la | noteShapeSquareDoubleWhole |
|  | noteShapeSquareWhite |
|  | noteShapeSquareBlack |
| mi | noteShapeDiamondDoubleWhole |
|  | noteShapeDiamondWhite |
|  | noteShapeDiamondBlack |

```lilypond
\southernHarmonyHeads
```
| | |
|-|-|
| fa | noteShapeTriangleLeftDoubleWhole |
|  | noteShapeTriangleLeftWhite |
|  | noteShapeTriangleLeftBlack |
|  | noteShapeTriangleRightDoubleWhole |
|  | noteShapeTriangleRightWhite |
|  | noteShapeTriangleRightBlack |
| sol | noteShapeRoundDoubleWhole |
|  | noteShapeRoundWhite |
|  | noteShapeRoundBlack |
| la | noteShapeSquareDoubleWhole |
|  | noteShapeSquareWhite |
|  | noteShapeSquareBlack |
| mi | noteShapeDiamondDoubleWhole |
|  | noteShapeDiamondWhite |
|  | noteShapeDiamondBlack |

```lilypond
\funkHeads
```
| | |
|-|-|
| do | noteShapeMoonLeftDoubleWhole |
|  | noteShapeMoonLeftWhite |
|  | noteShapeMoonLeftBlack |
| re | noteShapeArrowheadLeftDoubleWhole |
|  | noteShapeArrowheadLeftWhite |
|  | noteShapeArrowheadLeftBlack |
| mi | noteShapeDiamondDoubleWhole |
|  | noteShapeDiamondWhite |
|  | noteShapeDiamondBlack |
| fa | noteShapeTriangleLeftDoubleWhole |
|  | noteShapeTriangleLeftWhite |
|  | noteShapeTriangleLeftBlack |
|  | noteShapeTriangleRightDoubleWhole |
|  | noteShapeTriangleRightWhite |
|  | noteShapeTriangleRightBlack |
| sol | noteShapeRoundDoubleWhole |
|  | noteShapeRoundWhite |
|  | noteShapeRoundBlack |
| la | noteShapeSquareDoubleWhole |
|  | noteShapeSquareWhite |
|  | noteShapeSquareBlack |
| ti | noteShapeTriangleRoundLeftDoubleWhole |
|  | noteShapeTriangleRoundLeftWhite |
|  | noteShapeTriangleRoundLeftBlack |

```lilypond
\walkerHeads
```
| | |
|-|-|
| do | noteShapeKeystoneDoubleWhole |
|  | noteShapeKeystoneWhite |
|  | noteShapeKeystoneBlack |
| re | noteShapeQuarterMoonDoubleWhole |
|  | noteShapeQuarterMoonWhite |
|  | noteShapeQuarterMoonBlack |
| mi | noteShapeDiamondDoubleWhole |
|  | noteShapeDiamondWhite |
|  | noteShapeDiamondBlack |
| fa | noteShapeTriangleLeftDoubleWhole |
|  | noteShapeTriangleLeftWhite |
|  | noteShapeTriangleLeftBlack |
|  | noteShapeTriangleRightDoubleWhole |
|  | noteShapeTriangleRightWhite |
|  | noteShapeTriangleRightBlack |
| sol | noteShapeRoundDoubleWhole |
|  | noteShapeRoundWhite |
|  | noteShapeRoundBlack |
| la | noteShapeSquareDoubleWhole |
|  | noteShapeSquareWhite |
|  | noteShapeSquareBlack |
| ti | noteShapeIsoscelesTriangleDoubleWhole |
|  | noteShapeIsoscelesTriangleWhite |
|  | noteShapeIsoscelesTriangleBlack |

```lilypond
\aikenHeads
```
| | |
|-|-|
| do | noteShapeTriangleUpDoubleWhole |
|  | noteShapeTriangleUpWhite |
|  | noteShapeTriangleUpBlack |
| re | noteShapeMoonDoubleWhole |
|  | noteShapeMoonWhite |
|  | noteShapeMoonBlack |
| mi | noteShapeDiamondDoubleWhole |
|  | noteShapeDiamondWhite |
|  | noteShapeDiamondBlack |
| fa | noteShapeTriangleLeftDoubleWhole |
|  | noteShapeTriangleLeftWhite |
|  | noteShapeTriangleLeftBlack |
|  | noteShapeTriangleRightDoubleWhole |
|  | noteShapeTriangleRightWhite |
|  | noteShapeTriangleRightBlack |
| sol | noteShapeRoundDoubleWhole |
|  | noteShapeRoundWhite |
|  | noteShapeRoundBlack |
| la | noteShapeSquareDoubleWhole |
|  | noteShapeSquareWhite |
|  | noteShapeSquareBlack |
| ti | noteShapeTriangleRoundDoubleWhole |
|  | noteShapeTriangleRoundWhite |
|  | noteShapeTriangleRoundBlack |


Note Name Note Heads
--------------------

`\ekmNameHeads...` draw note heads with solfège (easy play) note names. \
Require `notehead` [switch](SMuFL-Switches) on.

```lilypond
\ekmNameHeads
```
```lilypond
\ekmNameHeadsMinor
```
| | |
|-|-|
| do | noteDoWhole |
|  | noteDoHalf |
|  | noteDoBlack |
| re | noteReWhole |
|  | noteReHalf |
|  | noteReBlack |
| mi | noteMiWhole |
|  | noteMiHalf |
|  | noteMiBlack |
| fa | noteFaWhole |
|  | noteFaHalf |
|  | noteFaBlack |
| so | noteSoWhole |
|  | noteSoHalf |
|  | noteSoBlack |
| la | noteLaWhole |
|  | noteLaHalf |
|  | noteLaBlack |
| si | noteSiWhole |
|  | noteSiHalf |
|  | noteSiBlack |

```lilypond
\ekmNameHeadsTi
```
```lilypond
\ekmNameHeadsTiMinor
```
| | |
|-|-|
| do ... la | : |
| ti | noteTiWhole |
|  | noteTiHalf |
|  | noteTiBlack |



Note Clusters
-------------

```lilypond
\ekmMakeClusters MUSIC
```
Draw clusters instead of chords in MUSIC, consisting of a bottom
and a top note head, and ignoring inner notes of the chords
("Cowell clusters").

The style can be set with
```lilypond
\override NoteHead.style = #STYLE
```

| STYLE | |
|-|-|
| `'default` | noteheadClusterDoubleWhole2nd |
|  | noteheadClusterDoubleWhole3rd |
|  | noteheadClusterDoubleWholeTop |
|  | noteheadClusterDoubleWholeMiddle |
|  | noteheadClusterDoubleWholeBottom |
|  | noteheadClusterWhole2nd |
|  | noteheadClusterWhole3rd |
|  | noteheadClusterWholeTop |
|  | noteheadClusterWholeMiddle |
|  | noteheadClusterWholeBottom |
|  | noteheadClusterHalf2nd |
|  | noteheadClusterHalf3rd |
|  | noteheadClusterHalfTop |
|  | noteheadClusterHalfMiddle |
|  | noteheadClusterHalfBottom |
|  | noteheadClusterQuarter2nd |
|  | noteheadClusterQuarter3rd |
|  | noteheadClusterQuarterTop |
|  | noteheadClusterQuarterMiddle |
|  | noteheadClusterQuarterBottom |

![Note clusters 1: default](images/note-clusters-1.svg)

 

| | |
|-|-|
| `'harmonic` | noteheadDiamondClusterWhite2nd |
|  | noteheadDiamondClusterWhite3rd |
|  | noteheadDiamondClusterWhiteTop |
|  | noteheadDiamondClusterWhiteMiddle |
|  | noteheadDiamondClusterWhiteBottom |
|  | noteheadDiamondClusterBlack2nd |
|  | noteheadDiamondClusterBlack3rd |
|  | noteheadDiamondClusterBlackTop |
|  | noteheadDiamondClusterBlackMiddle |
|  | noteheadDiamondClusterBlackBottom |
| `'square` | noteheadRectangularClusterWhiteTop |
|  | noteheadRectangularClusterWhiteMiddle |
|  | noteheadRectangularClusterWhiteBottom |
|  | noteheadRectangularClusterBlackTop |
|  | noteheadRectangularClusterBlackMiddle |
|  | noteheadRectangularClusterBlackBottom |

![Note clusters 2: harmonic square](images/note-clusters-2.svg)

 

> For intervals larger than a third (except for `'square`)
> the drawn cluster is a stack of one bottom segment, M middle segments,
> and one top segment.
> Mid and Top are the staff positions of the middle and top segments
> relative to the bottom segment.
>
> | Interval | M | Mid     | Top |
> |-|-|-|-|
> | 4th      | 0 | -       | 3 |
> | 5th      | 1 | 2       | 4 |
> | 6th      | 2 | 2 3     | 5 |
> | 7th      | 3 | 2 3 4   | 6 |
> | octave   | 4 | 2 3 4 5 | 7 |
> | ...      |   |         |   |
>
> The segment glyphs in [Ekmelos](https://github.com/tr-igem/ekmelos)
> are designed for these values.
>
> However, in the implementation notes of [SMuFL](http://www.smufl.org/) "Note clusters",
> the octave cluster is said to have 3 middle segments,
> while the 6th cluster has 2 middle segments.
> The “appropriate number of middle segments” varies apparently
> depending on the font.


Note Markup
-----------

### \\ekm-note

```lilypond
\ekm-note DURATION DIRECTION
```
Draw a note with DURATION and stem DIRECTION as markup.
DIRECTION can be fractional for another stem length or 0 for no stem.

The property `style` can be any style of a [note head](Note-Heads)
or of a precomposed note (see below).
In the latter case, no extra stem or flag is drawn,
only the sign of DIRECTION is respected, and `flag-style` is ignored.

Used properties:
See `\ekm-note-by-number`.


### \\ekm-note-by-number

```lilypond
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

Precomposed notes:

| STYLE | |
|-|-|
| `'note` | noteDoubleWhole |
|  | : |
|  | note1024thDown |
| `'metronome` | metNoteDoubleWhole |
|  | : |
|  | metNote1024thDown |

![Note precomposed: note metronome](images/note-precomposed.svg)


### \\ekm-rhythm

```lilypond
\ekm-rhythm DEFINITION
```
Draw a rhythmic pattern according to [DEFINITION](Definition-String) as markup.
Space between tokens is ignored.

A pattern is composed of SMuFL beamed group notes
and stem-up precomposed notes (see above),
either the short stem beamed notes and `'metronome` style notes,
or if DEFINITION has the prefix `*`, the long stem beamed notes and
`'note` style notes.

| | |
|-|-|
| `1` | metNoteWhole |
| `2` | metNoteHalfUp |
| `4` | metNoteQuarterUp |
| `8` | metNote8thUp |
| `16` | metNote16thUp |
| `32` | metNote32ndUp |
| `n` | textBlackNoteShortStem |
| `.` | textAugmentationDot |
| `8[` |  |
| `8.[` |  |
| `8..[` |  |
| `8-` |  |
| `16[` |  |
| `16.[` |  |
| `16-` |  |
| `16+` |  |
| `32[` |  |
| `32-` |  |
| `32+` |  |
| `8]` | textBlackNoteFrac8thShortStem |
| `16]` | textBlackNoteFrac16thShortStem |
| `32]` | textBlackNoteFrac32ndLongStem |
| `8_` | textCont8thBeamShortStem |
| `16_` | textCont16thBeamShortStem |
| `32_` | textCont32ndBeamLongStem |
| `(` | textTupletBracketStartShortStem |
| `3` | textTuplet3ShortStem |
| `)` | textTupletBracketEndShortStem |
| `~` | textTie |
| `=` | timeSigEquals |

`= ` draws the equal sign with space around.

`(3 ` draws the two glyphs with a space in between.

Examples:
- ```lilypond
  \ekm-rhythm "*8[ 16+ 32+ 32]"
  ```
- ```lilypond
  \ekm-rhythm "8[ 8] = n (3 8 )"
  ```
- ```lilypond
  \ekm-rhythm "16[ 8- 16]"
  ```
  ![Note heads \\ekm-rhythm examples](images/note-heads-ekm-rhythm-examples.svg)
