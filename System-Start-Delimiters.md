```lilypond
\ekmSmuflOn #'systemstart
```
Draw SMuFL system start delimiters, using `\ekm-system-start`.


## \\ekm-system-start

```lilypond
\ekm-system-start STYLE HEIGHT
```
Draw a system start delimiter of HEIGHT in staff units as markup.

Used property:
- `font-size` (0)

| STYLE | |
|-|-|
| `'brace` | brace |
| `'bracket` | bracketTop |
|  | bracketBottom |


## Example

```lilypond
\new GrandStaff
<<
  \new StaffGroup
  <<
    \new Staff { c''1 }
    \new Staff { c''1 }
  >>
  \new Staff { c''1 }
  \new Staff { c''1 }
>>

\layout {
  \context {
    \Score
    \ekmSmuflOn #'systemstart
    \omit Clef
    \omit TimeSignature
  }
}
```
![System start delimiters example](images/system-start-delimiters-example.svg)
