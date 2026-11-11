[English](https://github.com/dj0abr/QO100_TRX2/wiki/PTT) · Deutsch

## PTT

Die **PTT-Taste im WebGUI** ist eine Software-PTT für den Sprechfunk (TX1).
Sie gibt das Sendesignal im Pluto frei.

Die Sendeendstufe (meist Upconverter+PA) hat eine PTT Leitung.
Diese wird derzeit nicht von der Software geschaltet. Daher muss sie manuell
gezogen werden, indem man die PTT Leitung mit Masse (GND) verbindet. Diese
Verbindung kann dauerhaft bestehen bleiben, da der Pluto nur dann ein
Sendesignal ausgibt wenn die Software-PTT gedrückt ist.

**Digitalbetrieb (TX2)** läuft unabhängig von der PTT-Taste im WebGUI.
TX2 kann senden, sobald ein Digitalprogramm Audio an `toQO100` ausgibt.
[Digital-Audio einrichten](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md)

Für eine spätere Version ist die automatische Steuerung der Hardware-PTT
über ein Shelly-Relais in Arbeit. Weitere Informationen folgen, sobald die
Funktion fertig ist.
