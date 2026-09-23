Some commands accept an EXTEXT value, or a pair or list of EXTEXT values.

EXTEXT can be:

- A single code point (integer).
  Calls [\\ekm-char](Basic-Markup-Commands#ekm-char).

  ```lilypond
  #xE046
  ```

- A list of a single code point followed by font features:
  - One or more strings.
  - A number in the range 0 to 31 of a stylistic alternate.
    Higher values are treated as code points (see below).
  - A negative number to draw a path instead of the font glyph.
    -1 draws a filled path.
    Any other negative number -N draws the outline with thickness N
    scaled to the current font size.

  Calls [\\ekm-charf](Basic-Markup-Commands#ekm-charf).

  ```lilypond
  '(#xE242 "salt 2")
  '(#xE242 2)
  '(#xE242 -1)
  ```

- A list of one or more code points.
  Calls [\\ekm-chars](Basic-Markup-Commands#ekm-chars).

  ```lilypond
  '(#xE262 #xE566 #xEAA6 #xEAA5)
  ```

- Any markup.

  ```lilypond
  "poco a poco"
  (markup #:box #:ekm-char #xED19)
  ```

  > The commands [\\ekmTremolo](Tremolo-Marks#ekmtremolo)
  > and [\\ekmStem](Stem-Decorations#ekmstem)
  > interpret some strings as names of symbols.

- `#f` which draws the empty-stencil.
