English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-FT4-FT8-Transceiver)

# FT4/8 Transceiver

The WebGUI receives FT4 and FT8 on **RX2** and transmits on **TX2**. The separate FT8 monitor on RX3 runs in parallel and is available under **Monitor → FT8**.

## Receiving and tuning

1. Select **DigiModes → FT4/8** above the zoom tile. Choose FT4 or FT8 in the **Mode** menu. The selection applies to both reception and transmission.
2. Click the **RX2 · TX2** frequency display to tune RX2 to **10,489,540,000 Hz** and TX2 to **2,400,040,000 Hz**. The decoder follows the RX2 tuning.
3. The waterfall on the right shows the **0 to 4 kHz** receive window relative to the tuned USB carrier. Each decoded line shows the UTC slot, signal-to-noise ratio in dB, time offset in seconds, audio frequency in Hz, and message.

The UTC clock and the progress bar beside the frequency display show the position in the current slot. FT4 slots are **7.5 seconds** long and FT8 slots are **15 seconds** long. Keep the system clock on the computer running the web bridge and decoders synchronized.

## Sending one message

1. Enter a standard message or up to **13 characters of free text including spaces** in **TX message**, for example `TEST DJ0ABR`.
2. **Audio (Hz)** sets the offset of the lowest transmitted tone from the tuned USB carrier. Set the level with **TX level (%)** and choose the sequence of transmit slots with **UTC slot**.
3. Click **Send once** to schedule one transmission. The status line shows the scheduled UTC slot. **Cancel** stops a scheduled or active transmission. Transmitting requires operator access.

## Making a QSO

Enter your standard callsign and four- or six-character grid locator, then enable **Auto QSO**.

- Click a recent **CQ line**. The WebGUI calls the station with your locator in the appropriate reply slot. It answers a signal report with an acknowledged report (`R±nn`) and answers `RRR` or `RR73` with `73`.
- You can also click a recent line from someone else's QSO. The WebGUI calls the station that sent it. In `C8K DK2DB 73`, that station is **DK2DB**.
- To call CQ yourself, click **Prepare CQ**, then **Send once**. Click a recent reply with a locator or signal report addressed to your callsign to start the automatic exchange. After a reply with a locator, the WebGUI sends a signal report. It answers an acknowledged report with `RR73`. A final `73` from the other station ends the QSO.

With **Auto QSO** off, clicking a line prepares a reply for manual transmission. **Cancel** stops the automatic exchange, including while waiting for a reply. **End QSO** clears the draft in manual operation. It also stops automatically after four slots without a matching reply.

## Switching views

When you switch to **Zoom**, **Monitor**, or **Multimedia beacon**, FT4/8 stays selected and continues running in the background. **Show digital mode** reopens its tile. Select **Off** to stop the digital mode, including the automatic exchange and any active or scheduled transmission. Switching to **SSTV** or **RTTY** ends the FT4/8 exchange and immediately cancels any active or scheduled transmission.

[Decoder, configuration, and UTC timing details (German)](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/ft8-decoder.md)
