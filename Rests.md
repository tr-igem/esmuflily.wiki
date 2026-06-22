```
\ekmSmuflOn #'rest
```
Draw SMuFL rests and multi-measure rests,
as well as SMuFL time signature digits for multi-measure rest numbers.

The style can be set with `\override Rest.style = #STYLE`.

STYLE: \
`
default
classical
z
`


## Rest Markup


```
\ekm-rest DURATION
```
Draw either a rest or a multi-measure rest with DURATION as markup.

----

```
\ekm-rest-by-number LOG DOT-COUNT
```
Draw a rest with duration LOG and DOT-COUNT augmentation dots as markup.
The dots are vertically centered, contrary to `\rest-by-number`.

LOG is in the range -3 to 10.

Used properties:
- `font-size` (0)
- `ledgers` ('(-1 0 1))
- `style` ('())

----

```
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
