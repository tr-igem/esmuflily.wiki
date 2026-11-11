## \\ekmStem

```lilypond
\ekmStem EXTEXT MUSIC
```
Draw a symbol from [EXTEXT](Extended-Text) vertically centered
on the stems in MUSIC.
A list of code points or a markup is centered horizontally, while
a single code point is assumed being a centered stem decoration.

Some strings are defined as names of symbols:

| | |
|-|-|
| `sprechgesang` | vocalSprechgesang |
| `halbGesungen` | vocalHalbGesungen |
| `sussurando` | vocalsSussurando |
| `damp` | pluckedDampOnStem |
| `stringNoise` | harpStringNoiseStem |
| `multiphonics` | windMultiphonicsBlackStem |
| `bowBehindBridge` | stringsBowBehindBridge |
| `bowOnBridge` | stringsBowOnBridge |
| `bowOnTailpiece` | stringsBowOnTailpiece |

![Stem decorations symbols 1: sprechgesang halbGesungen sussurando damp stringNoise multiphonics bowBehindBridge bowOnBridge bowOnTailpiece](images/stem-decorations-symbols-1.svg)

 

| | |
|-|-|
| `fouette` | stringsFouette |
| `vibrato` | stringsVibratoPulse |
| `rimShot` | pictRimShotOnStem |
| `crush` | pictCrushStem |
| `deadNote` | pictDeadNoteStem |
| `swish` | pictSwishStem |
| `turnRight` | pictTurnRightStem |
| `turnLeft` | pictTurnLeftStem |
| `turnRightLeft` | pictTurnRightLeftStem |

![Stem decorations symbols 2: fouette vibrato rimShot crush deadNote swish turnRight turnLeft turnRightLeft](images/stem-decorations-symbols-2.svg)

 


## Examples

```lilypond
\relative c'' {
  \ekmTremolo ##xE233
  { b4:8 a: }

  % uses a list to center horizontally
  \ekmTremolo #'(#xE56C)
  { b4:8 a: }

  \ekmStem sussurando
  { b4 a }

  \ekmStem "S"
  { b a }

  \ekmStem #'(#xE843 #xE844)
  { b a }

  \ekmStem \markup { \fontsize #-6 \sans "pizz" }
  { b a }
}
```
![Stem decorations examples](images/stem-decorations-examples.svg)
