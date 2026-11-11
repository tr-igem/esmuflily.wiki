## \\ekmRicochet

```lilypond
\ekmRicochet NUMBER
```
Draw a ricochet symbol as an expressive mark (script). \
Produces LilyPond output if `script` [switch](SMuFL-Switches) is off.

| NUMBER | |
|-|-|
| `2` | accdnRicochet2 |
| `3` | accdnRicochet3 |
| `4` | accdnRicochet4 |
| `5` | accdnRicochet5 |
| `6` | accdnRicochet6 |


## \\ekmStemRicochet

```lilypond
\ekmStemRicochet NUMBER MUSIC
```
Draw a ricochet symbol vertically centered on the stems in MUSIC.

| NUMBER | |
|-|-|
| `2` | accdnRicochetStem2 |
| `3` | accdnRicochetStem3 |
| `4` | accdnRicochetStem4 |
| `5` | accdnRicochetStem5 |
| `6` | accdnRicochetStem6 |

 


## Examples

```lilypond
\relative c'' {
  \ekmSmuflOn #'script
  c1 ^ \ekmRicochet #2

  \ekmStemRicochet #3 { c2 g }
}
```
![Accordion ricochet examples](images/accordion-ricochet-examples.svg)
