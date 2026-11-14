[English](https://github.com/dj0abr/QO100_TRX2/wiki/Five-Receivers) · Deutsch

## Fünf Empfänger

- **RX1:** normaler QO-100-Sprechfunk mit einstellbarem Audiofilter und Rauschreduktion.
- **RX2/TX2:** unabhängiges Digitalpaar für FLdigi/WSJT-X mit virtuellen Audiogeräten und zusätzlicher RX2-Audiokontrolle im Browser. [Einrichtung und Pegel](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md). [SSTV](https://github.com/dj0abr/QO100_TRX2/wiki/DE-SSTV-Transceiver) und [RTTY-Transceiver](https://github.com/dj0abr/QO100_TRX2/wiki/DE-RTTY-Transceiver) im WebGUI.
- **RX3:** FT8-Monitor.
- **RX4:** PSK-Bakenmonitor.
- **RX5:** Multimedia-Bakenmonitor mit automatischer Frequenznachführung (AFC), DX-Cluster, CW-Skimmer und Bulletins. Vorgabe: **10489993000 Hz**. [Details](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/mm-beacon.md).

**Anmerkung zu RX2 in WSJT-X:** Unter **Einstellungen → Audio** folgende Geräte wählen:

| Einstellung | Gerät |
|---|---|
| Input (Eingang) | `fromQO100` |
| Output (Ausgang) | `toQO100` |

Die Namen gelten aus Sicht des Digitalprogramms: `fromQO100` liefert das Empfangsaudio von RX2, `toQO100` führt das Sendeaudio zu TX2. WSJT-X zeigt zusätzlich interne Anschlüsse wie `fromQO100_internal.monitor` und `toQO100.monitor` an. Für den Betrieb über RX2/TX2 die oben aufgeführten Geräte verwenden. Nach dem Update den Stack neu starten und die bisherige Geräteauswahl im Digitalprogramm ersetzen.

Die drei Monitoringfrequenzen unter **Setup → Monitoring-Empfänger** als ganze Hz einstellen und speichern. Oben in der Zoom-Kachel stehen **RX1-/RX2-Zoom**, **Monitor** und **DigiModes** zur Wahl. Unter **Monitor** stehen FT8, PSK, DX-Cluster, CW-Skimmer, Bulletin und Diagnose. **DigiModes** bietet SSTV, RTTY und FT4/8 für RX2/TX2 sowie [Waterfall-Text](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Waterfall-Text) für TX2. Die gewählte Ansicht füllt den Bereich unter den Bedienelementen. [FT4/8-Transceiver](https://github.com/dj0abr/QO100_TRX2/wiki/DE-FT4-FT8-Transceiver)

Die Zoom-Auswahl folgt dem angeklickten Empfänger RX1/RX2; eine geöffnete Monitoransicht bleibt dabei bestehen. Die Monitore für FT8, PSK und RX5 empfangen im Hintergrund weiter und puffern ihre Ausgaben getrennt. Ansicht und Lesepositionen bleiben in diesem Browser gespeichert. `./start_all.sh` startet alle drei Decoder. Die MM-Texte und Bulletin-Versionen bleiben in `data/mm-beacon/` über Neustarts erhalten; im Browser erscheinen die letzten 200 DX-/CW-Meldungen und das letzte vollständige Bulletin.

![Decodierte FT8-Nachrichten](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/decoderoutput.png)

Die ersten Nachrichten erscheinen nach etwa 15–30 Sekunden zuzüglich Rechenzeit. Die Uhr des SBC/PC muss synchronisiert sein.

Technische Einzelheiten stehen in [DEVELOPMENT.md](https://github.com/dj0abr/QO100_TRX2/blob/main/DEVELOPMENT.md).

PSK-Bakenempfang über RX4: [Kurzanleitung](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/beacon-decoder.md).
