```
\ekmSmuflOn #'tuplet
```
Draw SMuFL tuplet numbers as numerator only.
Set the first formatting function below,
so this switch is not required if one of these functions
is set explicitly.

| | |
|-|-|
| `0` | tuplet0 |
|  | : |
| `9` | tuplet9 |
| `:` | tupletColon |

----

```
ekm-tuplet-number::calc-denominator-text
```
```
ekm-tuplet-number::calc-fraction-text
```
```
(ekm-tuplet-number::non-default-tuplet-denominator-text NUM)
```
```
(ekm-tuplet-number::non-default-tuplet-fraction-text NUM DENOM)
```
```
(ekm-tuplet-number::append-note-wrapper FUNCTION DURATION)
```
```
(ekm-tuplet-number::fraction-with-notes NUM-DURATION DENOM-DURATION)
```
```
(ekm-tuplet-number::non-default-fraction-with-notes NUM NUM-DURATION DENOM DENOM-DURATION)
```
Tuplet formatting functions.
The last three draw `'metronome` style notes for the specified durations.

----

```
(ekm-tuplet-number NUM DENOM)
```
Draw NUM:DENOM, or NUM only if DENOM is 0.
Use the actual tuplet fraction for NUM or DENOM if `#f` is specified.
It is called by the first four functions above,
i.e. they are equivalent to:
```
(ekm-tuplet-number #f 0)
(ekm-tuplet-number #f #f)
(ekm-tuplet-number NUM 0)
(ekm-tuplet-number NUM DENOM)
```

## Examples

```lilypond
\relative c'' {
  \cadenzaOn

  \override TupletNumber.text =
    #ekm-tuplet-number::calc-denominator-text
  \tuplet 5/4 {
    f8 e f
    \tuplet 3/2 { e[ f g] }
  }

  \override TupletNumber.text =
    #ekm-tuplet-number::calc-fraction-text
  \tuplet 2/3 { e4 d }

  \once \override TupletNumber.text =
    #(ekm-tuplet-number::non-default-fraction-with-notes
      12 (ly:make-duration 3 0)
      4 (ly:make-duration 2 0))
  \tuplet 3/2 { c4. b a g }
}
```
![Tuplet numbers examples](images/tuplet-numbers-examples.svg)
