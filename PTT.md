English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-PTT)

## PTT

The **PTT button in the WebGUI** enables voice transmission on TX1.
**Digital operation (TX2)** follows the transmit control of the built-in
digital modes or detects transmit audio from an external program on `toQO100`.
[Digital audio setup](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md)

### Hardware PTT with Shelly

A **Shelly 1 Gen3 (S1G3)** can automatically key the upconverter and power
amplifier. For a PTT input that keys when grounded, wire the Shelly's
potential-free, normally open relay contact between the PTT line and GND.

1. Connect the Shelly to the network. The backend must be able to reach it over HTTP.
2. In the WebGUI, open **Setup → Hardware PTT**, enter the device address
   under **Shelly IPv4 address** (for example, `192.168.10.41`), and select
   **Save changes**. The backend controls relay 0 through the local Shelly
   `Switch.Set` interface.

For **TX1** and the built-in RTTY, SSTV and Waterfall Text modes, the backend
enables the transmit signal 250 ms after relay confirmation. Built-in **FT4/FT8**
releases the transmit signal immediately and switches the Shelly in parallel.
A slow relay may cut off the start of the transmission. External TX2 programs
transmit after relay confirmation without additional lead time. The relay stays
keyed while either TX1 or TX2 is transmitting and releases after the last
transmission ends.

Clear **Shelly IPv4 address** to disable automatic hardware PTT. With this
setting, control the transmit hardware's PTT externally or manually.
