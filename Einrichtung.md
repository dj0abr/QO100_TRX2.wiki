## Pluto und Station

- Im **Setup** USB oder Netzwerk wählen. Bei Netzwerkbetrieb die Pluto-IP eintragen. [Pluto über Ethernet](https://github.com/dj0abr/QO100_TRX2/blob/main/README.de.md#pluto-über-ethernet)
- LNB-Referenz, RX-/TX-Frequenzkorrektur und TX-Dämpfung passend zur Station einstellen. Nach dem Speichern auf **Hardware bereit** warten. [Konfiguration](https://github.com/dj0abr/QO100_TRX2/blob/main/README.de.md#konfiguration)

## Browser-Audio und Zugriff

- **Audio starten** anklicken und den Mikrofonzugriff erlauben. Aufnahme- und Wiedergabegeräte unter **Setup → Audio** wählen. [Audio, PTT und Einstellungen](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/webbridge.md#audio-ptt-und-einstellungen)
- Für einen Browser auf einem zweiten Gerät die Anleitung zum sicheren Browser-Kontext und zur Heimnetz-Ausnahme beachten. [Audio von einem anderen Gerät](https://github.com/dj0abr/QO100_TRX2/blob/main/README.de.md#audio-von-einem-anderen-gerät-im-heimnetz)
- HTTP-Port, Listener und Reverse-Proxy sind in der Webbridge-Dokumentation beschrieben. [Webbridge und OPNsense](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/webbridge.md#opnsense-und-webseite)

## Gespeicherte Einstellungen

`config/backend.conf` enthält die Vorgaben. Das Backend überlagert sie beim Start mit den dauerhaft gespeicherten Werten aus `config/backend.settings`. [Speicherung und Übernahme](https://github.com/dj0abr/QO100_TRX2/blob/main/DEVELOPMENT.md#zentrale-dauerhaft-gespeicherte-settings)
