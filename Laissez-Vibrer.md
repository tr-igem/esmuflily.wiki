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

![Laissez vibrer](images/laissez-vibrer.svg)

Separate ranges of SIZE values can be used by fonts that provide
laissez vibrer ties of different lengths,
e.g. [Ekmelos](https://github.com/tr-igem/ekmelos).
