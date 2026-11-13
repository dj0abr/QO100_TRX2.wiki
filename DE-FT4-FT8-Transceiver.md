[English](https://github.com/dj0abr/QO100_TRX2/wiki/FT4-FT8-Transceiver) · Deutsch

# FT4/8-Transceiver

Die WebGUI empfängt FT4 und FT8 auf **RX2** und sendet über **TX2**. Der separate FT8-Monitor auf RX3 läuft parallel und ist unter **Monitor → FT8** erreichbar.

## Empfang und Abstimmung

1. Über der Zoom-Kachel **DigiModes → FT4/8** wählen. In der Kachel unter **Betriebsart** FT4 oder FT8 einstellen. Die Auswahl gilt für Empfang und Sendung.
2. Ein Klick auf die Anzeige **RX2 · TX2** stellt RX2 auf **10 489 540 000 Hz** und TX2 auf **2 400 040 000 Hz**. Die Decoderzeilen folgen der eingestellten RX2-Frequenz.
3. Der Wasserfall rechts zeigt das Empfangsfenster von **0 bis 4 kHz** relativ zum eingestellten USB-Träger. Jede Decoderzeile enthält den UTC-Slot, den Signal-Rausch-Abstand in dB, den Zeitversatz in Sekunden, die Audiofrequenz in Hz und die Nachricht.

Die UTC-Uhr und der Balken neben der Frequenzanzeige zeigen die Position im laufenden Slot. Ein FT4-Slot dauert **7,5 Sekunden**, ein FT8-Slot **15 Sekunden**. Die Systemuhr des Rechners, auf dem Webbridge und Decoder laufen, muss synchronisiert sein.

## Einmal senden

1. Eine Standardnachricht oder einen Freitext mit höchstens **13 Zeichen einschließlich Leerzeichen** in **TX-Nachricht** eingeben, zum Beispiel `TEST DJ0ABR`.
2. **Audio (Hz)** setzt den Abstand des tiefsten Sendetons vom eingestellten USB-Träger. Mit **TX-Pegel (%)** den Pegel und mit **UTC-Slot** die Folge der Sendeslots wählen.
3. **Einmal senden** plant eine Aussendung. Die Statuszeile zeigt den geplanten UTC-Slot. **Abbrechen** stoppt eine geplante oder laufende Sendung. Zum Senden sind Bedienerrechte erforderlich.

## Ein QSO führen

Eigenes Standardrufzeichen und einen vier- oder sechsstelligen QTH-Locator eintragen und **Auto-QSO** aktivieren.

- Auf eine aktuelle **CQ-Zeile** klicken. Die WebGUI ruft die Station im passenden Gegenslot mit dem eigenen Locator. Auf ihren Rapport antwortet sie mit einem bestätigten Rapport (`R±nn`), auf `RRR` oder `RR73` mit `73`.
- Auch aktuelle Zeilen aus einem fremden QSO sind anklickbar. Die WebGUI ruft die sendende Station, bei `C8K DK2DB 73` also **DK2DB**.
- Für einen eigenen Anruf **CQ vorbereiten** und danach **Einmal senden** wählen. Ein Klick auf eine aktuelle, an das eigene Rufzeichen adressierte Antwort mit Locator oder Rapport startet die Automatik. Nach einer Antwort mit Locator sendet sie einen Rapport, auf einen bestätigten Rapport folgt `RR73`. Ein abschließendes `73` der Gegenstation beendet das QSO.

Bei ausgeschaltetem **Auto-QSO** bereitet ein Klick die Antwort zum manuellen Senden vor. **Abbrechen** stoppt die Automatik auch während der Wartezeit. **QSO beenden** verwirft den Entwurf im manuellen Betrieb. Bleibt eine passende Antwort über vier Slots aus, endet sie von selbst.

## Die Ansicht wechseln

Beim Wechsel zu **Zoom**, **Monitor** oder **Multimedia-Bake** bleibt FT4/8 ausgewählt und arbeitet im Hintergrund weiter. **Anzeigen** öffnet die FT4/8-Kachel wieder. **Aus** beendet den DigiMode einschließlich der Automatik und einer laufenden oder geplanten Sendung. Ein Wechsel zu **SSTV** oder **RTTY** beendet die FT4/8-Automatik und bricht eine laufende oder geplante Sendung sofort ab.

[Technische Details zu Decoder, Konfiguration und UTC-Timing](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/ft8-decoder.md)
