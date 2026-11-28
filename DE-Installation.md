[English](https://github.com/dj0abr/QO100_TRX2/wiki/Installation) · Deutsch

## Installation

Auf dem SBC oder Linux-PC ein Terminal öffnen:

Bei einem Minimal-Debian ohne `sudo`: einmal als root `apt update` und
`apt install sudo` ausführen, den normalen Benutzer mit `usermod -aG sudo BENUTZERNAME`
berechtigen und anschließend neu anmelden. Die folgenden Schritte als normaler Benutzer ausführen.

```sh
sudo apt update
sudo apt install -y git ca-certificates
git clone https://github.com/dj0abr/QO100_TRX2.git
cd QO100_TRX2
./build_all.sh
```

Das Skript installiert die benötigten Pakete und baut alle Programme. Auf einem SBC werden fehlende Bibliotheken automatisch für dessen Prozessor gebaut.
Die Paketinstallation läuft bei jedem Aufruf.

Auch die ADI-Bibliotheken **libiio** und **libad9361** werden über die Debian-Pakete
`libiio-dev` und `libad9361-dev` automatisch installiert; der mitgelieferte Pluto-Treiber
wird aus Quellcode gebaut. Es ist keine separate ADI-Treiberinstallation nötig.
NumPy/SciPy für die Decoder und die Audio-Abhängigkeiten sind ebenfalls enthalten.
Für RX2/TX2 ergänzt das Skript auf einem Minimalsystem PulseAudio, falls noch kein
PulseAudio oder `pipewire-pulse` vorhanden ist. Bestehende Audioserver werden beibehalten.
Nach der ersten Installation neu anmelden und `./start_all.sh` als normaler Benutzer
starten, damit die virtuellen Geräte in seiner Audio-Sitzung verfügbar sind.
FLdigi/WSJT-X und ein Browser werden bei Bedarf separat installiert.

Auf einem Minimalsystem ohne Desktop die Audioverbindung vor dem ersten Start mit
`pactl info` prüfen. Falls die vom Skript ergänzte PulseAudio-Installation noch nicht
läuft, als normaler Benutzer `pulseaudio --start` ausführen und `pactl info` erneut
prüfen. Dafür ist keine physische Soundkarte erforderlich. PulseAudio und den Stack
unter demselben Benutzer starten, ohne `sudo`.

Ohne lokale Digitalprogramme ist auch `./start_all.sh --no-digital-audio` möglich;
RX1/TX1 im Browser und die drei Monitoringdecoder benötigen keine Soundkarte in der VM.

### QRZ-Logbuch einrichten

Für den optionalen Export nach QRZ.com meldest du dich bei QRZ an und kopierst
den API-Key des gewünschten Logbuchs. Der Logbuchinhaber braucht für den
API-Zugriff ein aktives QRZ-Abo ab XML-Stufe. [API-Keys der QRZ-Logbücher](https://www.qrz.com/docs/logbook30/api)

Führe das Skript im Projektverzeichnis als derselbe Linux-Benutzer aus,
der `start_all.sh` startet. Ersetze den Platzhalter im Aufruf durch deinen
API-Key. [Installationsskript](https://github.com/dj0abr/QO100_TRX2/blob/main/install_qrz_api.sh)

```sh
./install_qrz_api.sh 'DEIN_QRZ_LOGBOOK_API_KEY'
```

Das Skript speichert den Schlüssel in `~/.config/qo100-trx2/qrz.env` mit
den Dateirechten `600`. Mit einem Argument kann auch ein bereits gespeicherter
Schlüssel ersetzt werden. Ohne Argument legt `./install_qrz_api.sh` bei Bedarf
eine Vorlage an. Ersetze dann den Platzhalter in der Datei in einem Texteditor
und behalte die einfachen Anführungszeichen bei.

`./start_all.sh` lädt den Schlüssel beim nächsten Start automatisch. Eine
bereits gesetzte Umgebungsvariable `QO100_QRZ_API_KEY` hat Vorrang. Bei aktivem
ADIF-Log überträgt QO100_TRX2 neue abgeschlossene FT4- und FT8-QSOs nach dem
lokalen Speichern an QRZ.
