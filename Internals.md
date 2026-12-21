Description of the internal tables used in Esmuflily.

The musical symbols supported by Esmuflily are SMuFL-compliant glyphs
given with their Unicode code point.

- [Table structures](#table-structures)
- [Metadata](#metadata)
- [Types](#types)


Table structures
----------------

All symbols are assembled in a single internal table `ekm:types`
arranged according to their type (usage).
Most of the types correspond to LilyPond's graphical objects,
like note heads, flags, rests, and clefs.

The predefined internal table contains SMuFL recommended characters.
Further (external) tables can be merged into the internal table,
i.e. new styles, names, and tokens are added, and already existing ones
are replaced.

An external table can be:

- a `types` sub-table in a font-specific cache file "ekmd-FNAME.scm".
- in a font-specific file "types-FNAME.scm".
- in the file "types-template.scm".
- specified for a single type with the command `\ekmMergeType`.

The table `ekm:types` is an alist of type tables, each containing
an alist of style tables, each defining related musical symbols,
possibly of two different forms (DOWN/UP, LEFT/RIGHT, main/variant,
slower/faster).

```scheme
(
  (TYPE
    (STYLE
      SYMBOL-ENTRY
      ...
    )
    (STYLE . INDEX-TABLE)
    ...
  )
  ...
)
```

- TYPE (symbol): \
  Type of musical symbols. Many types correspond to grobs,
  eg. notehead, flag, rest.

- STYLE (symbol or #t): \
  Style of musical symbols. At least one style is predefined.
  The first STYLE of a type is the default.

  - `#t` names an identifier table or a token table.
  - `ekm` is used for internal purposes (precomposed notes, arrows, etc.)

- SYMBOL-ENTRY (pair): \
  The last SYMBOL-ENTRY of a style is the default.

  - If TYPE does not distinguish two forms (DIR = #f)
    SYMBOL-ENTRY has a single SYMBOL:

    | SYMBOL-ENTRY        | DIR = #f  |
    |---------------------|-----------|
    | (KEY . SIMPLE)      | SIMPLE
    | (KEY SIMPLE)        | (SIMPLE)
    | (KEY . LIST)        | LIST
    | (KEY LIST-ELEM ...) | LIST

  - If TYPE distinguishes two forms (DIR < 0 or DIR ≥ 0),
    SYMBOL-ENTRY has either one SYMBOL for both forms or two SYMBOLs:

    | SYMBOL-ENTRY                  | DIR < 0   | DIR ≥ 0   |
    |-------------------------------|-----------|-----------|
    | (KEY . SIMPLE)                | SIMPLE    | SIMPLE
    | (KEY SIMPLE)                  | SIMPLE    | SIMPLE
    | (KEY . (LIST))                | LIST      | LIST
    | (KEY LIST)                    | LIST      | LIST
    | (KEY SIMPLE-1 . SIMPLE-2)     | SIMPLE-1  | SIMPLE-2
    | (KEY LIST-1 . LIST-2)         | LIST-1    | LIST-2
    | (KEY LIST-1 LIST-2-ELEM ...)  | LIST-1    | LIST-2

- KEY (number, string, symbol): \
  The key depends on TYPE, usually:

  - NAME (string, symbol): Identifier
  - TOKEN (string): Token for definition strings
  - LOG (integer): Duration log
  - LIMIT (number): Maximum size

- INDEX-TABLE: \
  Sequence of SYMBOLs accessed by an index ≥ 0.
  A single CP means consecutive code points CP + index.

  - #(EXTEXT ...)
  - CP

- SYMBOL: \
  Data to draw a musical symbol.

  - SIMPLE (CP, string): Simple value
  - LIST: One or more EXTEXT, or an EXTEXT with additional data

- EXTEXT (integer, string, list, #f):

  - CP
  - "..."
  - (CP FEATURE ...)
  - (CP-1 CP-2 ...)
  - (markup ...)
  - #f

- CP (integer): \
  Code point of the glyph to draw. 0 draws a point-stencil.


### Style table

A type table can have one or more style tables.

```scheme
(TYPE
  (STYLE
    SYMBOL-ENTRY
    ...
  )
  ...
)
```


### Identifier table

Special style table with the name `#t`.
A type table with an identifier table has no other style tables.

```scheme
(TYPE
  (#t
    SYMBOL-ENTRY
    ...
  )
)
```


### Token table

Special identifier table with the first entry `#t`.
This entry is only crucial for the correct merger of the predefined table
with a font-specific table.

The keys are tokens (strings) whose order is significant.
A token which is a prefix of other tokens in the same table
must be arranged after them, i.e. the correct order is "abc", "ab", "a".
Else the other tokens will be ignored.

A DEFINITION string is a sequence of one or more tokens whose
corresponding symbols are stacked in a line.

```scheme
(TYPE
  (#t #t
    SYMBOL-ENTRY
    ...
  )
)
```


#### Shared token table

The type `shared` defines additional space tokens that are always
applicable in DEFINITION strings.


### Limit table

Special style table whose keys are maximum numbers to select an entry.
The entries must be in ascending order of LIMIT.
The last entry should have the LIMIT `+inf.0`.

```scheme
(TYPE
  (STYLE
    (LIMIT ...)
    ...
  )
  ...
)
```


### Orientation table

Type table with index-tables.

```scheme
(TYPE
  (ekm
    (LENGTH INDEX-0 INDEX-1 ...)
    ...
    (-1 . #(ORIENT-0 ORIENT-1 ...))
  )
  (STYLE . INDEX-TABLE)
  ...
)
```

- LENGTH (integer): \
  Length of an INDEX-TABLE. > 0 for a vector. 0 for CP.

- INDEX-I (integer): \
  Correct index of the symbol at index I in an INDEX-TABLE.

- ORIENT-I: \
  Value to complete the missing symbol at index I with the symbol at INDEX.

  - INDEX
  - (INDEX . XFORM)

- XFORM (number): \
  Transformation to obtain a missing symbol.
  X,Y (0,1) flips. Any other value rotates counter-clockwise.


### Table access procedures

```scheme
(ekm:asst TYPE-OR-TABLE STYLE KEY DIR)
```
Return the value according to DIR of KEY in the style table STYLE
in the type table TYPE or in TABLE,
or in the first style table if STYLE is not found,
or in the style table TABLE if STYLE is `#f`.
Return the value of the last entry if KEY is not found.

```scheme
(ekm:assld TABLE GROB LOG DIR)
```
Like `(ekm:asst)` but for the GROB properties `style`, `duration-log`,
and `Stem.direction`, or for LOG or DIR if these are true values.
If GROB is not a grob it must be a style, and LOG and DIR must be true values.

```scheme
(ekm:asslim TYPE STYLE SIZE DIR)
```
Return the value according to DIR of the first entry with a key ≥ SIZE
in the style table STYLE in the type table TYPE.
Return 0 if STYLE is not found or if no key ≥ SIZE found.

```scheme
(ekm:assid TYPE KEY (DIR #f))
```
Return the value according to DIR of KEY in the identifier table
in the type table TYPE, or the whole identifier table if KEY is `#f`.
In this case it skips the first entry `#t` (token table).

```scheme
(ekm:tokens TABLE STYLE DIR DEF TOKENS)
```
Return a list of markups of the musical symbols corresponding to the
tokens in the string DEF, according to the token table TABLE and DIR.
A sequence of one or more digits in DEF which is not part of a token
creates a markup with `\ekm-number` and STYLE.
If TOKENS is true, the first element of the returned list is a list
of the tokens in DEF (used only by `\ekm-harp-pedal`).

```scheme
(ekm:assq TABLE KEY)
```
Return the value of KEY in TABLE, or the value of the first entry
if KEY is not found.

```scheme
(ekm:asstl TYPE STYLE)
```
Return the style table STYLE in the type table TYPE,
or the first style table if STYLE is not found.

```scheme
(ekm:sym VAL DIR)
```
Return the part (symbol) of VAL according to DIR (#f, < 0, ≥ 0).

```scheme
(ekm:reverse DIR)
```
Return the opposite direction, unless DIR is #f.

```scheme
(ekm:mv VAR)
```
Return 1 (for variant symbol) if VAR is true, else `MAIN` (-1).


Metadata
--------

See also [Internals of Metadata](Internals-of-Metadata).

The metadata from a font-specific cache file "ekmd-FNAME.scm" are stored
in two internal tables:

- `ekmd:defaults`: \
  An alist with the "engravingDefaults" data.

- `ekmd:glyphs`: \
  An alist with data of note head and flag glyphs from "glyphsWithAnchors".
  The keys are code points.

```scheme
ekmd:glyphs (
  ; note head glyphs
  (NH CONVERTED STEM-ATTACH-DOWN STEM-ATTACH-UP)
  ...
  ; flag glyphs
  (FLAG-DOWN (0 . EXTRA-LENGTH-DOWN) (#f . #f))
  (FLAG-UP   (#f . #f) (0 . EXTRA-LENGTH-UP))
  ...
)
```


### Metadata access procedures

```scheme
(ekm:md KEY)
```
Return from `ekmd:defaults` the value of KEY.

```scheme
(ekm:md-glyph GROB-OR-STENCIL KEY)
```
Return from `ekmd:glyphs` the value of KEY or (car KEY) if KEY is a pair.
If the first element in the value is `#f` (CONVERTED) the two following
STEM-ATTACH elements are converted according to the extent of the glyph
(either the stencil of NH with GROB, or STENCIL), and CONVERTED is set
to `#t` for subsequent calls.


Types
-----

| Type        | Str. | Form |  |
|-------------|------|------|-------------|
| notehead    | S    | Y    | [Note heads](#note-heads)
| cluster     | S    | Y    | [Note clusters](#note-clusters)
| note        | S    | Y    | [Precomposed notes](#precomposed-notes)
| rhythm      | T    | M    | [Rhythmic patterns](#rhythmic-patterns) (short, long)
| flag        | S    | Y    | [Flags](#flags)
| rest        | S    | M    | [Rests](#rests) (normal, ledgered)
| mmrest      | S    | X    | [Multi-measure rests](#multi-measure-rests)
| dot         | S    | N    | [Augmentation dots](#augmentation-dots)
| script      | I    | Y    | [Scripts](#scripts)
| toeheel     | I    | N    | [Toe-heel substitutes](#toe-heel-substitutes)
| clef        | I    | M    | [Clefs](#clefs) (normal, change)
| time        | I    | N    | [Time signatures](#time-signatures)
| colon       | I    | N    | [Colon bar lines](#colon-bar-lines)
| segno       | I    | N    | [Segno bar lines](#segno-bar-lines)
| barline     | I    | N    | [Staff dividers](#staff-dividers)
| separator   | L    | N    | [System separators](#system-separators)
| dynamic     | T    | N    | [Dynamics](#dynamics)
| systemstart | L    | X    | [System start delimiters](#system-start-delimiters)
| spanner     | S    | X,W  | [Multi-segment spanners](#multi-segment-spanners)
| fingering   | T    | M    | [Fingering](#fingering) (normal, italic)
| pedal       | T    | N    | [Piano pedals](#piano-pedals)
| harp        | T    | N    | [Harp pedals](#harp-pedals)
| ottava      | T    | N    | [Ottavation](#ottavation)
| ottavation  | S    | Y    | [Ottavation](#ottavation) styles
| tuplet      | I    | N    | [Tuplet numbers](#tuplet-numbers)
| tremolo     | S    | N    | [Tremolo marks](#tremolo-marks)
| stem        | I    | N    | [Stem decorations](#stem-decorations)
| grace       | S    | Y    | [Grace note slashes](#grace-note-slashes)
| lv          | L    | Y    | [Laissez vibrer](#laissez-vibrer)
| arpeggio    | S    | Y    | [Arpeggios](#arpeggios)
| percent     | I    | N    | [Percent repeats](#percent-repeats)
| fret        | I    | M    | [Fret diagrams](#fret-diagrams)
| accordion   | S    | N    | [Accordion registers](#accordion-registers)
| brass       | S    | Y    | [Falls and doits](#falls-and-doits)
| fbass       | I    | N    | [Figured bass](#figured-bass)
| fbass-acc   | I    | N    | [Figured bass](#figured-bass) accidentals
| lyric       | I    | N    | [Lyrics](#lyrics)
| chord       | I    | M    | [Chord names](#chord-names) (normal, super)
| analytics   | T    | N    | [Analytics](#analytics)
| func        | T    | N    | [Function theory](#function-theory)
| arrow       | O    | N    | [Arrows](#arrows)
| beater      | O    | N    | [Percussion](#percussion)
| level       | S,L  | N,M  | [Level display](#level-display) (empty, thumb)
| misc        | I    | X,N  | [Miscellaneous symbols](#miscellaneous)
| number      | S    | N    | [Numbers](#numbers)
| sign        | S    | N    | Signs in numbers
| fraction    | S    | N    | Precomposed fractions
| parens      | S    | X    | [Parentheses](#parentheses)
| shared      | T    | N    | Space tokens

### Structure of the table(s) in a type table

- S = Style tables
- I = Identifier table
- T = Token table
- L = Limit tables
- O = Orientation table

### Form of the symbols in the table entries

- X = LEFT and RIGHT
- Y = DOWN and UP
- M = main and variant
- W = smaller and wider (slower and faster)
- N = do not distinguish forms


Note heads
----------

```scheme
(notehead
  (STYLE
    NOTEHEAD-ENTRY
    ...
  )
  ...
)
```

- STYLE (symbol):
  default, harmonic, diamond, cross, triangle, ...

- NOTEHEAD-ENTRY:

  - (LOG . NH)
  - (LOG SYMBOL)
  - (LOG SYMBOL-DOWN . SYMBOL-UP)

- LOG (integer):
  Duration log, usually -1 to 2.

- SYMBOL:

  - NH
  - (NH . NH-EMPTY)

- NH (CP):
  Note head symbol.

- NH-EMPTY (CP or #f):
  Symbol to whiteout the background. Intended for note name note heads.


### Note head metadata

```scheme
ekmd:glyphs (
  ...
  (NH CONVERTED STEM-ATTACH-DOWN STEM-ATTACH-UP)
  ...
)
```

- CONVERTED (boolean):
  `#t` if STEM-ATTACH is converted for the `stem-attachment` property.

- STEM-ATTACH (pair):
  Either the original metadata from "stemUpSE" and "stemDownNW",
  or the converted values for the `stem-attachment` property.


#### Convert note head metadata

```
    bBoxNE        --------------   o - - - - -
                 /      :       \
                /       :        \           y-up
  stemUpSE     /        :         o  - - -
              /         :          |    uy
         0   | - - - - -:- - - - - | - - - - -
             |          :         /     dy
stemDownNW    o         :        /   - - -
               \        :       /            y-down
                \       :      /
    bBoxSW   o   --------------      - - - - -
             ::         :         ::
             ::    dx   :   ux    ::
             :                     :
             :       x-right       :
```

```
x-ext = (0 . x-right)
y-ext = (y-down . y-up)
w = x-right / 2

ux = (stemUpSE.x - w) / w = stemUpSE.x / w - 1
uy = stemUpSE.y / y-up
dx = (stemDownNW.x - w) / w = stemDownNW.x / w - 1
dy = stemDownNW.y / abs(y-down)

stem-attach-up   = (ux . uy)
stem-attach-down = (dx . dy)
```


Note clusters
-------------

A note cluster (Cowell cluster) consists of a bottom and a top note head,
and a connecting bar.
It is either a precomposed symbol or drawn of [segment symbols](#segment-bar)
with `\ekm-segment-bar`.

```scheme
(cluster
  (STYLE
    CLUSTER-ENTRY
    ...
  )
  ...
)
```

- STYLE (symbol):
  default, harmonic, square

- CLUSTER-ENTRY:

  - (LOG SYMBOL)
  - (LOG SYMBOL-DOWN . SYMBOL-UP)

- LOG (integer):
  Duration log, usually -1 to 2.

- SYMBOL:

  - (CLUSTER-SEGMENTS STEM-POS NH)
  - (CLUSTER-SEGMENTS STEM-POS NH CLUSTER-2 ...)

- CLUSTER-SEGMENTS (list):
  [Segments](#segment-bar) for intervals without a precomposed symbol,
  usually larger than a third.

- STEM-POS (number):
  Added to the `stem-begin-position` property of stem down.

- NH (CP):
  Note head symbol for unison.

- CLUSTER-2, ... (CP or #f):
  Precomposed cluster symbols for second and larger intervals.


Precomposed notes
-----------------

A precomposed note consists of a note head, a stem, and flags,
like SMuFL individual notes and metronome marks.

```scheme
(note
  (STYLE
    NOTE-ENTRY
    ...
  )
  ...
)
```

- STYLE (symbol):
  note, metronome

- NOTE-ENTRY:

  - (LOG . NOTE)
  - (LOG SYMBOL)
  - (LOG SYMBOL-DOWN . SYMBOL-UP)

- LOG (integer):
  Duration log, usually -1 to 10.

- SYMBOL:

  - NOTE
  - (NOTE . NOTE-EMPTY)

- NOTE (CP):
  Note symbol.

- NOTE-EMPTY (CP or #f):
  Symbol to whiteout the background. Intended for note name note heads.


Rhythmic patterns
-----------------

A rhythmic pattern is drawn in textual context with the markup command
`\ekm-rhythm`.

```scheme
(rhythm (#t #t
  RHYTHM-ENTRY
  ...
))
```

- RHYTHM-ENTRY:

  - (TOKEN SYMBOL)
  - (TOKEN SYMBOL-SHORT . SYMBOL-LONG)

- TOKEN (string):
  "4", "8", "8[", "8]", ...

- SYMBOL (EXTEXT):
  Rhythmic pattern symbol.


Flags
-----

```scheme
(flag
  (STYLE
    (LOG SYMBOL-DOWN . SYMBOL-UP)
    ...
  )
  ...
)
```

- STYLE (symbol):
  default, short, straight, ...

- LOG (integer):
  Duration log, usually 3 to 10.

- SYMBOL (EXTEXT):
  Flag symbol.


### Flag stem length

```scheme
ekm-stemlength-tab (
  (STYLE
    (XLENGTH-DOWN . XLENGTH-UP)
    (LENGTH-DOWN . LENGTH-UP)
  )
  ...
)
```

- XLENGTH (list):

  - (NOMINAL-LENGTH EXTRA-LENGTH-3 ... EXTRA-LENGTH-10)

- LENGTH (list):

  - (NOMINAL-LENGTH STEM-LENGTH-3 ... STEM-LENGTH-10)

- NOMINAL-LENGTH (number):
  Nominal unmodified stem length, usually 3.5.

- EXTRA-LENGTH (number):
  Amount to lengthen stem for duration log 3 to 10.

- STEM-LENGTH (number):
  Stem length for duration log 3 to 10.


### Flag metadata

Used to initialize `ekm-stemlength-tab`.

```scheme
ekmd:glyphs (
  (FLAG-DOWN (0 . EXTRA-LENGTH-DOWN) (#f . #f))
  (FLAG-UP   (#f . #f) (0 . EXTRA-LENGTH-UP))
  ...
)
```


Rests
-----

Normal and non-compressed multi-measure rests.

```scheme
(rest
  (STYLE
    REST-ENTRY
    ...
  )
  ...
)
```

- STYLE (symbol):
  default, classical, z

- REST-ENTRY:

  - (LOG . REST)
  - (LOG REST REST-LEDGERED)

- LOG (integer):
  Duration log, usually -3 to 10.

- REST (EXTEXT):
  Normal rest symbol.

- REST-LEDGERED:

  - REST-PRECOMPOSED
  - (REST-BARE LEDGER-LINE DIR ...)

- REST-PRECOMPOSED (EXTEXT):
  Precomposed ledgered rest symbol.
  Note: If itself is a list it must be enclosed in a list.

- REST-BARE (EXTEXT):
  Rest symbol to be combined with LEDGER-LINE, usually equal REST.

- LEDGER-LINE (EXTEXT or #t):
  Ledger line symbol.
  `#t` draws a ledger line according to the metadata `legerLineThickness`
  and `legerLineExtension`.

- DIR (integer):
  Position on REST-BARE where to place LEDGER-LINE, usually 1 or -1.
  Several values can be specified.


Multi-measure rests
-------------------

Compressed multi-measure rests.

```scheme
(mmrest
  (STYLE . MMREST-SEGMENTS)
  ...
)
```

- STYLE (symbol):
  default

- MMREST-SEGMENTS (list):
  [Segments](#segment-bar) of a compressed multi-measure rest.


Augmentation dots
-----------------

```scheme
(dot
  (STYLE DOT PAD ...)
  ...
)
```

- STYLE (symbol):
  default, note, metronome, ...

- DOT (EXTEXT):
  Augmentation dot symbol.

- PAD (number):
  Padding between a note of duration log 3 or higher and the first dot
  in units of the dot width. The last PAD applies also to higher logs.
  This is used by `\ekm-note-by-number`.


Scripts
-------

Scripts for expressive marks like articulations, ornamentations,
performance indications, fermatas, repeat signs, etc.

```scheme
(script (#t
  SCRIPT-ENTRY
  ...
))
```

- SCRIPT-ENTRY:

  - (NAME SYMBOL)
  - (NAME SYMBOL-DOWN . SYMBOL-UP)

- NAME (string):
  "sforzato", "dmarcato", "trill", "dfermata", ...
  This is the car of the `script-stencil` property.

- SYMBOL (EXTEXT):
  Expressive mark.

Note: The command `\ekmScript` takes a pair of symbols in the reverse
order (SYMBOL-UP . SYMBOL-DOWN) which is more intuitive, and compatible
with former Esmuflily.


Toe-heel substitutes
--------------------

A toe-heel substitute is combined with a tie above or below,
drawn with the music functions `\rtoeheel`, `\ltoeheel`, `\rheeltoe`, `\lheeltoe`.

```scheme
(toeheel (#t
  TOEHEEL-ENTRY
  ...
))
```

- TOEHEEL-ENTRY:

  - (NAME SYMBOL . KERNING)
  - (TOE-HEEL-STYLES . PRECOMPOSED)
  - (tie TIE)
  - (tie TIE-DOWN . TIE-UP)

- NAME (symbol):
  toe, vartoe, varheel, heel, heelcircle

- SYMBOL (EXTEXT):
  Toe or heel symbol.

- KERNING (number):
  The kerning of the combined symbols is the sum of their KERNING values.
  Usually < 0 for toe and varheel, > 0 for vartoe and heel,
  0 for heelcircle.

- TOE-HEEL-STYLES (list):

  - ((ARTICULATION . DIRECTION) ...)

  The elements are entries from LilyPond's `toe-heel-styles` table.

- PRECOMPOSED (EXTEXT):
  Precomposed toe-heel symbol.

- TIE:

  - TIE-SYMBOL
  - TIE-DRAW

- TIE-SYMBOL (EXTEXT):
  Tie symbol for combined toe-heel symbols.

- TIE-DRAW:

  - (draw SHORTEN-PAIR HEIGHT-LIMIT THICKNESS OFFSET)

- SHORTEN-PAIR (pair), HEIGHT-LIMIT (number), THICKNESS (number),
  OFFSET (number):
  Properties to draw a tie for combined toe-heel symbols. See `\tie`.
  Default is '(0.85 . 0.85), 1.5, 1.5, 2.5.


Clefs
-----

A clef is either a pure clef symbol which is drawn separately from
the modifier, or a ligated clef including the modifier, either precomposed
or combined with the modifier. The latter is either a special symbol
for ligating, else the pure clef symbol.

A new font-specific clef can be added to LilyPond's list of supported clefs,
where:

- A NAME with the prefix "clefs." or "_" (ligated clef) is ignored.
- It requires position data. Default is 0, 0, 0.

```scheme
(clef (#t
  CLEF-ENTRY
  ...
))
```

- CLEF-ENTRY:

  - (NAME SYMBOL-MAIN)
  - (NAME SYMBOL-MAIN . SYMBOL-CHANGE)

- NAME (string):

  - "CLEFNAME"
  - "_CLEFNAME_TRANSPOSITION_STYLE"
  - "_CLEFNAME_-1_MODE"
  - "_CLEFNAME_1_MODE"
  - "__TRANSPOSITION_MODE"

- CLEFNAME:
  clefs.G, clefs.F, clefs.C, semipitched, ...

- TRANSPOSITION:
  Transposition of the modifier of a precomposed clef:
  -8, 8, -15, 15, ...

- STYLE:
  Parenthesis style of the modifier of a precomposed clef:
  default, parenthesized, bracketed, ...

- MODE:

  - `liga`, `arrow`:
    Denotes a clef symbol for ligating with modifiers
    whose transposition sign is -1 and 1, respectively.
  - `sorabji`:
    Denotes a Sorabji octave indicator instead of a usual modifier.
    CLEFNAME is omitted.
  - `schaeffer`:
    Denotes a Schaeffer clef instead of treble or bass.
    TRANSPOSITION is 0.

- SYMBOL-MAIN:

  - CLEF-MAIN
  - (CLEF-MAIN MODIFIER-DOWN MODIFIER-UP)
  - (CLEF-MAIN CLEF-POSITION TRANSPOSITION C0-POSITION MODIFIER-DOWN MODIFIER-UP)
  - #f

  `#f` draws the pure clef symbol if CLEF-MAIN is a ligated clef,
  else the empty stencil.

- MODIFIER-DOWN, MODIFIER-UP:

  - (MODIFIER-X-ALIGN MODIFIER-Y-ALIGN MODIFIER-X-OFFSET MODIFIER-Y-OFFSET)

  Default is `(CENTER UP 0 0)` for MODIFIER-DOWN,
  and `(CENTER DOWN 0 0)` for MODIFIER-UP.

- MODIFIER-X-ALIGN, MODIFIER-Y-ALIGN (number):
  The self-alignment of the modifier.

- MODIFIER-X-OFFSET, MODIFIER-Y-OFFSET (number):
  Offset of the modifier relative to the clef's bottom edge
  for MODIFIER-DOWN or top edge for MODIFIER-UP,
  in units of half the clef’s width and height, respectively.

- CLEF-POSITION, TRANSPOSITION, C0-POSITION (integer):
  Position data for a new clef. Default is 0, 0, 0.

- SYMBOL-CHANGE:

  - CLEF-CHANGE
  - (CLEF-CHANGE CLEF-SIZE)
  - #f

  Draws CLEF-CHANGE with font size `(car ekm:clef-change-font-size)`
  or CLEF-SIZE.
  `#f` draws CLEF-MAIN with font size `(cdr ekm:clef-change-font-size)`.

- CLEF-MAIN, CLEF-CHANGE (EXTEXT):
  Main and change clef symbol.

- CLEF-SIZE (number):
  Font size of the change clef symbol.


Time signatures
---------------

Numbers, special symbols, and cadenza signature symbols.

### Digits

[Number table](#numbers) with style `time`.


### Special symbols

```scheme
(time (#t
  (NAME-OR-TIME SYMBOL)
  ...
))
```

- NAME (string):
  "C", "|C", "+", "/+", "X", ...

- TIME (pair):
  (4 . 4), (2 . 2)

- SYMBOL (EXTEXT):
  Special time or cadenza signature symbol.


### Procedures (OLD)

These are part of Esmuflily's time signature implementation which is
obsolete with LP 2.26.

```scheme
(ekm-time-num LIST NUM)
```
Return the first element of LIST.
If NUM is true, the element is converted to a markup number.

```scheme
(ekm-time-join LIST SEP DENOM)
```
Return (RLIST . RD) where RLIST is a list with the elements from LIST
and SEP inserted between them (infix), and RD is #f.
If DENOM is true, RD is the last element of LIST (denominator)
and all elements are converted to markup.

```scheme
(ekm-time-fraction FRACTION STYLE)
```
Return FRACTION as markup. FRACTION must be a number or a pair or list
of numbers. The last number is the denominator unless only one number
is given, or if STYLE is 'single-digit.

```scheme
(ekm-time-plain LIST)
```
Return LIST with sub-fractions replaced by simple fractions required
for Timing properties.


Colon bar lines
---------------

```scheme
(colon (#t
  COLON-BAR-ENTRY
  ...
))
```

- COLON-BAR-ENTRY:

  - (NAME DOT . COLON)
  - (BAR-NAME EOL-NAME BOL-NAME SPAN-NAME)

- NAME (char):
  Name of a bar symbol. Must be an ASCII character, usually `#\:`.

- DOT (EXTEXT):
  Single dot symbol.

- COLON (EXTEXT):
  Precomposed double-dot symbol used for bars without staff or staff lines.
  `#f` draws 2 DOT symbols.

- BAR-NAME, EOL-NAME, BOL-NAME, SPAN-NAME (string):
  Name of bar line normal, eol, bol, and span bar.
  `#t` draws BAR-NAME. `#f` draws nothing.


Segno bar lines
---------------

```scheme
(segno (#t
  SEGNO-BAR-ENTRY
  ...
))
```

- SEGNO-BAR-ENTRY:

  - (NAME BAR SHOW SCALE)
  - (BAR-NAME EOL-NAME BOL-NAME SPAN-NAME)

- NAME (char):
  Name of a bar symbol. Must be an ASCII character.

- BAR (EXTEXT):
  Bar symbol.

- SHOW (boolean):
  `#f` draws an empty symbol with the X-extent of BAR.

- SCALE (number or #f):
  Scaling factor for the property `segno-kern`.
  `#f` draws BAR without bar lines (usually colon).

- BAR-NAME, EOL-NAME, BOL-NAME, SPAN-NAME (string):
  Name of bar line normal, eol, bol, and span bar.
  `#t` draws BAR-NAME. `#f` draws nothing.


Staff dividers
--------------

```scheme
(barline (#t
  (DIR SYMBOL)
  ...
))
```

- DIR (integer):
  CENTER, DOWN, UP

- SYMBOL (EXTEXT):
  Staff divider symbol.


System separators
-----------------

```scheme
(separator
  (STYLE
    (LIMIT SYMBOL)
    ...
  )
)
```

- STYLE (symbol):
  default (usually the only style)

- LIMIT (number):
  The first entry with LIMIT ≥ the specified size is selected.

- SYMBOL (EXTEXT):
  System separator mark.


Dynamics
--------

Absolute dynamic symbols.

This is actually an identifier table, not a token table.
`\ekm-dynamic` draws either a single symbol for a TOKEN or a concatenation
of symbols for each letter.
This is different from the usual interpretation of DEFINITION strings.

See [LSR/Item?id=771](https://lsr.di.unimi.it/LSR/Item?id=771) for `\ekmParensHairpin`.

```scheme
(dynamic (#t
  (TOKEN . SYMBOL)
  ...
)
```

- TOKEN (string):
  "p", "m", "f", "r", "s", "z", "n", "mp", ...

- SYMBOL (EXTEXT):
  Dynamic symbol.


System start delimiters
-----------------------

The requested height is determined from a `bar-line` delimiter.
Then, one or more of the following steps are performed to obtain
the requested height for the actual delimiter symbol.

1.  Select
2.  Scale
3.  Stretch
4.  Lengthen


### Select

Select the symbol that is intended for the requested height.
This enables optical sizing.
The available symbols are mapped onto height limits.

Typical (default) heights of a staff group, i.e. of a `bar-line` delimiter
in LilyPond and the appropriate limits:

| Staves  | Height  | Limit |
|---------|---------|-------|
| 1       | 4.1     | 9
| 2       | 13.1    | 18
| 3       | 22.1    | 27
| 4       | 31.1    | 36
| 5       | 40.1    | 45
| 6       | 49.1    | 54


### Scale

Set the font size to scale the delimiter proportionally.
The original symbol has either the height for a five-line staff (1em)
or a height close to (or equal to) the requested height.


### Stretch

Scale the stencil of the delimiter vertically.
The width remains unchanged.


### Lengthen

This is a variant of the "large-item hack" proposed by
[Daniel Benjamin Miller](https://github.com/dbenjaminmiller).

Draw a top, middle, and bottom segment of the delimiter,
as well as intermediate vertical bars (fitting segments).
It assumes that the delimiter is vertically symmetric.

- H = Original height, after scale and stretch
- RH = Requested height
- ADD = Additional height = RH - H
- END = Height of the end (bottom, top) segments
- MID = Height of the middle segment
- REM = Height of the remaining parts = (H - MID)/2 - END
- FIT = Height of the fitting segments = (RH - MID)/2 - END

The parts which shall not be drawn are masked with a white rectangle.
This works under the condition RH ≥ H + 2 * END.

> Clipping is not supported in LilyPond. There is a potential
> [solution](https://lists.gnu.org/archive/html/lilypond-user/2020-12/msg00112.html)
> but it basically works only for postscript.

The following components are drawn in this order:

1.  Delimiter for bottom segment
2.  Delimiter translated by ADD for top ssegment
3.  Mask from END to (RH - END)
4.  Delimiter translated by ADD/2 for middle segment
5.  Bottom mask from END to (RH - MID)/2,
    and top mask from (RH + MID)/2 to (RH - END)
6.  Bottom fitting from END to (RH - MID)/2,
    and top fitting from (RH + MID)/2 to (RH - END)

```
          Bottom     Top     Mask   Middle    Mask   Fitting   Result
---                     --                                         --   --- ---
                       //                                         //    END
                      --    ------           ------    --        --     ---
ADD                   ||    |    |       --  |    |    ||        ||
                      --    |    |      //   |    |    ||        ||     FIT
                     //     |    |     --    |    |    ||        ||
--- ---        --   //      |    |     ||    |    |    ||        ||
    END       //   <<       |    |     --    ------    --        --     ---
    ---      --     \\      |    |    //                        //
    REM      ||      \\     |    |   //                        //
    ---      --       --    |    |  <<                        <<        MID  RH
            //        ||    |    |   \\                        \\
           //         --    |    |    \\                        \\
H   MID   <<           \\   |    |     --    ------    --        --     ---
           \\           --  |    |     ||    |    |    ||        ||
            \\              |    |     --    |    |    ||        ||
    ---      --             |    |      \\   |    |    ||        ||     FIT
    REM      ||             |    |       --  |    |    ||        ||
    ---      --             ------           ------    --        --     ---
    END       \\                                                  \\    END
--- ---        --                                                  --   --- ---
```


### Table

```scheme
(systemstart
  (STYLE
    SYSTEMSTART-ENTRY
    ...
  )
  ...
)
```

- STYLE (symbol):
  brace, bracket

- SYSTEMSTART-ENTRY:

  - (LIMIT SYMBOL)
  - (LIMIT SYMBOL-LEFT . SYMBOL-RIGHT)

- LIMIT (number):
  The first entry with LIMIT ≥ RH is selected.

- SYMBOL:

  - (DELIMITER)
  - (DELIMITER SCALE)
  - (DELIMITER SCALE STRETCH)
  - (DELIMITER SCALE STRETCH END MID LEFT RIGHT)
  - (#f SCALE STRETCH BOTTOM TOP LEFT RIGHT)

- DELIMITER (EXTEXT):
  Delimiter symbol.
  `#f` draws the delimiter with BOTTOM and TOP without masks and
  without a middle segment. This is intended for brackets.

- SCALE (number):
  Scale factor from EM to staff spaces. Default is 255/1000.

- STRETCH (number or #f):
  Stretch factor.
  `#f` does not stretch (= 1). This is the default.

- END (number):
  Relative height of the end segments of DELIMITER.

- MID (number):
  Relative height of the middle segment of DELIMITER.

- BOTTOM, TOP (EXTEXT):
  Symbols to draw as end segments if DELIMITER is `#f`.

- LEFT, RIGHT (number or #f):
  X extent of the fitting segment.
  `#f` uses the `thickness` property whose default is 0.45 for brackets.


Multi-segment spanners
----------------------

Text spans and trill spans assembled from multi-segment glyphs.

```scheme
(spanner
  (STYLE
    SPANNER-ENTRY
    ...
  )
  ...
)
```

- STYLE (symbol):
  trill, vibrato, wavy, ...

- SPANNER-ENTRY:

  - (text TEXT-LEFT . TEXT-RIGHT)
  - (0 . MAIN)
  - (TEMPO FASTER . SLOWER)

- TEXT-LEFT, TEXT-RIGHT (CP):
  Left and right symbol to be placed on each spanner piece.
  No entry equals `(text 0 . 0)`.

- TEMPO (index):
  Absolute tempo.

- MAIN (CP):
  Main (medium) extender line segment for tempo 0.

- FASTER, SLOWER (CP):
  Faster (narrower) and slower (wider) extender line segment for TEMPO.


Fingering
---------

```scheme
(fingering (#t #t
  FINGERING-ENTRY
  ...
))
```

- FINGERING-ENTRY:

  - (TOKEN SYMBOL)
  - (TOKEN SYMBOL . SYMBOL-ITALIC)

- TOKEN (string):
  "th", "p", "i", ...

  The fingering symbols p, i, m, a, x are used by the `StrokeFinger` grob.

- SYMBOL (EXTEXT):
  Fingering symbol.


Piano pedals
------------

```scheme
(pedal (#t #t
  (TOKEN SYMBOL)
))
```

- TOKEN (string):
  "Ped.", "Sost.", "*", ...

- SYMBOL (EXTEXT):
  Piano pedal symbol.


Harp pedals
-----------

```scheme
(harp (#t #t
  (TOKEN SYMBOL)
))
```

- TOKEN (string):
  "^", "-", "v", ...

- SYMBOL (EXTEXT):
  Harp pedal symbol.


Ottavation
----------

```scheme
(ottava (#t #t
  (TOKEN SYMBOL)
  ...
))
```

- TOKEN (string):
  "8", "8va", "15", "15ma", ...

- SYMBOL (EXTEXT):
  Ottavation symbol.


### Ottavation styles

```scheme
(ottavation
  (STYLE
    OTTAVATION-ENTRY
    ...
  )
  ...
)
```

- OTTAVATION-ENTRY:

  - (OCTAVE . DEFINITION)
  - (OCTAVE DEFINITION-DOWN . DEFINITION-UP)

- OCTAVE (index):
  Absolute octave number.

- DEFINITION (string):
  Ottavation symbol defined as ottava tokens.


Tuplet numbers
--------------

### Digits

[Number table](#numbers) with style `tuplet`.


### Notes

`\note-by-number` with style `metronome`.


### Special symbols

```scheme
(tuplet (#t
  (NAME SYMBOL)
  ...
))
```

- NAME (string):
  ":"

- SYMBOL (EXTEXT):
  Special tuplet symbol.


Tremolo marks
-------------

```scheme
(tremolo
  (STYLE
    (FLAGS SYMBOL)
    ...
  )
  ...
)
```

- STYLE (symbol):
  beam-like, fingered, cue

- FLAGS (integer):
  Number of flags for subdivision, usually 1 to 5.

- SYMBOL (EXTEXT or #f):
  Tremolo symbol.

Style `cue` is used for cue notes, i.e. for smaller `beam-thickness`.
If SYMBOL is `#f` the tremolo symbol is composed using the symbol
with 1 flag of the current style, compressed according to `beam-thickness`.


Stem decorations
----------------

```scheme
(stem (#t
  (NAME SYMBOL)
  ...
))
```

- NAME (string):
  "buzzroll", "sprechgesang", "sussurando", "ricochet2", ...

- SYMBOL (EXTEXT):
  Stem decoration symbol (tremolo mark, accordion ricochet).


Grace note slashes
------------------

```scheme
(grace
  (STYLE
    (LOG SYMBOL-DOWN . SYMBOL-UP)
    ...
  )
)
```

- STYLE (symbol):
  default
  This is the flag style.

- LOG (integer):
  Duration log, usually 3 to 10.

- SYMBOL:

  - (GRACE OFFSET-X . OFFSET-Y)

- OFFSET (number):
  Offset for the grace note slash. Is scaled by font-size.

- GRACE (EXTEXT):
  Grace note slash.


Laissez vibrer
--------------

```scheme
(lv
  (STYLE
    (LIMIT SYMBOL-DOWN . SYMBOL-UP)
    ...
  )
)
```

- STYLE (symbol):
  default (usually the only style)

- LIMIT (number):
  The first entry with LIMIT ≥ the specified size is selected.

- SYMBOL (EXTEXT):
  Laissez vibrer symbol.


Arpeggios
---------

```scheme
(arpeggio
  (STYLE
    (DIR SYMBOL-DOWN . SYMBOL-UP)
    ...
  )
)
```

- STYLE (symbol):
  default, swash

- DIR (integer):

  - 0 (no direction): Simple arpeggio SYMBOL-UP (DOWN is not used).
  - 1 (or any other value): Arpeggio with arrow.

- SYMBOL:

  - (BOTTOM MID TOP)

- BOTTOM, MID, TOP (EXTEXT):
  Arpeggio line segments. MID is drawn zero or more times.
  BOTTOM and TOP are always drawn.


Percent repeats
---------------

```scheme
(percent (#t
  (NAME SYMBOL)
  ...
))
```

- NAME (string):
  "/", "//", "%", "%%"

- SYMBOL (EXTEXT):
  Percent repeat symbol.


Fret diagrams
-------------

```scheme
(fret (#t
  FRET-ENTRY
  ...
))
```

- FRET-ENTRY:

  - (NAME SYMBOL)
  - (FRETS FRETBOARD . FRETBOARD-NUT)

- NAME (string):
  ".", "x", "o"

- SYMBOL (EXTEXT):
  Mark for normal, muted, or open string.

- FRETS (integer):
  Number of frets, usually 3 to 6.

- FRETBOARD (EXTEXT):
  Fret board symbol with normal or thick top fret line.


### Markup properties

- `fret-diagram-details` (alist):
  The following keys are supportet:

  - `top-fret-thickness` (number):
    A value > 1 draws a fret board with thick top fret line. Default is 3.

  - `finger-code` (symbol):
    Type (position) of fingering indications.
    `below-string` (default), `none`.

  - `finger-style` (symbol):
    Number style of fingering indications. Default is `sans`.


Accordion registers
-------------------

The module `(scm accreg)` is not required.

```scheme
(accordion
  (ekm
    (#f . 0))
  (dot . ACCREG-DOT)
  (STYLE
    ACCORDION-ENTRY
    ...
  )
)
```

- ACCREG-DOT (EXTEXT):
  Combining accordion dot symbol.

- STYLE (symbol):

  - d (discant)
  - sb (standard bass)
  - sb4 (standard bass, four reed)
  - sb5 (standard bass, five reed)
  - sb6 (standard bass, six reed)
  - fb (free bass)
  - sq (square)

- ACCORDION-ENTRY:

  - (NAME ACCREG)
  - (NAME ACCREG-EMPTY (DOT-X . DOT-Y) ...)

- NAME (string):
  "1", "10", "1+0", "Soprano", "Alto", ...

- ACCREG (EXTEXT):
  Accordion register symbol.

- ACCREG-EMPTY (EXTEXT):
  Combining empty accordion register symbol.

- DOT-X, DOT-Y (integer):
  Position of ACCREG-DOT in percent of the extent of ACCREG-EMPTY.


Falls and doits
---------------

```scheme
(brass
  (STYLE
    (LOG SYMBOL-DOWN . SYMBOL-UP)
    ...
  )
)
```

- STYLE (symbol):
  bend, rough, smooth, scoop
  `scoop` is used by `\ekm-scoop`.

- LOG (integer):
  Duration log, usually 0 to 2.

- SYMBOL:

  - BRASS
  - (BRASS . ALIGN)

- BRASS (EXTEXT):
  Fall/doit (lift) or scoop/plop symbol.
  A single BRASS must be CP.

- ALIGN (boolean):
  `#t` aligns the symbol up. Usually for rough and smooth down.


Figured bass
------------

### Digits

Number table with style `fbass`.


### Combining and precomposed symbols

```scheme
(fbass (#t
  (NAME SYMBOL)
  ...
))
```

- NAME (string):
  "\\+", "\\\\", "/", "2\\+", ...

- SYMBOL (EXTEXT):
  Combining symbol or precomposed bass figure for augmented/diminished.


### Accidentals

```scheme
(fbass-acc (#t
  (ALTERATION SYMBOL)
  ...
))
```

- ALTERATION (rational):
  0, 1/2, 1, 3/2, -1/2, ...

- SYMBOL (EXTEXT):
  Bass figure accidental.


Lyrics
------

```scheme
(lyric (#t
  (TOKEN SYMBOL)
  ...
))
```

- TOKEN (char):
  `~`, `_`, `%` ...

- SYMBOL (EXTEXT):
  Special lyric symbol.


Chord names
-----------

[Ekmelily](https://github.com/tr-igem/ekmelily) ("cosmufl.ily")
draws SMuFL accidentals in chord names.

```scheme
(chord (#t
  CHORD-ENTRY
  ...
))
```

- CHORD-ENTRY:

  - (NAME SYMBOL)
  - (NAME SYMBOL . SYMBOL-SUPERSCRIPT)

- NAME (char or string):
  `o`, `h`, `7`, `+`, `-`, "\uHHHH", ...

- HHHH:
  Code point of an accidental, e.g. U+E260 (accidentalFlat).

- SYMBOL (EXTEXT):
  Chord name symbol.


Analytics
---------

```scheme
(analytics (#t #t
  (TOKEN SYMBOL)
  ...
))
```

- TOKEN (string):
  "H", "CH", "N", ...

- SYMBOL (EXTEXT):
  Analytics symbol.


Function theory
---------------

See [LSR/Item?id=967](https://lsr.di.unimi.it/LSR/Item?id=967) for `\ekmFunc`.

```scheme
(func
  (#t #t
    (TOKEN SYMBOL)
    ...
  )
  (pivot . PIVOT-SEGMENTS)
)
```

- TOKEN (string):
  "D", "DD", "/D", "S", ...

- SYMBOL (EXTEXT):
  Function theory symbol.

- PIVOT-SEGMENTS (list):
  [Segments](#segment-bar) of a pivot chord symbol.


Arrows
------

An arrow or arrow head for a specific orientation is either a given symbol,
or it is achieved by flipping or rotating through 90° or 45°.

```scheme
(arrow
  (ekm
    (0 0 1 2 3 4 5 6 7)
    (1 0)
    (2 0 4)
    (4 0 2 4 6)
    (-1 . #(0 (0 . -45) (0 . -90) (1 . ,Y) (0 . ,Y) (7 . ,Y) (2 . ,X) (1 . ,X)
            0 (8 . -45) (8 . -90) (9 . ,Y))))
  (STYLE . INDEX-TABLE)
  ...
)
```

- STYLE (symbol):
  `black`, `white`, `open`, ...

- INDEX-TABLE:

  - AR
  - #(AR-N)
  - #(AR-N AR-S)
  - #(AR-N AR-E AR-S AR-W)
  - #(AR-N AR-NE AR-E AR-SE AR-S AR-SW AR-W AR-NW)
  - #(AR-N AR-NE AR-E AR-SE AR-S AR-SW AR-W AR-NW AR-NS AR-NESW AR-EW AR-SENW)

- AR (CP):
  Arrow or arrow head.
  For single AR: CP + 0 to 7  =>  AR-N AR-NE AR-E ... AR-NW


Percussion
----------

A percussion beater for a specific orientation is either a given symbol,
or it is achieved by flipping or rotating through 90° or 30°.


```scheme
(beater
  (ekm
    (0 0 4 1 7)
    (1 0)
    (2 0 4)
    (4 0 4 1 7)
    (-1 . #(0 (0 . -30) (0 . -90) (1 . ,Y) (0 . ,Y) (7 . ,Y) (2 . ,X) (1 . ,X)
            0 (8 . -30) (8 . -90) (9 . ,Y))))
  (STYLE . INDEX-TABLE)
  ...
)
```

- STYLE (symbol):
  `xyl-soft`, `timpani-soft`, `stick`, ...

- INDEX-TABLE:

  - BTR
  - #(BTR-N)
  - #(BTR-N BTR-S)
  - #(BTR-N BTR-S BTR-NE BTR-NW)

- BTR (CP):
  Percussion beater.
  For single BTR: CP + 0 to 3  =>  BTR-N BTR-S BTR-NE BTR-NW


Level display
-------------

Electronic music symbols: Volume level, MIDI controller

```scheme
(level
  (STYLE
    SUBSTITUTE-ENTRY
    (LEVEL SYMBOL)
    ...
    (+inf.0 . #f)
  )
  ...
)
```

- STYLE (symbol):
  `fader`, `midi`

- SUBSTITUTE-ENTRY:

  - (-1 . PRECISION)
  - (-1 EMPTY . THUMB)

- PRECISION (number):
  Rounding factor for the specified level, usually 20.
  Select the first entry with LEVEL ≥ the specified level rounded
  to the nearest mutliple of PRECISION.

- EMPTY, THUMB (EXTEXT):
  Combining empty display symbol and thumb symbol.
  Select the entry with LEVEL = the specifed level, else use EMPTY and THUMB.

- LEVEL (number):
  0 (first entry), 100 (last entry).

- SYMBOL (EXTEXT):
  Level display symbol.


Miscellaneous
-------------

```scheme
(misc (#t
  MISC-ENTRY
  ...
))
```

- MISC-ENTRY:

  - (KEY SYMBOL)
  - (KEY SYMBOL-1 . SYMBOL-2)

- KEY (symbol, string)
  `eyeglasses`, `metronome`


Numbers
-------

A number is either composed of digits from an index table,
or a precomposed symbol from a normal style table,
and/or created with a markup procedure.

```scheme
(number
  (STYLE . DIGIT)
  (STYLE . #(DIG0 DIG1 DIG2 DIG3 DIG4 DIG5 DIG6 DIG7 DIG8 DIG9))
  (STYLE . PROC)
  (STYLE
    (NUMBER . SYMBOL)
    ...
    (ekm FALL-BACK-STYLE . FALL-BACK-PROC)
  )
  ...
)
```

- STYLE (symbol):
  default, time, tuplet, fingering, clef-modifier, fbass, func, string, ...

- DIGIT (CP):
  Symbol for digit 0.

- DIG0 - DIG9 (EXTEXT):
  Symbol for digit 0 to 9.

- SYMBOL (EXTEXT):
  Symbol for NUMBER (not digit).

- PROC (procedure):
  Markup procedure called (PROC STYLE NUM) where NUM is the decimal digit
  string of the specified number.
  STYLE `default` uses `\ekm-lily` to draw with LilyPond fonts.

- FALL-BACK-STYLE (symbol):
  Style used by a recursive `\ekm-number` if there is no NUMBER equal
  the specified number.

- FALL-BACK-PROC (procedure):
  Markup procedure called (FALL-BACK-PROC NUM) where NUM is the result
  of a recursive `\ekm-number` with FALL-BACK-STYLE.


### Signs in numbers

```scheme
(sign
  (STYLE
    SOLIDUS SMALL-SLASH LARGE-SLASH PLUS)
  ...
)
```

- STYLE (symbol):
  serif, time

- SOLIDUS (EXTEXT or #f):
  Slash symbol for horizontal fractions.

- SMALL-SLASH (EXTEXT or #f):
  Slash symbol for small diagonal fractions.

- LARGE-SLASH (EXTEXT or #f):
  Slash symbol for large diagonal fractions.

- PLUS (EXTEXT or #f):
  Plus symbol for use between integer and fraction part (mixed number).


### Precomposed fractions

```scheme
(fraction
  (ekm)
  (STYLE
    (FRACTION . SYMBOL)
    ...
  )
  ...
)
```

- STYLE (symbol):
  time

- FRACTION (rational)

- SYMBOL (EXTEXT):
  Precomposed fraction symbol.


Parentheses
-----------

A parenthesis is either a symbol from a normal style table,
and/or created with a markup procedure.

```scheme
(parens
  (STYLE
    PARENTHESIS
    BRACKET
    BRACE
    ANGLE
  )
  (STYLE
    (FALL-BACK-STYLE . FALL-BACK-PROC)
  )
  ...
)
```

- STYLE (symbol):
  default, ekm, dynamic, hairpin, clef-modifier, fingering, notehead, accidental, ...

- PARENTHESIS, BRACKET, BRACE, ANGLE:

  - (SYMBOL-LEFT . SYMBOL-RIGHT)
  - #f

  Not all entries are required, but they must be arranged in this order.

- SYMBOL-LEFT, SYMBOL-RIGHT (EXTEXT):
  Left and right parenthesis symbol.

- FALL-BACK-STYLE (symbol):
  Style to be used instead of STYLE.

- FALL-BACK-PROC (procedure):
  Markup procedure called (FALL-BACK-PROC STYLE SYMBOL) where SYMBOL is
  the left or right parenthesis symbol of FALL-BACK-STYLE.
  STYLE `default` uses `\ekm-lily` to draw with LilyPond fonts.


Segment bar
-----------

A segment bar is a horizontal or vertical sequence of a start
(LEFT or DOWN) symbol, a bar, and a stop (RIGHT or UP) symbol.
The bar can be drawn in two forms:

- A sequence of adjoined bar symbols.
  They are stretched (scaled) as needed to fit the desired length
  with a whole number of symbols.

- A filled box with the thickness given by the extent of a symbol,
  by an explicit extent, or by metadata (engravingDefaults).

A segment bar is drawn with `\ekm-segment-bar`.
Used by [note clusters](#note-clusters) in table `cluster`,
[compressed multi-measure rests](#multi-measure-rests) in table `mmrest`,
and [pivot chord symbols](#function-theory) in table `func`.

```scheme
(BAR SYMBOL-START . SYMBOL-STOP)
```

- BAR:

  - BAR-SYMBOL
  - BAR-DRAW

- BAR-SYMBOL (EXTEXT):
  Draws a sequence of BAR-SYMBOL.

- BAR-DRAW:
  Draws a filled box.

  - (draw BAR-EXTENT-SYMBOL)
  - (draw . BAR-EXTENT)
  - (draw . BAR-METADATA)

- BAR-EXTENT-SYMBOL (EXTEXT):
  Symbol whose extent is used for the bar.

- BAR-EXTENT (pair):
  Extent of the bar.

- BAR-METADATA (symbol):
  Metadata name of the bar thickness, e.g. `hBarThickness`.

- SYMBOL-START, SYMBOL-STOP (EXTEXT):
  Edge symbols of the bar.


Orientation
-----------

Used by `\ekm-label` for the label position.

```scheme
ekm-orient-pos '#(
  OFFSET-0
  ...
)
```

- OFFSET-I (pair):
  Offset for the orientation index I = 0 to 7.


Staff line positions
--------------------

New entries are added as necessary by `ekm-linepos`.
Used by multi-measure rests.

```scheme
ekm-linepos-tab (
  (LINES POSITION ...)
  ...
)
```

- LINES (integer):
  Number of staff lines.

- POSITION (integer):
  Standard line position in the range LINES - 1 to - (LINES - 1).
