These commands implement the underlying SMuFL output in Esmuflily.


## \\ekm-char

```lilypond
\ekm-char CODEPOINT
```
Draw the glyph of CODEPOINT,
or the point-stencil for zero.

Used properties:
- `font-size` (0)
- `font-name` (ekm:font-name)

 


## \\ekm-charf

```lilypond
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
- ```lilypond
  \ekm-charf ##xE242 #0
  ```
- ```lilypond
  \ekm-charf ##xE242 #'("salt 1")
  ```
- ```lilypond
  \ekm-charf ##xE242 #'(2)
  ```
- ```lilypond
  \ekm-charf ##xE242 #-20
  ```
  ![ekm-charf examples](images/basic-markup-commands-ekm-charf.svg)

 


## \\ekm-str

```lilypond
\ekm-str STRING
```
Draw STRING,
independent of [globally drawing paths](Fonts).

Used properties:
- `font-size` (0)
- `font-name` (ekm:font-name)

 


## \\ekm-chars

```lilypond
\ekm-chars CODEPOINT-LIST
```
Draw the glyphs of the CODEPOINTs in the list
adjoined horizontally without padding,
or the point-stencil for an empty list.

Used property:
- `font-size` (0)

Examples:
- ```lilypond
  \ekm-chars #'(#xE260 #xE2B4 #xE2B2)
  ```
- ```lilypond
  \ekm-chars #'(#xE262 #xE566 #xEAA6 #xEAA5)
  ```
- ```lilypond
  \ekm-chars #'(#xE1F0 #xE1F7 #xE1FC #xE1F7 #xE1F4)
  ```
  ![ekm-chars examples](images/basic-markup-commands-ekm-chars.svg)

 


## \\ekm-text

```lilypond
\ekm-text EXTEXT
```
Draw [EXTEXT](Extended-Text).
Depending on the argument type, it calls
`\ekm-char`, `\ekm-charf`, or `\ekm-chars`,
or it draws markup or the empty-stencil.

Examples:
- ```lilypond
  \ekm-text #'(#xE242 0)
  ```
- ```lilypond
  \ekm-text #'(#xE242 "salt 1")
  ```
- ```lilypond
  \ekm-text #'(#xE242 -20)
  ```
- ```lilypond
  \ekm-text #'(#xE260 #xE2B4 #xE2B2)
  ```

 


## \\ekm-concat

```lilypond
\ekm-concat EXTEXT-LIST
```
Draw the [EXTEXTs](Extended-Text) in the list
stacked in a line without padding.

 


## \\ekm-line

```lilypond
\ekm-line EXTEXT-LIST
```
Draw the [EXTEXTs](Extended-Text) in the list
stacked in a line.

Used properties:
- `word-space`
- `text-direction`

Examples:
- ```lilypond
  \ekm-line #'(#xE046 "al fine")
  ```
- ```lilypond
  \ekm-line #'(#xE6D0 "with" #xE78E)
  ```
- ```lilypond
  \ekm-line #'((#xE6D0 1) "with" #xE78E)
  ```
  ![ekm-line examples](images/basic-markup-commands-ekm-line.svg)

 


## \\ekm-join-line

```lilypond
\ekm-join-line SEPARATOR ARGS
```
Draw the markups in the list ARGS with the markup SEPARATOR in between
(infix) stacked in a line.

Used properties:
- `word-space`
- `text-direction`

 


## \\ekm-combine

```lilypond
\ekm-combine CODEPOINT X Y CODEPOINT2
```
Combine the glyphs of CODEPOINT and CODEPOINT2,
where CODEPOINT2 is translated scaled by X,Y.

Examples:
- ```lilypond
  \ekm-combine ##xECA5 #-0.5 #1.0 ##xE56E
  ```
- ```lilypond
  \ekm-combine ##xEA7F #0.3 #0 ##xE87B
  ```
  ![ekm-combine examples](images/basic-markup-commands-ekm-combine.svg)

 


## \\ekm-cchar

```lilypond
\ekm-cchar CENTER CODEPOINT
```
Draw the glyph of CODEPOINT,
centered horizontally if CENTER is `CX` or `CXY`,
and vertically if CENTER is `CY` or `CXY`.

 


## \\ekm-ctext

```lilypond
\ekm-ctext CENTER EXTEXT
```
Draw [EXTEXT](Extended-Text) centered like `\ekm-cchar`.

If CENTER is `STEMCX` or `STEMCXY` (intended to draw symbols on stem) then:
- a list of code points is centered only horizontally.
- a single code point (possibly with font features) is never centered.

 


## \\ekm-number

```lilypond
\ekm-number STYLE NUMBER
```
Draw NUMBER (a number or string) according to STYLE (a symbol),
either composed of decimal digit symbols,
or a precomposed number symbol (*),
or created with a markup procedure.

If there is no precomposed number symbol defined for NUMBER,
it draws the digits from another style which can be overridden with
property `fall-back-style`.

A non-integer number is drawn either as a common fraction
or with integer and fraction part if property `mixed` is true.
A plus sign is inserted if `mixed` is `'plus`.

Numerator and denominator of a fraction are aligned
according to property `fraction-style`:
- `'default` or `'vertical`:
  Vertical with a horizontal bar and `y-padding`.
- `'none`:
  Vertical with `y-padding` without a bar.
- `'horizontal` or `'line`:
  Horizontal with a solidus and `x-padding`.
- `'diagonal` or `'slash`:
  Oblique with a diagonal bar and `xy-padding`,
  or a precomposed fraction.

Used properties:
- `font-size` (0)
- `mixed` (#t)
- `fraction-style` ('default)
- `fraction-size` (-6) relative to the font size.
- `fraction-align` (DOWN)
- `bar-thickness` (0.15)
- `x-padding` (0.2)
- `xy-padding` (0.1)
- `y-padding` (0.1)
- `word-space`
- `fall-back-style` ('())

| STYLE |  |
|-------|-------------|
| `'default`          | Uses a LilyPond font, see [\\ekm-lily](#ekm-lily).
| `'sans`             | -''-
| `'serif`            | -''-
| `'typewriter`       | -''-
| `'time`             | Time signature U+E080-U+E089
|                     | Precomposed fraction U+E097-U+E09B
| `'time-turned`      | Turned time signature U+ECE0-U+ECE9
| `'time-reversed`    | Reversed time signature U+ECF0-U+ECF9
| `'tuplet`           | Tuplet number U+E880-U+E889
| `'fingering`        | Fingering U+ED10-U+ED15, U+ED24-U+ED27
| `'fingering-italic` | Fingering italic U+ED80-U+ED89
| `'clef-modifier`    | Clef modifier U+E07D, U+E07E or `'fingering-italic` (*)
| `'fbass`            | Figured bass U+EA50 .. U+EA61
| `'func`             | Function theory U+EA70-U+EA79
| `'string`           | Guitar string U+E833-U+E83C, U+E84A-U+E84D or `'sans` (*)
| `'scale`            | Scale degree U+EF00-U+EF08 or `'sans` (*)

 


## \\ekm-with-parens

```lilypond
\ekm-with-parens USE-STYLE STYLE ARG
```
Draw markup ARG with parentheses according to USE-STYLE (a symbol)
and STYLE (a symbol).

If a USE-STYLE draws symbols from another style (*),
this can be overridden with property `fall-back-style`.

Used property:
- `fall-back-style` ('())

| USE-STYLE |  |
|-----------|-----------|
| `'default`          | Uses a LilyPond font, see [\\ekm-lily](#ekm-lily).
| `'sans`             | -''-
| `'serif`            | -''-
| `'typewriter`       | -''-
| `'dynamic`          | Dynamic mark, draws Basic Latin with padding
| `'hairpin`          | Dynamic hairpin U+E542-U+E545
| `'clef-modifier`    | Clef modifier, draws `'fingering-italic` (*)
| `'fingering`        | Fingering U+ED28-U+ED2B
| `'fingering-italic` | Fingering italic U+ED8A-U+ED8D
| `'time`             | Time signature U+E092-U+E093, U+EC82-U+EC83
| `'chord`            | Chord symbol U+E875-U+E878
| `'fbass`            | Figured bass U+EA68-U+EA6B
| `'func`             | Function theory U+EA8F-U+EA94
| `'notehead`         | Note head U+E0F5-U+E0F6
| `'accidental`       | Accidental U+E26A-U+E26D

| STYLE |  |
|-------|-----------|
| `'default`        | \(…\)
| `'parens`         | \(…\)
| `'parenthesized`  | \(…\)
| `'bracket`        | \[…\]
| `'bracketed`      | \[…\]
| `'brace`          | \{…\}
| `'angle`          | \<…\>

 


## \\ekm-lily

```lilypond
\ekm-lily STYLE EXTEXT
```
Draw [EXTEXT](Extended-Text) with a LilyPond font according to STYLE (a symbol).

| STYLE         | Draw with |
|---------------|-----------|
| `'default`    | `\simple`
| `'sans`       | `\sans`
| `'serif`      | `\serif`, or `\roman` in LilyPond 2.24
| `'typewriter` | `\typewriter`

> This command cannot draw [paths](Fonts#drawing-paths).

 


## \\ekm-def

```lilypond
\ekm-def MAP DEFINITION
```
Draw a text according to [DEFINITION](Definition-String).

MAP is an alist of [EXTEXTs](Extended-Text) mapped onto tokens (strings),
or a type name (a symbol).
A token which is a prefix of other tokens must be arranged after them
in MAP. So the correct order is "abc", "ab", "a".
The tokens in MAP take precedence over [number and space tokens](Definition-String).
The special value `#f` draws nothing, i.e. the token is simply ignored.

Used property:
- `number-style` (#f), see [\\ekm-number](#ekm-number)

Examples:
- ```lilypond
  #(define my-map `(
    ("beater/" . ,(markup
                    #:ekm-beater 'timpani-hard NE))
    ("b" . #xE260)
    ("trb" . (#xE260 #xE566))
    ("tr" . #xE566)
    ("timp" . (#xE6D0 1))
    ("/" . ,(markup
              #:override '(thickness . 2)
              #:draw-line '(1 . 3)))
  ))
  ```
- ```lilypond
  \ekm-def #my-map #"trb__/tr'b"
  ```
- ```lilypond
  \ekm-def #my-map #"timpbeater//b"
  ```
  ![ekm-def examples](images/basic-markup-commands-ekm-def.svg)

 


## \\ekm-label

```lilypond
\ekm-label ORIENTATION LABEL ARG
```
Combine markup ARG with another markup LABEL placed next to it
according to [ORIENTATION](Orientation),
where `#f` ignores the label.

Used properties:
- `font-size` (0)
- `label-size` (-4) relative to the font size.
- `padding` (0.3)

Examples:
- ```lilypond
  \ekm-label #SE
    \ekm-char ##xE836
    "G"
  ```
- ```lilypond
  \ekm-label #NW
    \ekm-beater #'timpani-hard #NE
    \ekm-char ##xE802
  ```
  ![ekm-label examples](images/basic-markup-commands-ekm-label.svg)

 


## \\ekm-orient

```lilypond
\ekm-orient TYPE STYLE ORIENTATION
```
Draw the symbol of TYPE and STYLE according to [ORIENTATION](Orientation).

Examples:
- ```lilypond
  \ekm-orient #'arrow #'black #NW
  ```
- ```lilypond
  \ekm-orient #'beater #'timpani-medium #NE
  ```

 


## \\ekm-script

```lilypond
\ekm-script STYLE DIRECTION
```
Draw the musical symbol of TYPE and STYLE according to DIRECTION,
where TYPE is:
- `'script` if STYLE is a string.
- `'spanner` and the edge symbol of the spanner is drawn if STYLE is a symbol.

This command is intended to combine symbols with accidentals.

Examples:
- ```lilypond
  \ekm-script #"dmarcato" #UP
  ```
- ```lilypond
  \ekm-script #'trill #UP
  ```

 


## \\ekm-toe-heel-tie

```lilypond
\ekm-toe-heel-tie LEFT RIGHT
```
Draw a toe-heel substitute with the [EXTEXTs](Extended-Text) LEFT and RIGHT,
and `x-padding`, and a tie.

The tie is either a given symbol, or it is drawn with `\tie` and the
related properties (`shorten-pair`, `height-limit`, `thickness`, `offset`).

Used properties:
- `direction` (1)
- `x-padding` (0)
- `shorten-pair` ((0 . 0))
- `height-limit` (0.7)
- `thickness` (1)
- `offset` (2)

 


## \\ekm-segment-bar

```lilypond
\ekm-segment-bar SEGMENTS LENGTH AXIS
```
Draw a segment bar of LENGTH (a number) according to AXIS from left
to right or bottom-up.

SEGMENTS is a list `(BAR SYMBOL-START . SYMBOL-STOP)` that defines the segments.
See [Segment bar](Internals#segment-bar) for details.

Used properties:
- `font-size` (0)
- `bar-padding` (-0.08)

 


## \\ekm-bar-line

```lilypond
\ekm-bar-line EXTEXT
```
Draw [EXTEXT](Extended-Text) with a vertical offset and a horizontal padding.
Intended for bar lines in [\\ekm-rhythm](Note-Heads#ekm-rhythm).

Used properties:
- `offset` (-0.5)
- `x-padding` (0.75)

 


## \\ekm-hspace

```lilypond
\ekm-hspace WIDTH
```
Draw a horizontal space of WIDTH scaled by font size.

Used property:
- `font-size` (0)
