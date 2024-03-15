# Weitere Hinweise zur SID-Karte 
1.) Die SID-Karte ist adreßkompatibel zur SID-Karte von CSORY (Ungarn). Die Kompatibilität bezieht sich dabei auf das Spiel "Overload S&S". Dort wurde für den SID der Bereich von $fe80-$fe9f verwendet. Bei dieser SID-Karte läßt sich der SID zusätzlich in diesem Bereich adressieren. Es ist jedoch nicht ausgeschlossen, daß die Ungarn die Adresse noch mal ändern bzw. gleich die von mir vorgegebene verwenden. Der Adreßbereich von $fe80-$fe9f sollte in deutschen Produktionen nach Möglichkeit nicht verwendet werden. Für eine spätere Stereo-SID-Karte wird dieser Bereich dann wahrscheinlich für den zweiten SID benutzt. 

2.) Programmierbarkeit: Auf der SID-Karte wurde für die Adreẞdecodierung ein GAL eingesetzt. Da dieses nach der Programmierung mit einem speziellen Brenner auch wieder löschbar ist, kann nahezu jede Adreẞkonfiguration für den SID eingestellt werden. Sollten die Ungarn ihre Adresse für den SID noch ändern, so braucht nur der GAL (von mir) programmiert werden. Im Programmiermodus hat der GAL eine andere Pin-Belegung als der Adreẞdecoder. Da die Security-Cell gebrannt ist, ist ein Auslesen der logischen Gleichungen nicht möglich! 

3.) Der Analog-Port ist nicht 100% kompatibel zum C64. Das liegt daran, daß der SID beim Plus/4 eine andere Taktfrequenz hat. Probleme gibt es deshalb mit Proportionalmäusen, die die relative Position in den Analogregistern mit Werten von 0-63 angeben. Der Wert 63 wird bei der SID-Karte nicht erreicht. Deshalb sind spezielle Plus/4-Maus-Treiber nötig, die dies wieder ausgleichen.

Seit 18.05.93 werden jedoch auf den SID-Karten andere Kondensatoren für den Analog-Port verwendet. Damit kann man nun mit einem Adapter, der bei Hannes, Hans Lux, Neuer Weg 8, 39175 Königsborn erhältlich ist, auch PC-Analog-Joystics anschließen. Mit der Proportionalmaus erhält man Werte zwischen 38 und 148. Indem man den Wert 38 subtrahiert, kommt man auf relative Positionen von 0-110, die dann recht einfach weiterverwendet können. Dabei wird dieser Wert üblicherweise durch 2 geteilt um Streuungen auszugleichen. 
SID-Karten, die noch die alten Kondensatoren haben (vor dem 18.05 ausgeliefert) werden von mir kostenlos umgebaut.

4.) Der Audio-Eingang darf maximal mit Spannungen bis 1Vss belegt werden. Ansonsten droht die Zerstörung des SID. Eine Schutzschaltung ist auf der Karte (wie auch beim C64) nicht vorhanden.

5.) Der Joy-Port ist relativ unempfindlich gegenüber elektrostatischen Aufladungen. Man kann deshalb auch den Joy bei laufendem Rechner in die Buchse stecken ohne daß etwas zerstört wird.

6.) Bei weiteren Fragen wendet man sich am besten an mich: Solder of Synergy, Christian Schäffner, Bauernreihe 50, 38822 Emersleben. 

18.05.93