English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Waterfall-Text)

# Waterfall Text on TX2

Waterfall Text draws short messages in the receiving station's
waterfall. TX2 sends several audio tones at once, and an ordinary
waterfall displays the lettering directly. The mode uses TX2 only.

## Enter and send a message

1. Select **DigiModes → Waterfall-Text** above the zoom tile.
2. Enter up to 24 characters. The font supports A–Z, digits, spaces
   and `/-.?+_`. Lowercase letters appear in uppercase.
   For example, enter `CQ_DJ0ABR`.
3. Set the transmit frequency in **TX2 (MHz)**.
4. Use **Raster row** to set how long each row is transmitted. The
   range is **100 to 400 ms** in 20 ms steps, with a default of **160 ms**.
   Higher values stretch the lettering in the scroll direction and
   increase the transmission time. The preview and duration update
   immediately.
5. Set **TX level** and select **Send**. Select **Stop** to cancel.
   If another digital mode or external audio stream is using TX2, the
   WebGUI reports that the channel is busy.

The browser saves the text, raster row duration and TX level. The TX2
frequency comes from the backend settings.

## Read the waterfall

The characters appear sideways, one above another. Each character uses
nine pixels across frequency and seven in the scroll direction. The
audio tones occupy approximately **500 to 2,500 Hz** above the USB
carrier. On a waterfall that scrolls down, the first character ends up
at the bottom. Rotate the image clockwise to read it from left to right.

At 160 ms per row, `DJ0ABR` takes about **7.5 seconds** to send.
