[English](https://github.com/dj0abr/QO100_TRX2/wiki/Waterfall-Text) · Deutsch

# Waterfall-Text über TX2

Waterfall-Text zeichnet kurze Meldungen in den Wasserfall der Gegenstation.
TX2 sendet dazu mehrere Audiotöne gleichzeitig. Ein normaler Wasserfall
zeigt die Schrift direkt an. Der Modus verwendet ausschließlich TX2.

## Text eingeben und senden

1. Oberhalb der Zoom-Kachel **DigiModes → Waterfall-Text** wählen.
2. Bis zu 24 Zeichen eingeben. Verfügbar sind Buchstaben A–Z, Ziffern,
   Leerzeichen und die Zeichen `/-.?+_`. Kleinbuchstaben erscheinen als
   Großbuchstaben. Ein Beispiel ist `CQ_DJ0ABR`.
3. Unter **TX2 (MHz)** die gewünschte Sendefrequenz einstellen.
4. Mit **Rasterzeile** einstellen, wie lange jeder Rasterschritt gesendet
   wird. Der Regler reicht von **100 bis 400 ms** in 20-ms-Schritten.
   Standard sind **160 ms**. Höhere Werte strecken die Schrift in
   Scrollrichtung und verlängern die Sendung. Die Vorschau und die
   Daueranzeige aktualisieren sich direkt.
5. **TX-Pegel** einstellen und **Senden** wählen. **Stopp** bricht die
   Sendung ab. Ist TX2 durch einen anderen DigiMode oder einen externen
   Audiostream belegt, meldet die WebGUI den Kanal als belegt.

Text, Rasterdauer und TX-Pegel werden im Browser gespeichert. Die
TX2-Frequenz stammt aus den Backend-Einstellungen.

## Schrift im Wasserfall lesen

Die Zeichen liegen seitlich untereinander. Jedes Zeichen hat neun Pixel
über die Frequenzachse und sieben in Scrollrichtung. Die Audiotöne liegen
im Bereich von etwa **500 bis 2.500 Hz** oberhalb der USB-Trägerfrequenz.
In einem nach unten scrollenden Wasserfall steht das zuerst gesendete
Zeichen nach der Sendung unten. Dreht man das Bild im Uhrzeigersinn,
liest sich der Text von links nach rechts.

Bei 160 ms pro Rasterschritt dauert `DJ0ABR` rund **7,5 Sekunden**.
