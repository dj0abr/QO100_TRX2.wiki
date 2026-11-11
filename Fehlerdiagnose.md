| Symptom | Erste Prüfung |
| --- | --- |
| Stack startet nicht | Ausgabe von `start_all.sh` und Logs in `build/run/stack-…/` lesen. Prüfen, ob bereits ein anderer Prozess einen benötigten Port belegt. [Start und Logs](https://github.com/dj0abr/QO100_TRX2/blob/main/DEVELOPMENT.md#komplett-bauen-und-starten) |
| WebGUI verbunden, Pluto nicht bereit | Verbindungstyp, Pluto-IP und Erreichbarkeit prüfen. Bei Ethernet mit `iio_info -u ip:PLUTO-IP` testen. [Pluto über Ethernet](https://github.com/dj0abr/QO100_TRX2/blob/main/README.de.md#pluto-über-ethernet) |
| Mikrofon oder Browser-Audio fehlt | **Audio starten**, Berechtigungen, Geräteauswahl und bei Fernzugriff den Browser-Kontext prüfen. [Browser-Audio](https://github.com/dj0abr/QO100_TRX2/wiki/Einrichtung) |
| Virtuelle Audiogeräte fehlen | Mit `pactl info` den Audioserver prüfen. Audioadapter und Digitalprogramm müssen in derselben Benutzersitzung laufen. [Digital-Audio](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md) |
| Monitor bleibt leer | Monitorfrequenz, Decoderstart und bei FT8 die Systemuhr prüfen. Bei RX5 die Diagnoseansicht öffnen. [Monitoring](https://github.com/dj0abr/QO100_TRX2/wiki/Monitoring) |
| CPU-Last ist zu hoch | Lastschalter für RX2–RX5 und Decoder prüfen. Für FT8 und PSK gibt es eigene CPU-Budgets. [DSP-Lastschalter](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/dsp-threading.md#manuelle-lastschalter-in-backendconf) · [Decoder-CPU-Budgets](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/decoder-cpu.md) |

Mit `./start_all.sh --source synthetic` lässt sich der Stack ohne Pluto starten. [Tests ohne Hardware](https://github.com/dj0abr/QO100_TRX2/blob/main/DEVELOPMENT.md#ohne-hardware-testen)
