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
3. Für externes FT4 oder FT8 (z. B. WSJT-X) unter **Externe TX2-Betriebsart**
   **FT4/FT8** wählen und speichern. Für andere externe DigiModes **Andere Modi**
   wählen. Die WebGUI kennt den Modus ihrer eingebauten DigiModes automatisch.

Bei **TX1**, RTTY, SSTV, Waterfall-Text und anderen DigiModes gibt das Backend
das Sendesignal 250 ms nach der Relaisbestätigung frei. Bei **FT4/FT8** entfällt
der zusätzliche Vorlauf. Die Netzwerk- und Relaislaufzeit fällt weiterhin an.
Das Relais bleibt angezogen, solange TX1 oder TX2 sendet, und fällt nach dem
Ende der letzten Sendung ab.

Ein leeres Feld **Shelly IPv4-Adresse** deaktiviert die automatische
Hardware-PTT. In dieser Betriebsart wird die PTT der Sendehardware extern
oder manuell bedient.
