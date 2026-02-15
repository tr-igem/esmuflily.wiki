These commands implement the underlying SMuFL output in Esmuflily.

----

```
\ekm-char CODEPOINT
```
Draw the glyph of CODEPOINT,
or the point-stencil for zero.

Used properties:
- `font-size` (0)
- `font-name` (ekm:font-name)

----

```
\ekm-charf CODEPOINT FEATURES
```
Draw the glyph of CODEPOINT with font features,
independent of [globally drawing paths](Fonts).

FEATURES is:
- a list of one or more strings.
- the number of a stylistic alternate.
  `#1` and `#'(1)` and `#'("salt 1")` are equivalent.
  `#0` and `#'()` do not set font features.
- a negative number to draw a path instead of the font glyph.
  `#-1` and `#'(-1)` draw a filled path.
  Any other negative number -N draws the outline with thickness N
  scaled to the current font size.

Used properties:
- `font-size` (0)
- `font-name` (ekm:font-name)

Examples:
- ```
  \ekm-charf ##xE242 #0
  ```
- ```
  \ekm-charf ##xE242 #'("salt 1")
  ```
- ```
  \ekm-charf ##xE242 #'(2)
  ```
- ```
  \ekm-charf ##xE242 #-20
  ```
    ![ekm-charf examples](images/basic-markup-commands-ekm-charf.svg)

----

```
\ekm-str STRING
```
Draw STRING,
independent of [globally drawing paths](Fonts).

Used properties:
- `font-size` (0)
- `font-name` (ekm:font-name)

----

```
\ekm-chars CODEPOINT-LIST
```
Draw the glyphs of the CODEPOINTs in the list
adjoined horizontally without padding,
or the point-stencil for an empty list.

Used property:
- `font-size` (0)

Examples:
- ```
  \ekm-chars #'(#xE260 #xE2B4 #xE2B2)
  ```
- ```
  \ekm-chars #'(#xE262 #xE566 #xEAA6 #xEAA5)
  ```
- ```
  \ekm-chars #'(#xE1F0 #xE1F7 #xE1FC #xE1F7 #xE1F4)
  ```
    ![ekm-chars examples](images/basic-markup-commands-ekm-chars.svg)

----

```
\ekm-text EXTEXT
```
Draw [EXTEXT](Special-Values#EXTEXT).
Depending on the argument type, it calls
`\ekm-char`, `\ekm-charf`, or `\ekm-chars`,
or it draws markup or the empty-stencil.

Examples:
- ```
  \ekm-text #'(#xE242 0)
  ```
- ```
  \ekm-text #'(#xE242 "salt 1")
  ```
- ```
  \ekm-text #'(#xE242 -20)
  ```
- ```
  \ekm-text #'(#xE260 #xE2B4 #xE2B2)
  ```

----

```
\ekm-concat EXTEXT-LIST
```
Draw the [EXTEXTs](Special-Values#EXTEXT) in the list
stacked in a line without padding.

----

```
\ekm-line EXTEXT-LIST
```
Draw the [EXTEXTs](Special-Values#EXTEXT) in the list
stacked in a line.

Used properties:
- `word-space`
- `text-direction`

Examples:
- ```
  \ekm-line #'(#xE046 "al fine")
  ```
- ```
  \ekm-line #'(#xE6D0 "with" #xE78E)
  ```
- ```
  \ekm-line #'((#xE6D0 1) "with" #xE78E)
  ```
    ![ekm-line examples](images/basic-markup-commands-ekm-line.svg)

----

```
\ekm-combine CODEPOINT X Y CODEPOINT2
```
Combine the glyphs of CODEPOINT and CODEPOINT2,
where CODEPOINT2 is translated scaled by X,Y.

Examples:
- ```
  \ekm-combine ##xECA5 #-0.5 #1.0 ##xE56E
  ```
- ```
  \ekm-combine ##xEA7F #0.3 #0 ##xE87B
  ```
    ![ekm-combine examples](images/basic-markup-commands-ekm-combine.svg)

----

```
\ekm-cchar CENTER CODEPOINT
```
Draw the glyph of CODEPOINT,
centered horizontally if CENTER is `CX` or `CXY`,
and vertically if CENTER is `CY` or `CXY`.

----

```
\ekm-ctext CENTER EXTEXT
```
Draw [EXTEXT](Special-Values#EXTEXT).
- Markup is centered like `\ekm-cchar`.
- A list of code points is centered only horizontally.
- A single code point (possibly with font features) is never centered.

This command is intended to draw symbols on stem.

----

```
\ekm-def MAP DEFINITION
```
Draw a text according to [DEFINITION](Special-Values#DEFINITION).

MAP is an alist of [EXTEXTs](Special-Values#EXTEXT)
mapped onto tokens (strings).
A token which is a prefix of other tokens must be arranged after them
in MAP. So the correct order is "abc", "ab", "a".
A shared token (" ", "_", etc.) can be overridden.
The special value `#f` draws nothing, i.e. the token is simply ignored.

Examples:
- ```
  #(define my-map `(
    ("beater/" .
      ,(markup
        #:ekm-beater 'timpani-hard NE))
    ("b" . #xE260)
    ("trb" . (#xE260 #xE566))
    ("tr" . #xE566)
    ("timp" . (#xE6D0 1))
    ("/" .
      ,(markup
        #:override '(thickness . 2)
        #:draw-line '(1 . 3)))
  ))
  ```
- ```
  \ekm-def #my-map #"trb__/tr'b"
  ```
- ```
  \ekm-def #my-map #"timpbeater//b"
  ```
    ![ekm-def examples](images/basic-markup-commands-ekm-def.svg)

----

```
\ekm-number STYLE NUMBER
```
Draw NUMBER (an integer) according to STYLE (a symbol),
either as a sequence of decimal digit symbols or as a single number symbol (*).

| STYLE | Description |
|-------|-------------|
| `'time`             | Time signature U+E080-U+E089
| `'time-turned`      | Turned time signature U+ECE0-U+ECE9
| `'time-reversed`    | Reversed time signature U+ECF0-U+ECF9
| `'tuplet`           | Tuplet number U+E880-U+E889
| `'fingering`        | Fingering U+ED10-U+ED15, U+ED24-U+ED27
| `'fingering-italic` | Fingering italic U+ED80-U+ED89
| `'fbass`            | Figured bass U+EA50 .. U+EA61
| `'func`             | Function theory U+EA70-U+EA79
| `'string`           | Guitar string U+E833-U+E83C, U+E84A-U+E84D (*)
| `'scale`            | Scale degree U+EF00-U+EF08 (*)
| `'sans`             | Calls `\sans`
| `'serif`            | Calls `\roman` in 2.24, else `\serif`
| `'typewriter`       | Calls `\typewriter`

----

```
\ekm-label ORIENTATION LABEL ARG
```
Combine markup ARG with another markup LABEL placed next to it
according to [ORIENTATION](Special-Values#ORIENTATION),
where `#f` ignores the label.

Used properties:
- `font-size` (0)
- `label-size` (-4) relative to the font size
- `padding` (0.3)

Examples:
- ```
  \ekm-label #SE
    \ekm-char ##xE836
    "G"
  ```
- ```
  \ekm-label #NW
    \ekm-beater #'timpani-hard #NE
    \ekm-char ##xE802
  ```
    ![ekm-label examples](images/basic-markup-commands-ekm-label.svg)

----

```
\ekm-orient TYPE STYLE ORIENTATION
```
Draw the symbol of TYPE and STYLE according to [ORIENTATION](Special-Values#ORIENTATION)
as markup.

Examples:
- ```
  \ekm-orient #'arrow #'black #NW
  ```
- ```
  \ekm-orient #'beater #'timpani-medium #NE
  ```

----

```
\ekm-script STYLE DIRECTION
```
Draw the musical symbol of TYPE and STYLE according to DIRECTION as markup,
where TYPE is:
- `'script` if STYLE is a string.
- `'spanner` and the edge symbol of the spanner is drawn if STYLE is a symbol.

This command is intended to combine symbols with accidentals.

Examples:
- ```
  \ekm-script #"dmarcato" #UP
  ```
- ```
  \ekm-script #'trill #UP
  ```
