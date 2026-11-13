English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-FT4-FT8-Transceiver)

# FT4/8 Transceiver

The WebGUI receives FT4 and FT8 on **RX2** and transmits on **TX2**. The separate FT8 monitor on RX3 runs in parallel and is available under **Monitor → FT8**.

## Receiving and tuning

1. Select **DigiModes → FT4/8** above the zoom tile. Choose FT4 or FT8 in the **Mode** menu. The selection applies to both reception and transmission.
2. Click the **RX2 · TX2** frequency display to tune RX2 to **10,489,540,000 Hz** and TX2 to **2,400,040,000 Hz**. The decoder follows the RX2 tuning.
3. The waterfall on the right shows the **0 to 4 kHz** receive window relative to the tuned USB carrier. Each decoded line shows the UTC slot, signal-to-noise ratio in dB, time offset in seconds, audio frequency in Hz, and message.

The UTC clock and the progress bar beside the frequency display show the position in the current slot. FT4 slots are **7.5 seconds** long and FT8 slots are **15 seconds** long. Keep the system clock on the computer running the web bridge and decoders synchronized.

The upper receive list shows all decoded messages. The lower list shows messages containing your own callsign. The lists scroll independently. The down arrow jumps to the newest message in its list and resumes automatic scrolling.

## Sending one message

1. Enter a standard message or up to **13 characters of free text including spaces** in **TX message**, for example `TEST DJ0ABR`.
2. **Audio (Hz)** sets the offset of the lowest transmitted tone from the tuned USB carrier. Set the level with **TX level (%)** and choose the sequence of transmit slots with **UTC slot**. The browser remembers the audio frequency and transmit level.
3. Click **Send once** to schedule one transmission. The status line shows the scheduled UTC slot. **Transmitting** appears in red while the transmission is active. **Cancel** stops a scheduled or active transmission. Transmitting requires operator access.

## Making a QSO

Enter your standard callsign and four- or six-character grid locator.

- With **Auto QSO** enabled, click a recent **CQ line**. The WebGUI calls the station with your locator in the appropriate reply slot. It answers a signal report with an acknowledged report (`R±nn`) and answers `RRR` or `RR73` with `73`.
- You can also click a recent line from someone else's QSO. The WebGUI calls the station that sent it. In `C8K DK2DB 73`, that station is **DK2DB**.
- Click **Call CQ** to prepare and schedule one CQ call. With **Auto QSO** enabled, you can then click a recent reply addressed to your callsign with a locator or signal report to start the automatic exchange.

With **Auto QSO** off, clicking a line prepares a reply for manual transmission. **Cancel** stops the automatic exchange, including while waiting for a reply. **End QSO** clears the draft in manual operation. After each transmission, Auto QSO waits two slots for a matching reply. If none arrives, it repeats the message in the next available slot in the transmit sequence. It ends the QSO after three transmissions of the same step followed by two slots without a matching reply.

## Calling CQ and answering automatically

- **Auto reply** starts a QSO when someone addresses your callsign with a locator, for example `DJ0ABR F6DHD JN38`. Calling CQ first is optional. If several stations call, the WebGUI picks the first matching decode and stays with that station for the rest of the QSO. It sends a report in response to the locator and answers an acknowledged report with `RR73`. A final `73` ends the QSO. The browser remembers the **Auto reply** setting.
- **Auto-CQ** calls in the next available slot of the selected transmit sequence when TX2 is free. After each CQ, it leaves a receive slot open for replies. Auto-CQ pauses during a QSO and resumes afterward. With **Auto reply** enabled, a matching call starts the QSO automatically. **Cancel** switches Auto-CQ off. Re-enable it after reloading or reconnecting.

## ADIF logbook

The web bridge records completed QSOs with exchanged reports in `data/ft4-ft8.adi` on its host. The file contains callsigns, UTC times, reports, known locators, and the QO-100 frequencies. You can import it directly into a logbook that supports ADIF. Set `ft_log_path` in `config/webbridge.conf` to change the path.

A CQ line appears red in the upper list if the callsign has no QSO in the logbook in the past 24 hours. Both FT4 and FT8 count. The red highlight clears for that station once a QSO is saved.

## Switching views

When you switch to **Zoom**, **Monitor**, or **Multimedia beacon**, FT4/8 stays selected and continues running in the background. **Show digital mode** reopens its tile and scrolls both receive lists to their newest messages. Select **Off** to stop the digital mode, including the automatic exchange and any active or scheduled transmission. Switching to **SSTV** or **RTTY** ends the FT4/8 exchange and immediately cancels any active or scheduled transmission.

[Decoder, configuration, and UTC timing details (German)](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/ft8-decoder.md)
