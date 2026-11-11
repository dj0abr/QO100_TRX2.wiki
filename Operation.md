English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Bedienung)

## Operation

### The two waterfalls

**Fullband** shows the entire QO-100 narrowband transponder. **Zoom** shows ±30 kHz around the selected receiver for fine tuning. Click **RX1** or **RX2** to select its RX/TX pair; zoom and audio follow your selection.

### Mouse tuning

Works in both the spectrum and waterfall:

| Action | Result |
|---|---|
| Left-click | Move the selected receiver and its TX by the same amount, keeping the offset. |
| Right-click | Tune only the selected receiver. |
| Mouse wheel | Tune the selected receiver: 250 Hz steps in Fullband, 25 Hz in Zoom. |
| Ctrl + wheel | Move the selected receiver and TX together. |
| Shift + wheel | Tune TX only. |

Double-click an RX frequency to enter it directly; click the TX frequency for direct TX entry.

The readout to the right of the downlink display shows the downlink frequency under the mouse pointer. It works over the spectrum, waterfall and frequency axis in Fullband and the RX1/RX2 zoom.

![Receiver and transmitter frequencies](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/frequency.png)

### Waterfall menu — Wasserfall

Choose the colour, spectrum smoothing (**Moving Average**) and display levels. Larger averaging values give a steadier spectrum; lower values respond faster. Adjust **Untergrenze/Obergrenze** for a clear waterfall.

![Waterfall settings](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/wasserfallsetup.png)

### Filter menu — Filter

Choose an RX1 bandwidth preset or adjust the **lower/upper cutoff** separately. The passband is highlighted in the RX1 zoom. **Rauschreduktion** reduces audio noise; start low and increase to taste.

![RX1 filter settings](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/filter.png)

### QSO controls

- **RX1 → TX:** move TX to RX1's matching uplink frequency.
- **TX → RX1:** move RX1 to TX's matching downlink frequency.
- **RX volume:** speaker/headphone volume while receiving. The smaller red **TX slider** below controls receive audio during TX1 PTT and defaults to mute. The speaker button toggles between zero and the previous TX level. The TX monitoring level is saved in this browser.
- **Kompressor:** raises average speech loudness. **100%** is the normal starting point; **0%** bypasses it.
- **PTT:** transmit by holding the button. In **Setup**, you can choose click-on/click-off operation and optionally enable the spacebar.

![QSO controls](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/operation1.png)

### Bandplan and frequency display

The bandplan identifies the operating areas. Click **↻** at the right of the Fullband scale to switch between bandplan, downlink, uplink and Pluto frequencies.

![Bandplan display switch](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/bandplan.png)
