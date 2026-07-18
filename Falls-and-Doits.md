## \\ekmBendAfter

```lilypond
\ekmBendAfter STYLE DIRECTION
```
Draw a fall or doit (lift) symbol after a note.
Only the sign of DIRECTION is respected, contrary to `\bendAfter`.

| STYLE | |
|-|-|
| `'bend` | |
| `UP` | brassDoitLong |
|  | brassDoitMedium |
|  | brassDoitShort |
| `DOWN` | brassFallLipLong |
|  | brassFallLipMedium |
|  | brassFallLipShort |
| `'rough` | |
| `UP` | brassLiftLong |
|  | brassLiftMedium |
|  | brassLiftShort |
| `DOWN` | brassFallRoughLong |
|  | brassFallRoughMedium |
|  | brassFallRoughShort |
| `'smooth` | |
| `UP` | brassLiftSmoothLong |
|  | brassLiftSmoothMedium |
|  | brassLiftSmoothShort |
| `DOWN` | brassFallSmoothLong |
|  | brassFallSmoothMedium |
|  | brassFallSmoothShort |

![Falls and doits: bend rough smooth](images/falls-and-doits.svg)


## \\ekmScoop

```lilypond
\ekmScoop DIRECTION MUSIC
```
Draw a scoop or plop symbol to the left of each note in MUSIC.

| | |
|-|-|
| `UP` | brassScoop |
| `DOWN` | brassPlop |
