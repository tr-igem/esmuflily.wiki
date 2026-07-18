The ottavation style can be set with
```lilypond
\set Staff.ottavationMarkups = #(ekm-ottavation STYLE)
```

| STYLE | |
|-|-|
| `'numbers` |  |
| ±1 | ottava |
| ±2 | quindicesima |
| ±3 | ventiduesima |
| `'ordinals` |  |
| +1 | ottavaAlta |
| -1 | ottavaBassa |
| +2 | quindicesimaAlta |
| -2 | quindicesimaBassa |
| +3 | ventiduesimaAlta |
| -3 | ventiduesimaBassa |
| `'simple-ordinals` |  |
| +1 | ottava |
|  | octaveBaselineV |
|  | octaveBaselineA |
| -1 | ottavaBassaVb |
| +2 | quindicesima |
|  | octaveBaselineM |
|  | octaveBaselineA |
| -2 | quindicesimaBassaMb |
| +3 | ventiduesima |
|  | octaveBaselineM |
|  | octaveBaselineA |
| -3 | ventiduesimaBassaMb |

![Ottavation 1: numbers ordinals simple-ordinals](images/ottavation-1.svg)

 

| | |
|-|-|
| `'ordinals-b` |  |
| +1 | ottavaAlta |
| -1 | ottavaBassaVb |
| +2 | quindicesimaAlta |
| -2 | quindicesimaBassaMb |
| +3 | ventiduesimaAlta |
| -3 | ventiduesimaBassaMb |
| `'numbers-ba` |  |
| +1 | ottava |
| -1 | ottavaBassaBa |
| +2 | quindicesima |
| -2 | quindicesima |
|  | octaveBaselineB |
|  | octaveBaselineA |
| +3 | ventiduesima |
| -3 | ventiduesima |
|  | octaveBaselineB |
|  | octaveBaselineA |
| `'ordinals-ba` |  |
| +1 | ottavaAlta |
| -1 | ottavaBassaBa |
| +2 | quindicesimaAlta |
| -2 | quindicesima |
|  | octaveBaselineB |
|  | octaveBaselineA |
| +3 | ventiduesimaAlta |
| -3 | ventiduesima |
|  | octaveBaselineB |
|  | octaveBaselineA |

![Ottavation 2: ordinals-b numbers-ba ordinals-ba](images/ottavation-2.svg)

 

| | |
|-|-|
| `'ordinals-bassa` |  |
| +1 | ottavaAlta |
| -1 | ottavaBassa |
|  | octaveBassa |
| +2 | quindicesimaAlta |
| -2 | quindicesimaBassa |
|  | octaveBassa |
| +3 | ventiduesimaAlta |
| -3 | ventiduesimaBassa |
|  | octaveBassa |

![Ottavation 3: ordinals-bassa](images/ottavation-3.svg)

> According to the implementation notes of SMuFL Octaves,
> the suffixes "vb" and "mb" as in `'simple-ordinals` and `'ordinals-b`
> are corruptions of the more correct forms "va bassa" and "ma bassa"
> as in `'ordinals-bassa`.
> The recommended abbreviation for "8va bassa" is "8ba" as in
> `'numbers-ba` and `'ordinals-ba`.


## \\ekm-ottavation

```lilypond
\ekm-ottavation DEFINITION
```
Draw an ottavation text according to [DEFINITION](Definition-String) as markup.

| | |
|-|-|
| `8` | ottava |
| `8^va` | ottavaAlta |
| `8va` | ottavaBassa |
| `8ba` | ottavaBassaBa |
| `8vb` | ottavaBassaVb |
| `15` | quindicesima |
| `15^ma` | quindicesimaAlta |
| `15ma` | quindicesimaBassa |
| `15mb` | quindicesimaBassaMb |
| `22` | ventiduesima |
| `22^ma` | ventiduesimaAlta |
| `22ma` | ventiduesimaBassa |
| `22mb` | ventiduesimaBassaMb |
| `(` | octaveParensLeft |
| `)` | octaveParensRight |
| `bassa` | octaveBassa |
| `loco` | octaveLoco |
| `^a` | octaveSuperscriptA |
| `^b` | octaveSuperscriptB |
| `^m` | octaveSuperscriptM |
| `^v` | octaveSuperscriptV |
| `a` | octaveBaselineA |
| `b` | octaveBaselineB |
| `m` | octaveBaselineM |
| `v` | octaveBaselineV |
