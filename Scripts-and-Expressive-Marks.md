```lilypond
\ekmSmuflOn #'script
```
Draw SMuFL scripts for expressive marks
like articulations, ornamentations, performance indications,
fermatas, repeat signs, etc.


Script Music Functions
----------------------

### \\ekmScript

```lilypond
\ekmScript SCRIPT-NAME #'(EXTEXT-UP . EXTEXT-DOWN)
```
```lilypond
\ekmScript SCRIPT-NAME EXTEXT
```
Create a script from [EXTEXT](Extended-Text),
either a pair for up and down, or a single value for both directions.
If the latter is a list it must be enclosed in a list. \
Produces LilyPond output if `script` [switch](SMuFL-Switches) is off.

SCRIPT-NAME is the symbol of an existing script like
`accent`, `marcato`, `trill`, `turn`, `upbow`, `open`, `segno`, etc.
It determines the vertical positioning of the script.


### \\ekmScriptSmall

```lilypond
\ekmScriptSmall SCRIPT-NAME #'(EXTEXT-UP . EXTEXT-DOWN)
```
```lilypond
\ekmScriptSmall SCRIPT-NAME EXTEXT
```
Create a script with a 3 steps smaller font size. \
Produces LilyPond output if `script` [switch](SMuFL-Switches) is off.

 

| Articulations | |
|-|-|
| `\accent` | articAccentAbove |
|  | articAccentBelow |
| `\espressivo` | articSoftAccentAbove |
|  | articSoftAccentBelow |
| `\marcato` | articMarcatoAbove |
|  | articMarcatoBelow |
| `\tenuto` | articTenutoAbove |
|  | articTenutoBelow |
| `\portato` | articTenutoStaccatoAbove |
|  | articTenutoStaccatoBelow |
| `\staccato` | articStaccatoAbove |
|  | articStaccatoBelow |
| `\staccatissimo` | articStaccatissimoAbove |
|  | articStaccatissimoBelow |

![Scripts articulations: accent espressivo marcato tenuto portato staccato staccatissimo](images/scripts-articulations.svg)

 

| Ornamentations | |
|-|-|
| `\trill` | ornamentTrill |
| `\prall` | ornamentShortTrill |
| `\prallprall` | ornamentTremblement |
| `\mordent` | ornamentMordent |
| `\prallmordent` | ornamentPrecompTrillWithMordent |
| `\upprall` | ornamentBottomLeftConcaveStroke |
| | 2 × ornamentZigZagLineNoRightEnd |
| | ornamentZigZagLineWithRightEnd |
| `\downprall` | ornamentPrecompMordentUpperPrefix |
| `\upmordent` | ornamentPrecompSlideTrillBach |
| `\downmordent` | ornamentPrecompInvertedMordentUpperPrefix |
| `\prallup` | 3 × ornamentZigZagLineNoRightEnd |
| | ornamentRightVerticalStroke |
| `\pralldown` | ornamentPrecompTrillLowerSuffix |
| `\lineprall` | ornamentPrecompAppoggTrill |
| `\turn` | ornamentTurn |
| `\reverseturn` | ornamentTurnInverted |
| `\slashturn` | ornamentTurnSlash |
| `\haydnturn` | ornamentHaydn |

![Scripts ornamentations: trill prall prallprall mordent prallmordent upprall downprall upmordent downmordent prallup pralldown lineprall turn reverseturn slashturn haydnturn](images/scripts-ornamentations.svg)

 

| Performance indications | |
|-|-|
| `\upbow` | stringsUpBow |
|  | stringsUpBowTurned |
| `\downbow` | stringsDownBow |
|  | stringsDownBowTurned |
| `\flageolet` | stringsHarmonic |
| `\snappizzicato` | pluckedSnapPizzicatoAbove |
|  | pluckedSnapPizzicatoBelow |
| `\stopped` | pluckedLeftHandPizzicato |
| `\heel` | keyboardPedalHeel1 |
| `\varheel` | keyboardPedalHeel2 |
| `\heelcircle` | keyboardPedalHeel3 |
| `\toe` | keyboardPedalToe2 |
| `\vartoe` | keyboardPedalToe1 |

![Scripts performance: upbow downbow flageolet snappizzicato stopped heel varheel heelcircle toe vartoe](images/scripts-performance.svg)

 

| Toe-Heel substitutes | |
|-|-|
| `\rtoeheel` | keyboardPedalToe2 |
|  | keyboardPedalHeel2 |
| `\ltoeheel` | keyboardPedalToe1 |
|  | keyboardPedalHeel1 |
| `\rheeltoe` | keyboardPedalHeel2 |
|  | keyboardPedalToe2 |
| `\lheeltoe` | keyboardPedalHeel1 |
|  | keyboardPedalToe1 |
| `\tweak toe-heel-style #'standard …` | |
| `\rtoeheel` | keyboardPedalToeToHeel |
| `\rheeltoe` | keyboardPedalHeelToToe |

![Scripts toe heel substitutes: rtoeheel ltoeheel rheeltoe lheeltoe](images/scripts-toe-heel.svg)

 

| Fermatas and Repeat signs | |
|-|-|
| `\fermata` | fermataAbove |
|  | fermataBelow |
| `\shortfermata` | fermataShortAbove |
|  | fermataShortBelow |
| `\longfermata` | fermataLongAbove |
|  | fermataLongBelow |
| `\veryshortfermata` | fermataVeryShortAbove |
|  | fermataVeryShortBelow |
| `\verylongfermata` | fermataVeryLongAbove |
|  | fermataVeryLongBelow |
| `\henzeshortfermata` | fermataShortHenzeAbove |
|  | fermataShortHenzeBelow |
| `\henzelongfermata` | fermataLongHenzeAbove |
|  | fermataLongHenzeBelow |
| `\segno` | segno |
| `\coda` | coda |
| `\varcoda` | codaSquare |

![Scripts fermatas repeat: fermata shortfermata longfermata veryshortfermata verylongfermata henzeshortfermata henzelongfermata segno coda varcoda](images/scripts-fermatas-repeat.svg)

 


### Examples

```lilypond
marcatoTenuto =
  \ekmScript #'marcato #'(#xE4BC . #xE4BD)

stringsChangeBowDirection =
  \ekmScript #'downbow #'((#xE626 1))

\relative c'' {
  \ekmSmuflOn #'script

  c4 ^ \marcatoTenuto
  a4 _ \marcatoTenuto

  c4 ^ \ekmScript #'turn ##xE56A

  c4 ^ \ekmScript #'upbow ##xE61C

  c4 ^ \stringsChangeBowDirection

  % use Ekmelos glyphs
  c4 ^ \open
  c4 ^ \halfopen
  c4 ^ #(make-articulation 'halfopenvertical)
}
```
![Scripts examples](images/scripts-example.svg)

 


Expressive Mark Markup
----------------------

### \\ekm-fermata

```lilypond
\ekm-fermata STYLE
```
Draw a fermata as markup.

Used property:
- `direction`

| STYLE | |
|-|-|
| `'default` | fermataAbove |
|  | fermataBelow |
| `'short` | fermataShortAbove |
|  | fermataShortBelow |
| `'long` | fermataLongAbove |
|  | fermataLongBelow |
| `'veryshort` | fermataVeryShortAbove |
|  | fermataVeryShortBelow |
| `'verylong` | fermataVeryLongAbove |
|  | fermataVeryLongBelow |
| `'henzeshort` | fermataShortHenzeAbove |
|  | fermataShortHenzeBelow |
| `'henzelong` | fermataLongHenzeAbove |
|  | fermataLongHenzeBelow |


### \\ekm-eyeglasses

```lilypond
\ekm-eyeglasses DIRECTION
```
Draw eyeglasses as markup.

| DIRECTION | |
|-|-|
| any value | miscEyeglasses |

DIRECTION can be used by fonts that provide differently oriented eyeglasses,
e.g. [Ekmelos](https://github.com/tr-igem/ekmelos).
