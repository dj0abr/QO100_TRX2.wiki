English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-F%C3%BCnf-Empf%C3%A4nger)

## Five Receivers

- **RX1:** normal QO-100 voice operation, with adjustable audio filter and noise reduction.
- **RX2/TX2:** independent digital pair for FLdigi/WSJT-X, with virtual audio devices and additional RX2 monitoring in the browser. [Setup and levels](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md). [SSTV](https://github.com/dj0abr/QO100_TRX2/wiki/SSTV-Transceiver) and [RTTY Transceiver](https://github.com/dj0abr/QO100_TRX2/wiki/RTTY-Transceiver) in the WebGUI.
- **RX3:** FT8 monitor.
- **RX4:** PSK beacon monitor.
- **RX5:** multimedia beacon monitor with automatic frequency correction (AFC), DX cluster, CW skimmer and bulletins. Default: **10489993000 Hz**. [Details (German)](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/mm-beacon.md).

**Note on using RX2 with WSJT-X:** Under **Settings → Audio**, select these devices:

| Setting | Device |
|---|---|
| Input | `fromQO100` |
| Output | `toQO100` |

The names describe the digital program's perspective: `fromQO100` supplies received audio from RX2, while `toQO100` sends audio to TX2. WSJT-X also lists internal endpoints such as `fromQO100_internal.monitor` and `toQO100.monitor`. Use the devices listed above for RX2/TX2 operation. After updating, restart the stack and replace the previous device selections in the digital program.

Set all three monitoring frequencies in whole Hz under **Setup → Monitoring receivers** and save. The controls at the top of the zoom tile offer **RX1/RX2 zoom**, **Monitor**, and **DigiModes**. **Monitor** includes FT8, PSK, DX-Cluster, CW-Skimmer, Bulletin, and Diagnostics. **DigiModes** offers SSTV, RTTY, and FT4/8 on RX2/TX2, plus [Waterfall Text](https://github.com/dj0abr/QO100_TRX2/wiki/Waterfall-Text) on TX2. The selected view fills the area below the controls. [FT4/8 Transceiver](https://github.com/dj0abr/QO100_TRX2/wiki/FT4-FT8-Transceiver)

The zoom choice follows the selected receiver RX1/RX2; an open monitor view stays selected when switching receivers. The FT8, PSK, and RX5 monitors continue receiving in the background and have separate buffers. The view and reading positions are saved in this browser. `./start_all.sh` starts all three decoders. MM texts and bulletin versions persist across restarts in `data/mm-beacon/`; the browser shows the latest 200 DX/CW messages and the last complete bulletin.

![FT8 decoded messages](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/decoderoutput.png)

Allow about 15–30 seconds plus decoding time for the first messages. Keep the SBC/PC clock synchronized.

For technical details, see [DEVELOPMENT.md](https://github.com/dj0abr/QO100_TRX2/blob/main/DEVELOPMENT.md).

PSK beacon reception via RX4: [instructions](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/beacon-decoder.md).
