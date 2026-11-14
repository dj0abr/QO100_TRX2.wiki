[English](https://github.com/dj0abr/QO100_TRX2/wiki/PTT) · Deutsch

## PTT

Die **PTT-Taste im WebGUI** gibt das Sendesignal für Sprechfunk über TX1 frei.
**Digitalbetrieb (TX2)** verwendet die Sendesteuerung der eingebauten DigiModes
oder erkennt das Sendesignal eines externen Programms am Audio auf `toQO100`.
[Digital-Audio einrichten](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md)

### Hardware-PTT mit Shelly

Ein **Shelly 1 Gen3 (S1G3)** kann die PTT von Upconverter und Endstufe automatisch
schalten. Bei einer PTT, die durch Verbindung mit Masse auslöst, kommt der
potentialfreie Schließerkontakt des Shelly zwischen PTT-Leitung und GND.

1. Den Shelly ins Netzwerk aufnehmen. Das Backend muss ihn über HTTP erreichen können.
2. Im WebGUI **Setup → Hardware-PTT** öffnen, unter **Shelly IPv4-Adresse**
   die Adresse eintragen (z. B. `192.168.10.41`) und **Änderungen speichern**.
   Das Backend schaltet Relais 0 über die lokale Shelly-Schnittstelle `Switch.Set`.

Bei **TX1** und den eingebauten Modi RTTY, SSTV und Waterfall-Text gibt das
Backend das Sendesignal 250 ms nach der Relaisbestätigung frei. Das eingebaute
**FT4/FT8** gibt das Sendesignal sofort frei und schaltet den Shelly parallel.
Schaltet das Relais zu spät, kann der Beginn der Aussendung fehlen. Externe
TX2-Programme senden nach der Relaisbestätigung ohne zusätzlichen Vorlauf.
Das Relais bleibt angezogen, solange TX1 oder TX2 sendet, und fällt nach dem
Ende der letzten Sendung ab.

Ein leeres Feld **Shelly IPv4-Adresse** deaktiviert die automatische
Hardware-PTT. In dieser Betriebsart wird die PTT der Sendehardware extern
oder manuell bedient.
