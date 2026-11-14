[English](https://github.com/dj0abr/QO100_TRX2/wiki/Hardware-Requirements) · Deutsch

## Benötigte Hardware

- Pluto SDR, angeschlossen über USB oder einen USB-Ethernet-Adapter.
- **Mindestanforderung: Raspberry Pi 4 mit 2 GB RAM** oder ein vergleichbarer SBC (z. B. Odroid C4/N2) bzw. Desktop-PC mit Debian, Ubuntu, Linux Mint usw. **Ein 64-Bit-Betriebssystem verwenden.**
- USB-Soundstick, falls der für Audio verwendete Rechner keinen Mikrofoneingang hat. Mikrofon und Lautsprecher/Kopfhörer werden am **Rechner mit dem Browser** angeschlossen.
- Satellitenschüssel, QO-100-Feed/LNB und ein 2,4-GHz-Verstärker, z. B. der 46-dB-Verstärker von AMSAT-DL.

**Betrieb am Raspberry Pi 4:** Den Transceiver-Verbund mit `./start_all.sh` auf
dem Pi starten und die WebGUI im Browser eines anderen Rechners öffnen. Die
CPU-Leistung des Pi 4 reicht für den gleichzeitigen Betrieb des
Transceiver-Verbunds und eines lokalen Browsers mit der WebGUI nicht aus.
[Software starten](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Software-starten)

Empfang und echter Sendebetrieb wurden auf einem Raspberry Pi 4 störungsfrei getestet.
