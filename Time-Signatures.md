```
\ekmSmuflOn #'time
```
Draw SMuFL time signatures.

----

```
\ekmCompoundMeter TIME-SIGNATURE
```
Set the numeric time signature.

----

```
\ekm-compound-meter TIME-SIGNATURE
```
Draw the numeric time signature as markup.

Compound meters use the large plus sign between fractions and
the small plus sign between the numbers in a numerator.
Some rational numbers can be part of a numerator.
If specified in a pair, e.g. `(1 . 1/2)`, this is treated
as a single number without a plus sign in between.


## Cadenza Signatures

```
\ekmCadenzaOn STYLE
```
Start a cadenza like `\cadenzaOn` and set a SMuFL signature.

STYLE: \
`
"X"
"~"
`
