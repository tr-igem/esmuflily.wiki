Some commands and properties accept a DEFINITION value. \
This is a string of one or more tokens,
each consisting of one or more characters.
Their corresponding symbols are stacked in a line.
Any other character in the string produces a warning
and only the text created so far is drawn.


Shared tokens
-------------

These tokens are always applicable.
Their default symbols emulate some Unicode whitespace.

| Token     | Default symbol  | Unicode |
|-----------|-----------------|---------|
| \<space\> | `\hspace #1`    | SPACE
| `_`       | `\hspace #0.17` | HAIR SPACE
| `__`      | `\hspace #0.78` | THIN SPACE
| `___`     | `\hspace #2`    | EN SPACE
| `____`    | `\hspace #4`    | EM SPACE
| `'`       | `#f` (nothing)  | ZERO WIDTH NO-BREAK SPACE
