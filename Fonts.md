Esmuflily requires a [SMuFL](http://www.smufl.org/) compliant font.

It uses [Ekmelos](https://github.com/tr-igem/ekmelos) by default.
Another font can be selected, either with the variable preceding the include file
```lilypond
ekmFont = "FONT"
```
or with the command line option
```
-dekmfont=FONT
```

Both, Esmuflily and [Ekmelily](https://github.com/tr-igem/ekmelily)
select a font that way.
Separate fonts for graphical objects can be specified
with the property `font-name`, such as
```lilypond
\override NoteHead.font-name = #"FONT"
```

> [!CAUTION]
> The property `font-series` is used internally by Esmuflily
> for SMuFL support in several graphical objects
> (`NoteHead`, `Script`, `Fingering`, etc.)
>
> Do not override it.


Drawing paths
-------------

Esmuflily supports drawing paths instead of font glyphs,
which allows to produce stand-alone SVG output.

A trailing `#` in FONT switches to globally drawing paths,
i.e. it effects all SMuFL output.
It includes the file "FNAME-paths.ily" if available,
where FNAME is the font name in all lowercase.
This file must provide the Scheme procedure `ekm-path-stencil`.

Such a file can be generated with
[pathtable.py](https://github.com/tr-igem/ekmelos/blob/main/scripts/pathtable.py).
See [ekmelos-paths.ily](https://github.com/tr-igem/ekmelos/blob/main/ly/ekmelos-paths.ily).
for the Ekmelos font.

Paths do not support:

- Spaces and other glyphs without a contour.
- Font features like stylistic alternates and ligatures.
- Side-bearing.

Example:
```lilypond
\ekm-chars #'(#xE262 #xE566 #xEAA6 #xEAA5)
```
The path (SVG) output
ignores the ligature of sharp (U+E262) and trill (U+E566),
and the side-bearing of the trill span segments, so they do not overlap.

  ![Drawing paths examples](images/fonts-drawing-paths.svg)

> The markup commands [\\ekm-charf](Basic-Markup-Commands#ekm-charf)
> and [\\ekm-str](Basic-Markup-Commands#ekm-str)
> can draw paths independent of this global setting,
> but still require `ekm-path-stencil`.

> The markup command [\\ekm-lily](Basic-Markup-Commands#ekm-lily) cannot draw paths.
