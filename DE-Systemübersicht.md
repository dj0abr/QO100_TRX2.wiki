[English](https://github.com/dj0abr/QO100_TRX2/wiki/System-Overview) · Deutsch

## Systemübersicht

![Blockschaltbild des QO100 Multichannel Web Transceivers](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/blockschaltbild.png)

Ein einzelner Pluto versorgt fünf parallel arbeitende Empfangskanäle und zwei Sendezweige.
**RX1/TX1** dienen dem SSB-Sprechfunk im Browser. **RX2/TX2** stehen für die integrierten DigiModes zur Verfügung und können über virtuelle Audiogeräte auch externe Programme wie WSJT-X oder fldigi anbinden.
**RX3** überwacht FT8 und **RX4** die PSK-Bake auf festen, im Setup einstellbaren Frequenzen; beide Decoder laufen unabhängig vom normalen Funkbetrieb und liefern ihre Texte an das WebGUI.
**RX5** empfängt zusätzlich die Multimedia-Bake und stellt DX-Cluster, CW-Skimmer und Bulletins im WebGUI bereit.
Die beiden Sendezweige werden zu einem gemeinsamen IQ-Signal für den Pluto zusammengeführt.

Das Backend verteilt die DSP-Arbeit standardmäßig auf drei RX-Worker (RX1, RX2/RX3, RX4/RX5) und einen TX-Worker. Der Hauptthread übernimmt die gemeinsame FFT und die Kommunikation; Linux verteilt diese Arbeit auf die vier Kerne eines Raspberry Pi.

Für Lastmessungen lassen sich RX2–RX5 sowie FT8-/PSK-/MM-Decoder einzeln in
[`config/backend.conf`](https://github.com/dj0abr/QO100_TRX2/blob/main/config/backend.conf) abschalten. Nach Änderungen den
kompletten Stack neu starten; Beispiele stehen in [DSP-Threading](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/dsp-threading.md).
