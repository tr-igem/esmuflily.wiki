```lilypond
\ekmSmuflOn #'rest
```
Draw SMuFL rests and multi-measure rests,
as well as SMuFL time signature digits for multi-measure rest numbers.

The style can be set with
```lilypond
\override Rest.style = #STYLE
```

| STYLE | |
|-|-|
| `'default` | restMaxima |
|  | : |
|  | rest1024th |
| `'classical` | restQuarterOld |
|  | : |
| `'z` | restQuarterZ |
|  | : |

![Rests: default classical z](images/rests.svg)

 


## Examples

Here, the multi-measure rest numbers are SMuFL glyphs,
while the time signatures are from LilyPond's Emmentaler font.

```lilypond
\relative c'' {
  \ekmSmuflOn #'rest
  \compressMMRests {
    \time 2/4
    R2 R1 R\breve R\longa R\maxima
  }
}
```
![Rests example 1](images/rests-example-1.svg)

```lilypond
\relative c'' {
  \ekmSmuflOn #'rest
  \compressMMRests {
    \time 3/4
    R2.*3
    R2.*7
    R2.*10
    \override MultiMeasureRest.space-increment = -2.5
    R2.*30
  }
}
```
![Rests example 2](images/rests-example-2.svg)

 


Rest Markup
-----------

### \\ekm-rest

```lilypond
\ekm-rest DURATION
```
Draw either a rest or a multi-measure rest with DURATION as markup.


### \\ekm-rest-by-number

```lilypond
\ekm-rest-by-number LOG DOT-COUNT
```
Draw a rest with duration LOG and DOT-COUNT augmentation dots as markup.
The dots are vertically centered, contrary to `\rest-by-number`.

LOG is in the range -3 to 10.

Used properties:
- `font-size` (0)
- `ledgers` ('(-1 0 1))
- `style` ('())


### \\ekm-multi-measure-rest-by-number

```lilypond
\ekm-multi-measure-rest-by-number MEASURES
```
Draw a multi-measure rest as markup,
with the number placed centered above unless it is 1.

Used properties:
- `font-size` (0)
- `expand-limit` (10)
- `style` ('())
- `word-space`
- `width` (8)
- `multi-measure-rest-number` (#t)
