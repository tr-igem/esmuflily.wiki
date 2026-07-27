Install from folder [ly](https://github.com/tr-igem/esmuflily/tree/main/ly)
the following files:

- "esmufl.ily"
- "ekmd.scm"
- "ekmd-template.scm"

"ekmd-template.scm" is required only if no [metadata cache file](Font-Metadata)
exists for the desired [font](Fonts). \
For some fonts, a cache file is already available:

- "ekmd-bravura.scm"
- "ekmd-ekmelos.scm"
- "ekmd-leland.scm"
- "ekmd-petaluma.scm"
- "ekmd-sebastian.scm"

Add the following lines near the top of your LilyPond input file.
`ekmFont` is optional but must be placed before `\include`.

```lilypond
ekmFont = "FONT"
\include "esmufl.ily"
```


Esmuflily + Ekmelily
--------------------

See [Cosmuflily](Cosmuflily)
to combine Esmuflily with [Ekmelily](https://github.com/tr-igem/ekmelily)
for a full SMuFL support.
