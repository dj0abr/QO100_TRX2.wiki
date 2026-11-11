[English](https://github.com/dj0abr/QO100_TRX2/wiki/PTT) · Deutsch

## PTT

Die **PTT-Taste im WebGUI** ist eine Software-PTT für den Sprechfunk (TX1).
Sie gibt das Sendesignal im Pluto frei. Die externe Sendehardware hat eine
eigene PTT und muss von Hand auf Senden geschaltet werden. Stelle dazu zum
Beispiel den Upconverter mit PA auf Senden. Für den Sprechfunk kann die
Hardware in Sendestellung bleiben. Ohne aktive Software-PTT gibt TX1
kein Sendesignal aus.

**Digitalbetrieb (TX2)** läuft unabhängig von der PTT-Taste im WebGUI.
TX2 kann senden, sobald ein Digitalprogramm Audio an `toQO100` ausgibt.
[Digital-Audio einrichten](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md)

Für eine spätere Version ist die automatische Steuerung der Hardware-PTT
über ein Shelly-Relais in Arbeit. Weitere Informationen folgen, sobald die
Funktion fertig ist.
