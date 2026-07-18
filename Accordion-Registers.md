## \\ekm-accordion

```lilypond
\ekm-accordion NAME
```
Draw an accordion register symbol as markup.
Most of the symbols use precomposed glyphs.
The others are composed using accdnCombRH3RanksEmpty etc.

NAME has a prefix for the register style separated by a space.
`"d"` (discant) is the default and can be omitted.

> The module `(scm accreg)` is not required.


## \\ekmAccordion

```lilypond
\ekmAccordion NAME
```
Set an accordion register symbol as a standalone music event.
This is equivalent to `<> ^ \markup \ekm-accordion NAME`.

| NAME | |
|-|-|
| `"d …"` | Discant: |
| `"d 1"` | accdnRH3RanksBassoon |
| `"d 10"` | accdnRH3RanksClarinet |
| `"d 11"` | accdnRH3RanksBandoneon |
| `"d 1+0"` | accdnRH3RanksUpperTremolo8 |
| `"d 1+1"` |  |
| `"d 1-0"` | accdnRH3RanksLowerTremolo8 |
| `"d 1-1"` |  |
| `"d 20"` | accdnRH3RanksTwoChoirs |
| `"d 21"` | accdnRH3RanksTremoloLower8ve |
| `"d 2+0"` | accdnRH3RanksViolin |
| `"d 2+1"` | accdnRH3RanksAccordion |
| `"d 2-0"` |  |
| `"d 2-1"` |  |
| `"d 30"` | accdnRH3RanksAuthenticMusette |
| `"d 31"` | accdnRH3RanksDoubleTremoloLower8ve |
| `"d 100"` | accdnRH3RanksPiccolo |
| `"d 101"` | accdnRH3RanksOrgan |
| `"d 110"` | accdnRH3RanksOboe |
| `"d 111"` | accdnRH3RanksHarmonium |
| `"d 11+0"` |  |
| `"d 11+1"` |  |
| `"d 11-0"` |  |
| `"d 11-1"` |  |
| `"d 120"` | accdnRH3RanksTremoloUpper8ve |
| `"d 121"` | accdnRH3RanksMaster |
| `"d 12+0"` | accdnRH3RanksImitationMusette |
| `"d 12+1"` |  |
| `"d 12-0"` |  |
| `"d 12-1"` |  |
| `"d 130"` | accdnRH3RanksDoubleTremoloUpper8ve |
| `"d 131"` | accdnRH3RanksFullFactory |
| `"sb …"` | Standard bass: |
| `"sb Soprano"` | accdnRH4RanksSoprano |
| `"sb Alto"` | accdnRH4RanksAlto |
| `"sb Tenor"` | accdnRH4RanksTenor |
| `"sb Master"` | accdnRH4RanksMaster |
| `"sb Soft Bass"` | accdnRH4RanksSoftBass |
| `"sb Soft Tenor"` | accdnRH4RanksSoftTenor |
| `"sb Bass/Alto"` | accdnRH4RanksBassAlto |
| `"sb4 …"` | Standard bass, four reed: |
| `"sb4 Soprano"` | accdnRH4RanksSoprano |
| `"sb4 Alto"` | accdnRH4RanksAlto |
| `"sb4 Tenor"` |  |
| `"sb4 Master"` |  |
| `"sb4 Soft Bass"` |  |
| `"sb4 Bass/Alto"` | accdnRH4RanksBassAlto |
| `"sb4 Soft Bass/Alto"` |  |
| `"sb4 Soft Tenor"` | accdnRH4RanksSoftTenor |
| `"sb5 …"` | Standard bass, five reed: |
| `"sb5 Bass/Alto"` | accdnRH4RanksBassAlto |
| `"sb5 Soft Bass/Alto"` |  |
| `"sb5 Alto"` |  |
| `"sb5 Tenor"` |  |
| `"sb5 Master"` |  |
| `"sb5 Soft Bass"` |  |
| `"sb5 Soft Tenor"` | accdnRH4RanksSoftTenor |
| `"sb5 Soprano"` | accdnRH4RanksSoprano |
| `"sb5 Sopranos"` |  |
| `"sb5 Solo Bass"` |  |
| `"sb6 …"` | Standard bass, six reed: |
| `"sb6 Soprano"` | accdnRH4RanksSoprano |
| `"sb6 Alto"` |  |
| `"sb6 Soft Tenor"` | accdnRH4RanksSoftTenor |
| `"sb6 Master"` | accdnRH4RanksMaster |
| `"sb6 Alto/Soprano"` |  |
| `"sb6 Bass/Alto"` | accdnRH4RanksBassAlto |
| `"sb6 Soft Bass"` | accdnRH4RanksSoftBass |
| `"fb …"` | Free bass: |
| `"fb 10"` | accdnLH2Ranks8Round |
| `"fb 1"` | accdnLH2Ranks16Round |
| `"fb 11"` | accdnLH2Ranks8Plus16Round |
| `"fb Master"` | accdnLH2RanksMasterRound |
| `"fb Master 1"` | accdnLH2RanksMasterPlus16Round |
| `"fb Master 11"` | accdnLH2RanksFullMasterRound |
| `"sq …"` | Square: |
| `"sq 1"` | accdnLH3Ranks8Square |
| `"sq 100"` | accdnLH3Ranks2Square |
| `"sq 2"` | accdnLH3RanksDouble8Square |
| `"sq 101"` | accdnLH3Ranks2Plus8Square |
| `"sq 102"` | accdnLH3RanksTuttiSquare |
