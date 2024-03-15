# SID-CHIP

|C64 Register|C64 Hex|Plus/4 Register|Plus/4  Hex| Nr. | Kommentar |
|------------|-------|---------------|-----------|-----|-----------|
|54272|$D400|64832|$FD40| 0| Stimme 1: Tonhöhe low |
|54273|$D401|64833|$FD41| 1| Tonhöhe high |
|54274|$D402|64834|$FD42| 2| Tastverhältnis low |
|54275|$D403|64835|$FD43| 3| Tastverhältnis high, Tastverhältnis n. bei Rechteck! |
|54276|$D404|64836|$FD44| 4| Wellenform, 17/$11=Dreieck, 33/$21=Sägezahn, 65/$41=Rechteck, 129/$81=Rauschen |
|54277|$D405|64837|$FD45| 5| Bit 0-3: Abschwellen (0=hart), 4-7: Anschlag (0=hart) |
|54278|$D406|64838|$FD46| 6| Bit 0-3: Ausklingen (0=schnell), 4-7: Halten (0=stumm) |
|54279|$D407|64839|$FD47| 7| Stimme 2: Tonhöhe low |
|54280|$D408|64840|$FD48| 8| Tonhöhe high |
|54281|$D409|64841|$FD49| 9| Tastverhältnis low (siehe S1) |
|54282|$D40A|64842|$FD4A|10| Tastverhältnis high (siehe S1) |
|54283|$D40B|64843|$FD4B|11| Wellenform (siehe S1) |
|54284|$D40C|64844|$FD4C|12| Bit 0-3: Abschwellen, 4-7: Anschlag |
|54285|$D40D|64845|$FD4D|13| Bit 0-3: Ausklingen, 4-7: Halten |
|54286|$D40E|64846|$FD4E|14| Stimme 3: Tonhöhe low |
|54287|$D40F|64847|$FD4F|15| Tonhöhe high |
|54288|$D410|64848|$FD50|16| Tastverhältnis low (siehe S1) |
|54289|$D411|64849|$FD51|17| Tastverhältnis high (siehe S1) |
|54290|$D412|64850|$FD52|18| Wellenform (siehe S1) |
|54291|$D413|64851|$FD53|19| Bit 0-3: Abschwellen, 4-7: Anschlag |
|54292|$D414|64852|$FD54|20| Bit 0-3: Ausklingen, 4-7: Halten |
|54293|$D415|64853|$FD55|21| Grenzfrequenzfilter low |
|54294|$D416|64854|$FD56|22| Grenzfrequenzfilter high |
|54295|$D417|64855|$FD57|23| Bit 0: Filter 1 ein, Bit 1: Filter 2 ein, Bit 2: Filter 3 ein, Bit 3: externes Filter ein, Bit 4-7: Resonanz (0=keine) |
|54296|$D418|64856|$FD58|24| Bit 0-3: Lautstärke, Bit 4-7: Filtermodus, Bit 4: Tiefpaß, 5: Bandpaß, 6: Hochpaß, 7: Stimme 3 aus |
|54297|$D419|64857|$FD59|25| Analogeingang X |
|54298|$D41A|64858|$FD5A|26| Analogeingang Y |
|54299|$D41B|64859|$FD5B|27| Momentanwert Oszillator 3 |
|54300|$D41C|64860|$FD5C|28| Momentanwert Hüllkurve 3 |

Die Register 0 bis 24 lassen sich nur beschreiben, Register 25 bis 28 nur lesen!