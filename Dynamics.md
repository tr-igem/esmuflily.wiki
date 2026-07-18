```lilypond
\ekmSmuflOn #'dynamic
```
Draw SMuFL absolute dynamic marks, using `\ekm-dynamic`.


## \\ekm-dynamic

```lilypond
\ekm-dynamic DEFINITION
```
Draw a dynamic symbol according to [DEFINITION](Definition-String) as markup.

DEFINITION must be either a single token or a sequence of the letters
f, m, n, p, r, s, z, whose corresponding symbols are concatenated.
This is slightly different from the usual interpretation
of definition strings.

| | |
|-|-|
| `p` | dynamicPiano |
| `m` | dynamicMezzo |
| `f` | dynamicForte |
| `r` | dynamicRinforzando |
| `s` | dynamicSforzando |
| `z` | dynamicZ |
| `n` | dynamicNiente |
| `mp` | dynamicMP |
| `mf` | dynamicMF |
| `pf` | dynamicPF |
| `fp` | dynamicFortePiano |
| `pppppp` | dynamicPPPPPP |
|  | : |
| `pp` | dynamicPP |
| `ff` | dynamicFF |
|  | : |
| `ffffff` | dynamicFFFFFF |
| `fz` | dynamicForzando |
| `sf` | dynamicSforzando1 |
| `sfp` | dynamicSforzandoPiano |
| `sfpp` | dynamicSforzandoPianissimo |
| `sfz` | dynamicSforzato |
| `sfzp` | dynamicSforzatoPiano |
| `sffz` | dynamicSforzatoFF |
| `rf` | dynamicRinforzando1 |
| `rfz` | dynamicRinforzando2 |


## \\ekmParensDyn

```lilypond
\ekmParensDyn STYLE DYNAMIC-MARK
```
Draw DYNAMIC-MARK (an event) parenthesized with the normal text font.

| STYLE | |
|-|-|
| `'default` | *( )* |
| `'bracket` | *[ ]* |
| `'brace` | *{ }* |
| `'angle` | *< >* |


## \\ekmParensHairpin

```lilypond
\ekmParensHairpin STYLE
```
Draw the subsequent hairpin parenthesized.

| STYLE | |
|-|-|
| `'default` | dynamicHairpinParenthesisLeft |
|  | dynamicHairpinParenthesisRight |
| `'bracket` | dynamicHairpinBracketLeft |
|  | dynamicHairpinBracketRight |

![Dynamics parens hairpin: default bracket](images/dynamics-parens-hairpin.svg)
