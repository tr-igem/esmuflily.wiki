```lilypond
\ekmSmuflOn #'lv
```
Draw SMuFL laissez vibrer ties.


## \\ekmLaissezVibrer

```lilypond
\ekmLaissezVibrer SIZE
```
Draw a laissez vibrer tie after a note, corresponding to SIZE. \
Produces LilyPond output if `lv` [switch](SMuFL-Switches) is off.

`\laissezVibrer` is equivalent to `\ekmLaissezVibrer #0`.

| SIZE | |
|-|-|
| any number | articLaissezVibrerAbove |
|  | articLaissezVibrerBelow |

Separate ranges of SIZE values can be used by fonts that provide
laissez vibrer ties of different lengths,
e.g. [Ekmelos](https://github.com/tr-igem/ekmelos).

 


## Examples

```lilypond
\relative c' {
  \ekmSmuflOn #'lv

  <c f g>1 \ekmLaissezVibrer #0

  % use Ekmelos glyphs
  <e g c>1 \ekmLaissezVibrer #9
}
```
![Laissez vibrer examples](images/laissez-vibrer-examples.svg)
