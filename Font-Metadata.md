Font Metadata
=============

Esmuflily can use font-specific metadata provided
by a [SMuFL](http://www.smufl.org/) compliant
[JSON](https://www.json.org/json-en.html) file or by a cache file.
If the latter doesn't exist, the JSON file is read
and a cache file is created to be used subsequently.

> In the JSON file, glyphs must be given with their canonical glyph name,
> not with the Unicode code point.

A cache file is a Scheme file with the metadata of interest for Esmuflily
extracted from a JSON file,
and additional data for font-specific [musical symbols](Musical-Symbols).


Locations
---------

### JSON file

See also SMuFL 3.11. "Font-specific metadata locations".

- MD_LOCATION/MD_NAME

- MD_LOCATION

  1.  PRIVATE_LOCATION
  2.  USER_LOCATION/SMuFL/Fonts/FONT
  3.  SYSTEM_LOCATION/SMuFL/Fonts/FONT

- PRIVATE_LOCATION \
  Can be specified either with the variable preceding the include file
  ```
  ekmMetadata = PRIVATE_LOCATION
  ```
  or with the command line option
  (produces a warning "no such internal option" which can be ignored)
  ```
  -dekmmetadata=PRIVATE_LOCATION
  ```

  A trailing `%` in PRIVATE_LOCATION
  forces creating a cache file even if it already exists.

- USER_LOCATION

  - Linux:    `$XDG_DATA_HOME`
  - Windows:  `%LOCALAPPDATA%`
  - macOS:    `~/Library/Application Support`

- SYSTEM_LOCATION

  - Linux:    `$XDG_DATA_DIRS`
  - Windows:  `%CommonProgramFiles%`, `%CommonProgramFiles(x86)%`
  - macOS:    `/Library/Application Support`

- MD_NAME

  1.  "FNAME_metadata.json"
  2.  "FNAME.json"
  3.  "metadata.json"

- FONT \
  Font name in normal spelling, eg. "Bravura"

- FNAME \
  Font name in all lowercase, eg. "bravura"


### Cache file

- EKMD_LOCATION/EKMD_NAME

- EKMD_LOCATION

  1.  LilyPond include directory, usually the location of "esmufl.ily"
  2.  PRIVATE_LOCATION
  3.  USER_LOCATION/SMuFL/Fonts/FONT
  4.  SYSTEM_LOCATION/SMuFL/Fonts/FONT

- EKMD_NAME

  - "ekmd-FNAME.scm":     Cache file for the font FNAME.
  - "ekmd-template.scm":  Template cache file for new fonts.
  - "types-FNAME.scm":    Types table for the font FNAME.
  - "types-template.scm": Template types table for new fonts.
