Some commands and properties accept a DEFINITION value. \
This is a string of one or more tokens,
each consisting of one or more characters.
Their corresponding symbols are stacked in a line.
Any other character in the string produces a warning
and only the text created so far is drawn.
See also [\\ekm-def](Basic-Markup-Commands#ekm-def).

Some tokens are always applicable:

- Number tokens:

  A sequence of digits and `/` (for integer or rational number)
  is drawn with [\\ekm-number](Basic-Markup-Commands#ekm-number)
  in a style according to the respective command
  ([\\ekm-finger](Fingering-Instructions),
  [\\ekm-func](Function-Theory-Symbols),
  or to the property `number-style`.

- Space tokens:

  Their default symbols emulate some Unicode whitespace.

  | Token     | Default symbol      | Unicode |
  |-----------|---------------------|---------|
  | \<space\> | `\ekm-hspace #1`    | SPACE
  | `_`       | `\ekm-hspace #0.17` | HAIR SPACE
  | `__`      | `\ekm-hspace #0.78` | THIN SPACE
  | `___`     | `\ekm-hspace #2`    | EN SPACE
  | `____`    | `\ekm-hspace #4`    | EM SPACE
  | `'`       | `#f` (nothing)      | ZERO WIDTH NO-BREAK SPACE
