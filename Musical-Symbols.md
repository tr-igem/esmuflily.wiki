Musical Symbols
===============

A musical symbol supported by Esmuflily is defined with an
[EXTEXT](Special-Values#EXTEXT) value. This is

- a code point,
- a list of code points,
- or a markup.

All default musical symbols are SMuFL recommended characters
defined with their Unicode code point.
See the Ekmelos include file
[ekmelos-map.ily](https://github.com/tr-igem/ekmelos/blob/main/ly/ekmelos-map.ily)
with definitions to access glyphs by name.

Esmuflily maintains the musical symbols in hierarchical categories:

- The main category is the *type* (usage).
  Most of the types correspond to LilyPond's graphical objects,
  like note heads, flags, rests, and clefs.

- Sub-categories are
  style,
  duration log,
  direction,
  name (identifier),
  token (for definition strings),
  maximum size,
  and others.

> All musical symbols are assembled in a single internal table.
> See [Internals](Internals) for all types and the table structure.


Examples
--------

- The symbol noteheadXHalf (U+E0A8) is associated with
  type `notehead`, style `cross`, and duration log `1`.

- The symbol flag8thUp (U+E240) is associated with
  type `flag`, style `default`, duration log `3`, and direction `UP`.

- The symbol keyboardPedalSost (U+E659) is associated with
  type `pedal`, and token `"Sost."`.


Customize Musical Symbols
-------------------------

A table (an alist) with custom musical symbols can be provided:

- in a font-specific [cache file](Font-Metadata),
  "ekmd-FNAME.scm" or "types-FNAME.scm",
  for one or more types.

- with the command
  ```
  \ekmMergeType TYPE TABLE
  ```
  for a single TYPE (a symbol).

The table is merged with the default musical symbols, i.e.
new symbols, styles, names, and tokens are added,
and already existing ones are replaced.

> For note heads, clefs, and dynamics,
> Esmuflily currently supports only code points,
> not universal [EXTEXTs](Special-Values#EXTEXT).
