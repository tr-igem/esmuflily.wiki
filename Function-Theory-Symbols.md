```
\ekm-func DEFINITION
```
Draw a function theory symbol according to [DEFINITION](Definition-String) as markup.
The definition string consists of several parts which are all optional:

`Paren Function , Bass , Soprano ^ Extra … Paren`

- The bass symbol is placed below the function symbol.
- The soprano symbol is placed above the function symbol.
- The extra symbols are stacked vertically and raised to the right
  of the function symbol.
- A leading/trailing parenthesis, bracket, or brace is placed
  separately before/after the entire symbol.

Used properties:
- `font-size` (0) for the function symbol.
- `func-size` (-4) relative to the font size for bass, soprano,
  and extra symbols.
- `func-skip` (2.5) for vertical distances.
- `func-space` (0.3) for horizontal space around the function symbol.

----

```
\ekmFunc DEFINITION
```
Set a function theory symbol as a music expression,
for use in a `Lyrics` context.
The symbol is drawn with a 4 steps smaller font size
compared to `\ekm-func`.

[DEFINITION](Definition-String) is a string as described above,
with a further optional suffix:

- `-` starts an extender line after the symbol.
- `.` stops an extender line at the symbol.
- `+` inserts the symbol between notes with `\set stanza`.
- `*` dito but with the 4 steps larger font size of `\ekm-func`.

> The `Lyrics` context requires the `Text_spanner_engraver`
> to draw extender lines.

----

```
\ekmFuncList DEFINITION-LIST
```
Set a sequence of function theory symbols as music expressions,
for use in a `Lyrics` context.

DEFINITION-LIST is a list of strings as for `\ekmFunc`.
