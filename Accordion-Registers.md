```
\ekm-accordion NAME
```
Draw an accordion register symbol as markup.

NAME has a prefix for the register style separated by a space.

- `"d …"`: Discant. `"d"` is the default prefix and can be omitted.
- `"sb …"`: Standard bass
- `"sb4 …"`: Standard bass, four reed
- `"sb5 …"`: Standard bass, five reed
- `"sb6 …"`: Standard bass, six reed
- `"fb …"`: Free bass
- `"sq …"`: Square

Most of the symbols use precomposed glyphs.
The others are composed using accdnCombRH3RanksEmpty (U+E8C6) etc.

> The module `(scm accreg)` is not required.

----

```
\ekmAccordion NAME
```
Set an accordion register symbol as a standalone music event.
This is equivalent to `<> ^ \markup \ekm-accordion NAME`.
