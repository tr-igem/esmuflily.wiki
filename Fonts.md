Esmuflily requires a [SMuFL](http://www.smufl.org/) compliant font.

It uses [Ekmelos](https://github.com/tr-igem/ekmelos) by default.
Another font can be selected, either with the variable preceding the include file
```
ekmFont = FONT
```
or with the command line option
(produces a warning "no such internal option" which can be ignored)
```
-dekmfont=FONT
```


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

> The [markup commands](Basic-Markup-Commands) `\ekm-charf` and `\ekm-str`
> can draw paths independent of this global setting,
> but still require `ekm-path-stencil`.

Note that paths do not support:

- Spaces and other glyphs without a contour.
- Font features like stylistic alternates and ligatures.
- Side-bearing.

Example:
```
\ekm-chars #'(#xE262 #xE566 #xEAA6 #xEAA5)
```
The path (SVG) output
ignores the ligature of sharp (U+E262) and trill (U+E566),
and the segments of the trill span do not overlap.

    ![Drawing paths examples](https://github.com/user-attachments/assets/ae859b19-8216-4da6-b48d-33227e28cacc)


    ![Drawing paths examples](../../docs/images.fonts-drawing-paths.svg)
