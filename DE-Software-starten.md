[English](https://github.com/dj0abr/QO100_TRX2/wiki/Run-the-Software) · Deutsch

## Software starten

**Raspberry Pi 4:** Auf dem Pi im Projektverzeichnis `./start_all.sh` ausführen.
Das Backend und der Webadapter laufen auf dem Pi. Auf einem anderen Rechner
im Heimnetz `http://<IP-des-Pi>:8080/` oder die HTTPS-Adresse des Reverse-Proxys
im Browser öffnen. `./start.sh` ist für leistungsfähigere Rechner gedacht, da
es zusätzlich einen lokalen Browser öffnet.

### Startbefehle

Im Projektverzeichnis:

```sh
./start_all.sh
```

Für Backend und Browser auf demselben Rechner genügt alternativ:

```sh
./start.sh
```

Das Skript startet denselben Verbund wie `start_all.sh` und öffnet nach dessen
Start den Standardbrowser unter **http://127.0.0.1:8080/**. Ein abweichend
konfigurierter HTTP-Port wird übernommen. Alle Optionen von `start_all.sh`,
z. B. `--no-digital-audio`, können auch an `start.sh` übergeben werden.
Der Browserstart verwendet `xdg-open` (Paket `xdg-utils`), ersatzweise `gio open`.
Das Terminal offen lassen; **Strg+C** beendet den Backend-Verbund.

Die Bedienoberfläche lässt sich auch manuell im Browser öffnen:

- **Auf demselben Rechner:** <http://localhost:8080/>
- **Von einem anderen Rechner:** `http://<SBC-IP>:8080/` oder die HTTPS-Adresse des Reverse-Proxys.

**Mikrofon und Audiowiedergabe benötigen einen sicheren Browser-Kontext:** HTTPS,
`localhost` oder die [Browser-Ausnahme für das Heimnetz](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Audio-im-Heimnetz).
Das Terminal offen lassen. **Strg+C** beendet alle Programme.

### Autostart mit systemd

Auf dem Rechner mit dem Backend zuerst das Projekt bauen und einen manuell
gestarteten QO100-Verbund beenden. Danach als normaler Benutzer im
Projektverzeichnis ausführen:

```sh
./install_service.sh
```

Das Skript übernimmt automatisch den Benutzernamen und den Projektpfad.
Es installiert den systemd-Dienst, aktiviert den Start beim Booten und
startet ihn sofort. Backend, Webadapter und die konfigurierten Decoder
laufen ohne lokale Anmeldung. Die WebGUI öffnest du auf einem anderen
Rechner wie oben beschrieben. Die eingebauten DigiModes sind verfügbar.
Der virtuelle Audioadapter für externe Programme wie WSJT-X oder fldigi
ist für diesen Dienst deaktiviert.

Der Dienstname enthält den Benutzernamen nach dem `@`. Für `kurt`:

```sh
systemctl status qo100-trx2@kurt.service
journalctl -u qo100-trx2@kurt.service -b
```
