```
\ekmSmuflOn #'lyric
```
Draw the words in a lyric input mode (`\lyricmode` etc.)
with `\ekm-tied-lyric`.

> The characters `_` and `%` must be quoted
> in order to be passed on to this command.

----

```
\ekm-tied-lyric STRING
```
Draw STRING as markup, replacing the tokens `~ ~~ _ %`
with the corresponding glyphs.
The space between the adjoining words depends on the width of the
respective glyph, while the property `word-space` is ignored.

In the token `~?~` for narrow elision,
`?` can be any Unicode character, not only ASCII.
