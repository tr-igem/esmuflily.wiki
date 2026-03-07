```
\ekmSmuflOn #'script
```
Draw SMuFL scripts for expressive marks
like articulations, ornamentations, performance indications,
fermatas, repeat signs, etc.

----

```
\ekmScript SCRIPT-NAME #'(EXTEXT-UP . EXTEXT-DOWN)
```
```
\ekmScript SCRIPT-NAME EXTEXT
```
Create a script from [EXTEXT](Extended-Text),
either a pair for up and down, or a single value for both directions.
If the latter is a list it must be enclosed in a list. \
Produces LilyPond output if `script` [switch](SMuFL-Switches) is off.

SCRIPT-NAME is the symbol of an existing script like
`accent`, `marcato`, `trill`, `turn`, `upbow`, `open`, `segno`, etc.
It determines the vertical positioning of the script.

----

```
\ekmScriptSmall SCRIPT-NAME #'(EXTEXT-UP . EXTEXT-DOWN)
```
```
\ekmScriptSmall SCRIPT-NAME EXTEXT
```
Create a script with a 3 steps smaller font size. \
Produces LilyPond output if `script` [switch](SMuFL-Switches) is off.
