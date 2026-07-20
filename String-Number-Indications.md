```lilypond
\ekmSmuflOn #'stringnumber
```
Draw SMuFL string number indications specified with `\NUMBER`,
using `\ekm-string-number`.

> `\romanStringNumbers` overrides the SMuFL switch
> so that reverting with `\arabicStringNumbers`
> produces normal LilyPond output.


## \\ekm-string-number

```lilypond
\ekm-string-number ARG
```
Draw a string number indication as markup.

ARG is a number or string.
For a number or a string representing a number, either the precomposed symbol
or the number according to `style` with a circle around is drawn.
Any other string, e.g. a Roman numeral, is drawn in italic style.

Used property:
- `style` ('sans), any number style except `'string`.

See [\\ekm-number](Basic-Markup-Commands#ekm-number)
for string number (guitar string) symbols and for number styles.
