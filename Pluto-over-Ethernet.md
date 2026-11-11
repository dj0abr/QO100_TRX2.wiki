English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Pluto-%C3%BCber-Ethernet)

## Pluto over Ethernet

**libiio and libad9361** are also required on the backend computer for Ethernet
operation. `./build_all.sh --install-deps` installs them. libiio connects through
`ip:PLUTO-IP` to the IIO service in Pluto's firmware; no additional Pluto kernel
driver or USB passthrough is required in the Debian VM. The VM must be able to
reach Pluto's IP address.

- Connect a Pluto-compatible USB Ethernet adapter using a **USB OTG cable**. Supply **5 V** through an OTG Y-cable or Pluto's separate power connector.
- In Pluto's `config.txt`, leave **`ipaddr_eth` empty** under `[USB_ETHERNET]` to obtain an IP via DHCP. Safely eject the virtual USB drive after editing.
- Find the IP in your router, preferably reserve it via DHCP, and enter it under **Setup → Pluto connection: Network**.
- **Avoid address conflicts:** Pluto's USB network (default `192.168.2.x`) and Ethernet LAN must use different subnets.

Details: [AMSAT-DL: Pluto networking](https://wiki.amsat-dl.org/doku.php?id=de:tricks:pluto_network).

Before the first start, check connectivity with `iio_info -u ip:PLUTO-IP`.
`iio_info` is installed through `libiio-utils`. Background:
[Analog Devices: libiio over USB and Ethernet](https://github.com/analogdevicesinc/libiio).
