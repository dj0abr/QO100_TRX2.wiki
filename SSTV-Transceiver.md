English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-SSTV-Transceiver)

# SSTV Transceiver

These instructions apply to development builds of QO100_TRX2 with integrated SSTV support. The transceiver receives on **RX2** and transmits on **TX2**. Both paths can run at the same time. Operate SSTV directly from the browser, with or without QSSTV or virtual audio devices.

## Receive and tune

1. Select **SSTV** above the zoom waterfall. The TX preview is on the left. The received image builds line by line on the right, with a small RX2 audio waterfall underneath. The decoder and waterfall work even when browser audio is off.
2. Set **Mode** to **Auto** to detect **Martin M1** and **Scottie 1** automatically. Selecting a specific mode limits reception to that format. If you tune in partway through a transmission, the decoder can use line timing to receive a partial image.
3. Tune RX2 as usual. For fine tuning, use the **mouse wheel over the small SSTV waterfall** or focus the waterfall and press **↑** or **↓**. Each step changes only RX2 by **10 Hz**. Small corrections preserve the image in progress.

The dashed line marks the **1200 Hz sync tone**, and the shaded band to its right marks the **1500–2300 Hz image tones**. Tune the sync trace toward the dashed line. The **AFC offset** shows how far the detected sync tone is from 1200 Hz. The decoder compensates for this offset internally.

## Prepare and label an image

1. Drop a file onto the TX area on the left or click the area to choose an image. The preview shows the **320 × 256 pixel** image that will be sent. The original aspect ratio is preserved.
2. Click **Edit** to open the image editor. **My callsign**, **Other station's callsign**, and **QTH-Locator** can be moved and formatted independently. Choose the font, size and bold setting for each. Empty fields leave the image unlabeled in that position.
3. Enter up to five free-text messages. Click one of the numbered fields and drag its text on the image to position it. All five messages share one position and format. Click **Done**, then select free text **1–5** next to **Start**. The TX preview updates immediately.

Text, positions, formatting and the selected free-text message are saved in the same browser. Choose the image again after reloading the page.

## Transmit and stop

1. Select the **RX2** receiver pair and set the **TX2 frequency** as usual. In **Auto**, the encoder sends **Martin M1**. To send in **Scottie 1**, select that mode explicitly.
2. Set the **TX level** above 0% under the TX preview and click **Start**. The displayed image is uploaded to the web bridge and sent over TX2. RX2 continues receiving while you transmit.
3. Adjust the TX level during transmission as needed. At **0%**, TX audio is muted while image timing continues. Click **Stop** to abort. Changing the TX2 frequency also ends an active transmission.

**Start** requires operator access, a loaded image and a TX level above 0%. If an external application holds an active playback stream to `toQO100`, the web bridge reports **TX2 is busy**. Close the external application's output stream and try again. [RX2/TX2 and virtual audio devices (German)](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md)
