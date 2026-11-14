English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Ben%C3%B6tigte-Hardware)

## Hardware Requirements

- Pluto SDR, connected via USB or a USB-to-Ethernet adapter.
- **Minimum requirement: Raspberry Pi 4 with 2 GB RAM**, or a comparable SBC (e.g. Odroid C4/N2) or desktop PC running Debian, Ubuntu, Linux Mint, etc. **Use a 64-bit OS.**
- USB sound stick if the computer used for audio has no microphone connector; microphone and speakers/headphones connect to the **browser computer**.
- Satellite dish, QO-100 feed/LNB and a 2.4 GHz amplifier, e.g. the AMSAT-DL 46 dB amplifier.

**Running on a Raspberry Pi 4:** Start the transceiver stack on the Pi with
`./start_all.sh` and open the WebGUI in a browser on another computer. The
Pi 4 lacks the CPU capacity to run the transceiver stack and render the WebGUI
in a local browser at the same time.
[Run the software](https://github.com/dj0abr/QO100_TRX2/wiki/Run-the-Software)

Reception and actual on-air transmission have been tested on a Raspberry Pi 4 without interruptions.
