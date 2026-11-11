[English](https://github.com/dj0abr/QO100_TRX2/wiki/Pluto-over-Ethernet) · Deutsch

## Pluto über Ethernet

Auch bei Ethernet werden **libiio und libad9361** auf dem Rechner mit dem Backend
benötigt. `./build_all.sh --install-deps` erledigt das vollständig. libiio verbindet
sich über `ip:PLUTO-IP` mit dem IIO-Dienst der Pluto-Firmware; in der Debian-VM ist
dafür kein zusätzlicher Pluto-Kernel-Treiber und keine USB-Durchreichung erforderlich.
Die Pluto-IP muss aus der VM erreichbar sein.

- Einen Pluto-kompatiblen USB-Ethernet-Adapter über ein **USB-OTG-Kabel** anschließen. Die **5-V-Versorgung** erfolgt über ein OTG-Y-Kabel oder die separate Strombuchse des Pluto.
- In der Pluto-`config.txt` unter `[USB_ETHERNET]` **`ipaddr_eth` leer lassen**, damit der Router die IP per DHCP vergibt. Nach Änderungen das virtuelle USB-Laufwerk sicher auswerfen.
- Die IP im Router nachsehen, möglichst per DHCP-Reservierung festhalten und unter **Setup → Pluto-Verbindung: Netzwerk** als Pluto-IP eintragen.
- **Adresskonflikte vermeiden:** USB-Netz des Pluto (standardmäßig `192.168.2.x`) und Ethernet-LAN müssen unterschiedliche Subnetze verwenden.

Details: [AMSAT-DL: Pluto im Netzwerk](https://wiki.amsat-dl.org/doku.php?id=de:tricks:pluto_network).

Vor dem ersten Start lässt sich die Verbindung mit `iio_info -u ip:PLUTO-IP` prüfen.
`iio_info` wird über `libiio-utils` mitinstalliert. Hintergrund:
[Analog Devices: libiio über USB und Ethernet](https://github.com/analogdevicesinc/libiio).
