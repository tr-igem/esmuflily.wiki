## \\ekm-fader, \\ekm-midi

```lilypond
\ekm-fader LEVEL ORIENTATION
```
```lilypond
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

| | |
|-|-|
| `\ekm-fader` | |
| `0` | elecVolumeLevel0 |
|  | : |
| `100` | elecVolumeLevel100 |
|  | elecVolumeFader |
|  | elecVolumeFaderThumb |
| `\ekm-midi` | |
| `0` | elecMIDIController0 |
|  | : |
| `100` | elecMIDIController100 |

 


## Examples

```lilypond
\markup {
  \ekm-fader #60 #W
  \hspace #2
  \ekm-fader #-8 #SE
  \hspace #2
  \ekm-midi #20 #S
}
```
![Electronic music symbols examples](images/electronic-music-symbols-examples.svg)
