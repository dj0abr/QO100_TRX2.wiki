RX2/TX2 bildet ein eigenes Empfangs-/Sendepaar für externe Programme wie WSJT-X oder fldigi.

## Virtuelle Audiogeräte

Der Audioadapter benötigt PulseAudio oder PipeWire mit PulseAudio-Kompatibilität. Er und das Digitalprogramm verwenden die Audiositzung desselben Linux-Benutzers. [Start und Geräteauswahl](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md#start-und-geräteauswahl)

| Auswahl im Digitalprogramm | Gerät |
| --- | --- |
| Eingang (RX2) | `fromQO100` |
| Ausgang (TX2) | `toQO100` |

## Betrieb

- RX2 und TX2 im WebGUI abstimmen. Die Digital-Audio-Dokumentation beschreibt außerdem die Einstellungen in WSJT-X und fldigi. [Bedienung im WebGUI](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md#bedienung-im-webgui)
- Für Ein- und Ausgangspegel sowie den Signalweg siehe [Signalweg und Pegel](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md#signalweg-und-pegel).
- Die automatische Ruhefunktion pausiert die Digital-Audio-Verarbeitung bei fehlendem Bedarf. [Automatische Ruhefunktion](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md#automatische-ruhefunktion)
