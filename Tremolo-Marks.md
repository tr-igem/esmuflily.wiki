```
\ekmSmuflOn #'tremolo
```
Draw SMuFL tremolo marks on stems.

The style can be set with `\override StemTremolo.shape = #STYLE`.

STYLE: \
`
beam-like
fingered
`

----

```
\ekmTremolo EXTEXT MUSIC
```
Draw a tremolo mark from [EXTEXT](Extended-Text) on the stems
of the tremolo notes in MUSIC, independent of the subdivision `:N`,
and independent of the `tremolo` switch.
A list of code points or a markup is centered horizontally, while
a single code point is assumed being a centered stem decoration.

Some strings are defined as names of symbols: \
`
buzzroll
penderecki
stockhausen
unmeasured
unmeasuredS
`
