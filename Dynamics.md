```
\ekmSmuflOn #'dynamic
```
Draw SMuFL absolute dynamic marks, using `\ekm-dynamic`.

----

```
\ekm-dynamic DEFINITION
```
Draw a dynamic symbol according to [DEFINITION](Definition-String) as markup.

DEFINITION must be either a single token or a sequence of the letters
f, m, n, p, r, s, z, whose corresponding symbols are concatenated.
This is slightly different from the usual interpretation
of definition strings.

----

```
\ekmParensDyn STYLE DYNAMIC-MARK
```
Draw the absolute dynamic mark parenthesized.

STYLE: \
`
default
bracket
brace
angle
`

----

```
\ekmParensHairpin STYLE
```
Draw the subsequent hairpin parenthesized.

STYLE: \
`
default
bracket
`
