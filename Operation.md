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

### Frequency memories: red destinations and blue memories

The narrow strip directly above the Fullband spectrum shows saved RX/TX pairs at their RX frequencies. **Red triangles** identify automatically saved Fullband destinations; **blue flags** identify memories created with **Save** (**Speichern**). RX1/TX1 and RX2/TX2 each have **three red and three blue slots**.

Both frequencies are saved exactly, including any individual TX offset. The strip and the **Save RX1/RX2** button follow the selected receiver. The button's counter, such as **2/3**, shows how many blue slots are occupied.

| Action | Effect on memories |
|---|---|
| Click or tap in the Fullband spectrum or waterfall | Save the newly tuned RX/TX destination in red and make that slot active. Right-clicking to tune RX only also saves the resulting pair. |
| Another Fullband click | Store another red destination. When all three red slots are occupied, the oldest Fullband destination is discarded. An existing identical pair is reused. |
| **Save RX1/RX2** | Copy the current pair into the next free blue slot and activate it, even when starting from the same frequency. If all three slots are occupied, choose which memory to replace. |
| Tune in Zoom | Replace the RX/TX values in the **active** red or blue slot. No additional slot is used. |
| Left-click a marker | Restore both saved frequencies and activate that slot for further fine tuning. This does not create another red entry. Recall is disabled while transmitting. |
| Right-click a marker | Delete that entry. |

**The active slot follows fine tuning in Zoom.** A light outline identifies it; its tooltip also says “active for zoom”. Clicks, right-clicks and mouse-wheel tuning in the Zoom spectrum or waterfall always update this slot. This applies to RX only, TX only with **Shift + wheel**, and both with **Ctrl + wheel**. Swiping in the Zoom waterfall also updates the active slot. Other saved pairs remain unchanged. Wheel tuning and swiping in Fullband do not change saved values.

**Example:** Click station A in Fullband to save its destination in red. Fine-tune in Zoom: the same red slot now holds the exact pair. Clicking station B in Fullband stores the next red destination, preserving A's fine-tuned pair for your return. Press **Save** to also store the current pair in blue. Further Zoom adjustments now update that blue slot. Press **Save** again to create another blue slot: subsequent Zoom adjustments edit the new one while preserving the previous blue slot.

Hover over a marker to see RX and TX. If markers are close together or share the same frequency, clicking opens a small chooser with recall and delete actions. Red and blue slots remain separately selectable.

After deleting or replacing an entry, **Undo** (**Rückgängig**) is available for eight seconds, provided no further memory change occurs. Deleting the active slot stops Zoom from editing any memory until another Fullband click, **Save**, or marker recall activates a slot again.

RX1/TX1 and RX2/TX2 retain independent memories and active selections in this browser, including after a reload. Other browsers or devices have their own memories. Reloading never recalls a frequency automatically. Existing saved entries without an active selection can be activated for fine tuning by clicking their markers.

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
