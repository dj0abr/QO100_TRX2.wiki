English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-RTTY-Transceiver)

# RTTY Transceiver

The WebGUI receives RTTY on **RX2** and transmits on **TX2**. The profile uses **45.45 baud**, a **170 Hz shift**, **5-bit ITA2**, and **1.5 stop bits**, with AFSK tones over USB.

## Receive and fine-tune

1. Select **DigiModes → RTTY** above the zoom tile. Decoded characters appear in the **RX text** field. The decoder and waterfall work while browser audio is off.
2. Tune RX2 to the signal. The small waterfall below the TX field on the right shows an **800 Hz slice** of the RX2 zoom, with lines for **Mark (1000 Hz)** and **Space (830 Hz)**.
3. Use the **mouse wheel over the small waterfall** to tune RX2 alone by **10 Hz per step**. You can also focus the waterfall and use **↑** and **↓**. Align the two traces with their reference lines. **Reverse** swaps the receive Mark and Space assignments.

## Transmit and stop

1. To set the transmit frequency, select the **RX2** receiver pair and tune **TX2**. Set the **TX level** in the RTTY view.
2. Click **Start** to the right of **SEND**. The cursor moves to the TX text field. After a short Mark lead-in, TX2 repeats the ITA2 Letters shift (LTRS) while the queue is empty. These diddles make both tones visible in the waterfall. As you type, the web bridge queues the characters. The buffer holds **512 ITA2 frames**, including shift characters.
3. Click **Stop** to end transmission and discard any characters still in the queue.

RX2 stays available while RTTY transmits. You can switch to RX1 or open another monitor view. On RX1, **PTT** controls SSB on TX1 while RTTY continues on TX2. To stop RTTY, return to the RTTY view and click **Stop**.

Transmitting requires operator access. SSTV, RTTY, and external audio through `toQO100` use TX2 exclusively. Changing the TX2 frequency ends the active RTTY transmission. [RX2/TX2 and virtual audio devices (German)](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md)

## Text presets

Click **EDIT** to enter both callsigns and up to five text presets. The browser saves the entries and the selected number.

| Placeholder | Action |
|---|---|
| `%` | Your callsign |
| `$` | The other station's callsign |
| `&` | Line break |
| `§` | Ends the transmission after the queued text |

The preset `$ DE %&TNX FER QSO 73§` sends the greeting on the first line and `TNX FER QSO 73` on the second, then ends the transmission. Select preset **1–5** and click **SEND**. During a transmission opened with **Start**, **SEND** appends the text to the queue. When TX2 is free, **SEND** starts a single transmission that ends after the text. **Stop** can also abort this transmission.

You can also type `§` directly in the TX text field during a transmission. TX2 sends the queued text and the text before `§`. It discards any text after the marker.
