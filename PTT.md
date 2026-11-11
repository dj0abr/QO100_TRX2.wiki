English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-PTT)

## PTT

The **PTT button in the WebGUI** is a software PTT for voice transmission (TX1).
It enables the transmit signal in the Pluto. The external transmit hardware
has its own PTT and must be switched manually. For example, set the upconverter
and power amplifier to transmit. For voice operation, the hardware can stay in
transmit mode. When software PTT is off, TX1 produces no transmit signal.

**Digital operation (TX2)** is independent of the PTT button in the WebGUI.
TX2 can transmit whenever a digital program sends audio to `toQO100`.
[Digital audio setup](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md)

Automatic control of the hardware PTT using a Shelly relay is in development
for a future release. More information will follow when it is ready.
