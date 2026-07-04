```
\ekmSmuflOn #'stringnumber
```
Draw SMuFL string number indications specified with `\NUMBER`,
using `\ekm-string-number`.

> `\romanStringNumbers` overrides the SMuFL switch
> so that reverting with `\arabicStringNumbers`
> produces normal LilyPond output.

----

```
\ekm-string-number ARG
```
Draw a string number indication as markup.

ARG is a number or string.
For a number or a string representing a number,
either the defined symbol
or the number with the `\sans` font and a circle around is drawn.
Any other string, e.g. a Roman numeral, is drawn in italic style.

| | |
|-|-|
| `0` | guitarString0 |
|  | : |
| `9` | guitarString9 |
| `10` | guitarString10 |
|  | : |
| `13` | guitarString13 |
