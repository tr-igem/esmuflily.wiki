## \\ekm-harp-pedal

```lilypond
\ekm-harp-pedal DEFINITION
```
Draw a harp pedal diagram according to [DEFINITION](Definition-String) as markup.
Space between tokens is ignored.

| | |
|-|-|
| `^` | harpPedalRaised |
| `o^` | |
| `-` | harpPedalCentered |
| `o-` | |
| `v` | harpPedalLowered |
| `ov` | |
| `|` | harpPedalDivider |


## \\ekm-harp-change

```lilypond
\ekm-harp-change EXTEXT Y
```
Draw [EXTEXT](Extended-Text) as markup with an ellipse translated vertically by Y.
Used by change tokens such as `"o^"`.

 


## Examples

```lilypond
\relative c'' {
  \textLengthOn

  cis1 _ \markup \ekm-harp-pedal #"^ v - | v v - ^"
  c! _ \markup \ekm-harp-pedal #"^ o- - | v v - ^"
}
```
![Harp pedals examples](images/harp-pedals-examples.svg)
