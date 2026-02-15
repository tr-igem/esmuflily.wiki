Some commands with a corresponding LilyPond command
are simpler implemented, e.g. they ignore properties,
while some other commands provide additional features.

Most of the commands, in particular, all markup commands
always produce SMuFL output, independent of any [SMuFL switches](SMuFL-Switches).
Other commands behave differently when the corresponding switch
is turned off:

- Ly:  Produces normal LilyPond output.
- Err: Causes an error or produces useless output.

Some commands and properties accept a [special value](Special-Values):

- EXTEXT: A code point, a list of code points, or markup.
- DEFINITION: A string of tokens.
- ORIENTATION: Sum of axis and direction.

All commands have the prefix `ekm` or `ekm-`.
