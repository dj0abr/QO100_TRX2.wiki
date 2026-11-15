English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-System%C3%BCbersicht)

## System Overview

![QO100 Multichannel Web Transceiver block diagram](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/blockschaltbild_english.png)

A single Pluto serves five parallel receive channels and two transmit paths.
**RX1/TX1** provide SSB voice operation in the browser. **RX2/TX2** support the integrated digital modes and can also connect external programs such as WSJT-X or fldigi through virtual audio devices.
**RX3** monitors FT8 and **RX4** the PSK beacon on fixed frequencies configurable in Setup; both decoders run independently of normal radio operation and send their text to the WebGUI.
**RX5** additionally receives the multimedia beacon and displays DX cluster, CW skimmer and bulletin text in the WebGUI.
The two transmit paths are combined into a shared IQ signal for the Pluto.

The backend uses three persistent RX workers (RX1, RX2/RX3, RX4/RX5) and one TX worker by default. The main thread handles the shared FFT and communication; Linux schedules these tasks across the four cores of a Raspberry Pi.

For CPU load comparisons, RX2–RX5 and the FT8/PSK/MM decoders can be disabled
individually in [`config/backend.conf`](https://github.com/dj0abr/QO100_TRX2/blob/main/config/backend.conf). Restart the full
stack after editing; see [DSP threading](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/dsp-threading.md) for details.
