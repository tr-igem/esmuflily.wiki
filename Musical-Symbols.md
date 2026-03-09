A musical symbol supported by Esmuflily is defined with an
[EXTEXT](Extended-Text) value. This is

- a code point,
- a list of code points,
- or a markup.

All default musical symbols are SMuFL recommended characters
defined with their Unicode code point.
See the Ekmelos include file
[ekmelos-map.ily](https://github.com/tr-igem/ekmelos/blob/main/ly/ekmelos-map.ily)
with definitions to access glyphs by name.


Maintenance
-----------

Esmuflily maintains the musical symbols in hierarchical categories:

- The main category is the type.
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

### Examples

- noteheadXHalf (U+E0A8) is associated with
  type `notehead`, style `cross`, and duration log `1`.

- flag8thUp (U+E240) is associated with
  type `flag`, style `default`, duration log `3`, and direction `UP`.

- keyboardPedalSost (U+E659) is associated with
  type `pedal`, and token `"Sost."`.


Customize musical symbols
-------------------------

> All musical symbols are assembled in a single internal table.

> The style `ekm` is reserved for special purpose
  (with type accordion, number, arrow, etc.)

```
\ekmMergeType TYPE TABLE
```
Merge TABLE (an alist) with musical symbols for TYPE (a symbol)
into the internal table,
i.e. new musical symbols, styles, names, and tokens are added,
and already existing ones are replaced.
See [Internals](Internals) for all types and the table structure.

If TYPE is `'defaults` or `'glyphs`,
TABLE is merged into the respective metadata table.
See [Internals of Metadata](Internals-of-Metadata).
