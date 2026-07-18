## \\ekmBreathing

```lilypond
\ekmBreathing EXTEXT
```
Draw a breathing sign or caesura from [EXTEXT](Extended-Text).


## Examples

```lilypond
\relative c'' {
  c4
  \ekmBreathing ##xE4CE
  c
  \ekmBreathing ##xE4D1
  c
  \ekmBreathing #'(#xE4D1 1)
  c
}
```
![Breathing signs and caesuras example](images/breathing-signs-and-caesuras-example.svg)
