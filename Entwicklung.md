## Architektur und Schnittstellen

- Der Pluto-Treiber liefert I/Q-Daten an das C++-Backend. Das Backend verarbeitet FFT, RX1–RX5 und TX1/TX2. Die Webbridge verbindet das Backend über UDP mit dem Browser über HTTP und WebSocket. [Blockschaltbild](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/blockschaltbild.png)
- [QTR2-UDP-Protokoll](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/udp-protocol.md) · [WebSocket-Vertrag](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/webbridge.md#websocket-vertrag) · [C++-Beispielclient](https://github.com/dj0abr/QO100_TRX2/blob/main/examples/gui_udp.cpp)

## DSP, Treiber und Leistung

- [DSP-Threading auf dem SBC](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/dsp-threading.md) · [DSP-Verarbeitung mit liquid-dsp](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/dsp-liquid-migration.md)
- [TX1-Sprachkompressor](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/speech-compressor.md) · [RX1-Rauschreduktion](https://github.com/dj0abr/QO100_TRX2/blob/main/DEVELOPMENT.md#rx1-audio-rauschreduktion-testversion)
- [Herkunft und Integration des Pluto-Treibers](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/pluto-upstream.md)

## Build und Tests

- [Build mit CMake oder Make](https://github.com/dj0abr/QO100_TRX2/blob/main/DEVELOPMENT.md#bauen)
- [Synthetische Signalquelle und Tests ohne Pluto](https://github.com/dj0abr/QO100_TRX2/blob/main/DEVELOPMENT.md#ohne-hardware-testen)
- [Audio- und HF-Testschleifen](https://github.com/dj0abr/QO100_TRX2/blob/main/DEVELOPMENT.md#testschleifen-audio-loop-und-hf-loop) · [WebGUI-Tests](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/webbridge.md#webgui-tests)
