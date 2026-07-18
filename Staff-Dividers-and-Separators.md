## \\ekmStaffDivider

```lilypond
\ekmStaffDivider DIRECTION
```
Draw the next barline with an indicator to split or recombine
the staff and set a `\break`.

| DIRECTION | |
|-|-|
| `DOWN` | staffDivideArrowDown |
| `UP` | staffDivideArrowUp |
| `CENTER` | staffDivideArrowUpDown |


## \\ekmSlashSeparator

```lilypond
system-separator-markup = \ekmSlashSeparator SIZE
```
Draw a system separator mark, corresponding to SIZE
(set within a `\paper` block).

| SIZE | |
|-|-|
| `0` | systemDivider |
| `≤ 1` | systemDividerLong |
| `> 1` | systemDividerExtraLong |


## Example

```lilypond
\new Staff
<<
  \new Voice {
    \relative c'' {
      \voiceOne
      g4 a b c
      \bar "||" \ekmStaffDivider #CENTER
    }
  }
  \new Voice {
    \relative c' {
      \voiceTwo
      e4 c f e
    }
  }
>>
```
![Staff dividers example](images/staff-dividers-example.svg)
