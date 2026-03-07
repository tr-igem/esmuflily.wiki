```
\ekmSmuflOn #'fingering
```
Draw SMuFL fingering instructions specified with a digit or with `\finger`,
as well as right-hand fingerings specified with `\rightHandFinger`,
both using `\ekm-finger`.

> The `\thumb` command always produces normal LilyPond output.
> Use `\finger "th"` to draw the corresponding SMuFL glyph.

----

```
\ekm-finger DEFINITION
```
Draw a fingering instruction according to [DEFINITION](Definition-String) as markup.
If the first character is `*` the `italic` style symbols are drawn,
else the `default` symbols.

----

```
\ekmPlayWith HAND START MUSIC
```
Draw the symbol for the fingering token `R`, `RE`, `L`, or `LE`
alongside the notes in MUSIC.

HAND is `RIGHT` or `LEFT`.

START is `#t` for the start symbol placed to the left,
or `#f` for the end symbol placed to the right.
