English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-PTT)

## PTT

The **PTT button in the WebGUI** is a software PTT for voice transmission (TX1).
It enables the transmit signal in the Pluto.

The transmit chain (typically an upconverter and power amplifier) has a PTT
line. The software currently leaves control of this line to the operator.
To key the transmit hardware manually, connect its PTT line to ground (GND).
This connection can stay in place because the Pluto produces a TX1 signal
only while the software PTT is active.

**Digital operation (TX2)** is independent of the PTT button in the WebGUI.
TX2 can transmit whenever a digital program sends audio to `toQO100`.
[Digital audio setup](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md)

Automatic control of the hardware PTT using a Shelly relay is in development
for a future release. More information will follow when it is ready.
