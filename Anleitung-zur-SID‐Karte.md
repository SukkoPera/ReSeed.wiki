> NOTE: This document is a transcription of the [original SIDCard documentation](https://plus4world.powweb.com/images/hardware/sidcard_manual.pdf), written in the German language.  The program listing for the music player is updated to present the version distributed with the [Synergy SIDCard Software](https://plus4world.powweb.com/software/Synergy_Sidcard_Software) as it contains several bug fixes.

# Anleitung zur SID-Karte

## Anschluß an Expansionsport
Schalten Sie Ihren Computer aus. Stecken Sie dann die SID-Karte in den Expansionsport Ihres Computers. Schieben Sie den Schalter in die rechte Stellung. Dadurch werden die Töne des SID über den Computer ausgegeben. Schalten Sie nun den Computer ein.

## Einstellen der Lautstärke
Die Lautstärke können Sie mit einem kleinen Schraubenzieher am Regler auf der SID-Card einstellen. In der Regel ist das nur einmal nötig, es sei denn. Sie schließen einen Kopfhörer an. 

## Anschluß eines Kopfhöres oder einer HiFi-Anlage
An der links liegenden 3,5mm-Klinkenbuchse können Sie direkt einen Kopfhörer oder Ihre Stereo-Anlage anschließen. Dazu muß jedoch der Schalter in die linke Position geschoben werden, womit auch die Ausgabe über den Computer unterbrochen wird.

## Nutzung der SID-Karte (Sound)
Zur leichteren Nutzung der SID-Karte liegt dieser Anleitung eine Tabelle mit ausführlicher Beschreibung der Register des SID-Chip bei.

Die Nutzung der SID-Karte in Demos und Spielen für tolle Sounds gestaltet sich besonders einfach. Die meisten Sounds auf dem Plus/4 sind direkt vom C64 übernommen. Dabei werden von der Routine die Daten sogar noch in den Originalbereich des SID beim C64 ($d400-$d41f) geschrieben. Spezielle Konverter lesen diese Daten aus diesem Bereich wieder aus und bearbeiten sie mit großem Aufwand so, daß sie vom TED genutzt werden können. Mit der SID-Karte hat man es jedoch leichter: Man verlängert die Interruptroutine um ein kleines Kopierprogramm, das die Daten von $d400-$d418 nach $fd40 kopiert. Auf der Diskette befindet sich dazu eine fertige Routine, die im folgenden beschrieben wird. Dabei wird ausgegangen, daß sich das Original-C64-Programm ab $1000 befindet, was bei sehr vielen der Fall ist. Auf der Disk befinden sich jede Menge Sounds zur Weiterverwendung. Ein User mit Maschinensprachkenntnis wird sicher gleich die Möglichkeiten der folgenden Routine sehen und sie für sich nutzen und ändern können. Es gibt aber einen kleinen Haken: Manche Player schreiben mehrmals während des Ablaufs in ein Register. Die Kopierroutine kopiert aber nur den letzten Wert in den SID. Abhilfe schafft der sog. Direktkonverter. Näheres dazu können Sie in der "SIGNALS III" (PD) nachlesen. Nun aber zur Bedienung: Laden Sie zuerst den "PLAYER" (nach $3000) vom Monitor aus. Dann das Musikstück, das Sie hören wollen, ebenfalls vom Monitor. Gehen Sie ins BASIC und Starten mit SYS12288. Abschalten können Sie die Musik mit SYS12400. Außerdem ist eine Nutzung auch unter BASIC möglich, wenn der Beginn des BASIC-Programms hinter das Ende der Player-Routine gesetzt wird. Das kann ein Lader erledigen, der im programmierten Direktmodus zunächst das Basicende hochsetzt, dann die Musik und das BASIC-Programm lädt und startet. Nun zur Beschreibung der Routine:

### START DER MUSIK
```assembly
. 3000 a9 00     lda #$00     ; (1) select subtune from music data.
. 3002 78        sei          ; disable interrupts
. 3003 8d 3f ff  sta $ff3f    ; disable ROM (show RAM under ROM)
. 3006 20 00 10  jsr $1000    ; execute music 'init' routine
. 3009 a9 18     lda #$18     ; initialize address of user interrupt routine
. 300b a0 30     ldy #$30     ; ...
. 300d 8d 14 03  sta $0314    ; ...
. 3010 8c 15 03  sty $0315    ; ...
. 3013 8d 3e ff  sta $ff3e    ; enable ROM (hide RAM under ROM)
. 3016 58        cli          ; enable interrupts
. 3017 60        rts          ; return
```

### INTERRUPT-ROUTINE
```assembly
. 3018 ad 09 ff  lda $ff09    ; initialize interrupt bit
. 301b 8d 09 ff  sta $ff09    ; ...
. 301e 8d 3f ff  sta $ff3f    ; disable ROM (show RAM under ROM)
. 3021 20 03 10  jsr $1003    ; execute music 'play' routine
. 3024 a0 18     ldy #$18     ; copy SID registers to cartridge I/O memory
. 3026 b9 00 d4  lda $d400,y  ; ...
. 3029 99 40 fd  sta $fd40,y  ; ...
. 302c 88        dey          ; ...
. 302d 10 f7     bpl $3026    ; ...
. 302f 8d 3e ff  sta $ff3e    ; enable ROM (hide RAM under ROM)
. 3032 20 bf cf  jsr $cfbf    ; Datasette, Uhr, R/S-Abfrage!
. 3035 20 cd ce  jsr $cecd    ; TED-Sound bearbeiten
. 3038 20 11 db  jsr $db11    ; Tastaturabfrage
. 303b 4c be fc  jmp $fcbe    ; (2) finish interrupt
```

### MUSIK BEENDEN
```assembly
. 3070 78        sei          ; disable interrupts
. 3071 a9 0e     lda #$0e     ; restore address of default interrupt routine
. 3073 a0 ce     ldy #$ce     ; ...
. 3075 8d 14 03  sta $0314    ; ...
. 3078 8c 15 03  sty $0315    ; ...
. 307b 58        cli          ; enable interrupts
. 307c a0 18     ldy #$18     ; reset (zero) cartridge I/O memory
. 307e a9 00     lda #$00     ; ...
. 3080 99 40 fd  sta $fd40,y  ; ...
. 3083 88        dey          ; ...
. 3084 10 fa     bpl $3080    ; ...
. 3086 60        rts          ; return
```

(1) Bei der Initialisierung meist 0. In Spielen, in denen mehrere Musiken mit derselben Routine abgespielt werden, wird dort die Nummer des Sounds gesetzt, z. B. bei "7 JINGLES" Deluxe Driver 4.4

(2) Interrupt ohne Modulsprung beenden, da einige Sounds die vom Modulinterrupt benutzte Adresse $fb benutzen und es so zum Absturz käme. 

## Nutzung der SID-Karte (Joy-Port)
Auf der SID-Karte befindet sich ein komplett beschalteter C64-Joy-Port. Die Analogeingänge werden über die entsprechenden Register des SID-Chip abgefragt. Benutzen dazu die Übersicht zu den SID-Registern. Die Digital-Eingänge des Joy-Ports werden über folgende Adresse abgefragt: $fd80. Dabei haben die Bits folgende Bedeutung bei einem normalen Joystic: 0-4 = Oben, Unten, Links, Rechts, Feuer. Der Joyport kann bei Spielen auch für einen dritten Spieler benutzt werden (sofern programmiert). Außerdem besteht die Möglichkeit dort mit einem entsprechenden Treiber eine Proportionalmaus (z. B. Scanntronic) anzuschließen.

Copyright der Anleitung und für die SID-Karte bei Christian Schäffner, Bauernreihe 50, 38822 Emersleben!

(C) 9/1992 Christian Schäffner. Änderungen vorbehalten!