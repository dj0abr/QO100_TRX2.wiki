[English](https://github.com/dj0abr/QO100_TRX2/wiki/Operation) · Deutsch

## Bedienung

### Die beiden Wasserfälle

**Fullband** zeigt den gesamten QO-100-Schmalbandtransponder. **Zoom** zeigt zur Feinabstimmung ±30 kHz um den ausgewählten Empfänger. **RX1** oder **RX2** anklicken, um das zugehörige RX/TX-Paar auszuwählen; Zoom und Audio folgen der Auswahl.

### Abstimmen mit der Maus

Funktioniert im Spektrum und im Wasserfall:

| Aktion | Wirkung |
|---|---|
| Linksklick | Den ausgewählten Empfänger und seinen TX um denselben Betrag verschieben; der Versatz bleibt erhalten. |
| Rechtsklick | Nur den ausgewählten Empfänger abstimmen. |
| Mausrad | Den ausgewählten Empfänger abstimmen: 250-Hz-Schritte im Fullband, 25 Hz im Zoom. |
| Strg + Mausrad | Den ausgewählten Empfänger und TX gemeinsam verschieben. |
| Umschalt + Mausrad | Nur TX abstimmen. |

Ein Doppelklick auf eine RX-Frequenz öffnet die direkte Frequenzeingabe; für TX genügt ein Klick auf die TX-Frequenz.

Rechts neben der Downlink-Anzeige steht die Downlink-Frequenz unter dem Mauszeiger. Die Anzeige funktioniert über Spektrum, Wasserfall und Frequenzachse im Fullband sowie im RX1-/RX2-Zoom.

![Empfangs- und Sendefrequenzen](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/frequency.png)

### Frequenzspeicher: rote Ziele und blaue Memories

Die schmale Leiste direkt über dem Fullband-Spektrum zeigt gespeicherte RX/TX-Paare an der jeweiligen RX-Frequenz. **Rote Dreiecke** gehören zu den automatisch gespeicherten Fullband-Zielen, **blaue Fähnchen** zu den mit **Speichern** angelegten Memories. RX1/TX1 und RX2/TX2 haben jeweils **drei rote und drei blaue Plätze**.

Gespeichert werden immer beide Frequenzen exakt, einschließlich eines individuellen TX-Versatzes. Die Leiste und der Button **Speichern RX1/RX2** folgen dem ausgewählten Empfänger. Die Anzeige am Button, beispielsweise **2/3**, zählt die belegten blauen Plätze.

| Aktion | Wirkung auf die Speicher |
|---|---|
| Klick oder Tippen im Fullband-Spektrum oder -Wasserfall | Das neu eingestellte RX/TX-Ziel wird rot gespeichert und dieser Platz wird aktiv. Auch beim Rechtsklick zum reinen RX-Abstimmen wird das resultierende Paar gespeichert. |
| Weiterer Fullband-Klick | Ein weiteres rotes Ziel wird abgelegt. Bei drei belegten Plätzen entfällt das älteste Fullband-Ziel. Ein bereits vorhandenes identisches Paar wird wiederverwendet. |
| **Speichern RX1/RX2** | Das aktuelle Paar wird im nächsten freien blauen Platz gespeichert; dieser wird aktiv. Das gilt auch bei identischer Ausgangsfrequenz. Sind alle drei Plätze belegt, wird der zu ersetzende Memory gezielt ausgewählt. |
| Abstimmen im Zoom | Die neuen RX/TX-Werte ersetzen die Werte des **aktiven** roten oder blauen Platzes. Es wird kein weiterer Platz belegt. |
| Linksklick auf eine Markierung | Beide gespeicherten Frequenzen werden wiederhergestellt und dieser Platz wird für die weitere Feinabstimmung aktiv. Dabei entsteht kein zusätzlicher roter Eintrag. Während einer Sendung ist der Abruf gesperrt. |
| Rechtsklick auf eine Markierung | Der betreffende Eintrag wird gelöscht. |

**Der aktive Speicherplatz folgt der Feinabstimmung im Zoom.** Eine helle Umrandung kennzeichnet ihn; im Tooltip steht zusätzlich „aktiv für Zoom“. Klick, Rechtsklick und Mausrad im Zoom-Spektrum oder -Wasserfall aktualisieren immer diesen Platz. Das gilt für RX allein, TX allein mit **Umschalt + Mausrad** und beide mit **Strg + Mausrad**. Auch Wischen im Zoom-Wasserfall aktualisiert den aktiven Platz. Andere gespeicherte Paare bleiben erhalten. Mausrad und Wischen im Fullband verändern keine gespeicherten Werte.

**Beispiel:** Im Fullband Station A anklicken: Das Ziel wird rot gespeichert. Anschließend im Zoom exakt abstimmen: Derselbe rote Platz enthält jetzt das fein abgestimmte Paar. Ein Fullband-Klick auf Station B legt das nächste rote Ziel an; die genaue Einstellung von A bleibt zum Zurückspringen erhalten. Mit **Speichern** wird das aktuelle Paar zusätzlich blau abgelegt. Weitere Zoom-Änderungen betreffen nun diesen blauen Platz. Nochmals **Speichern** legt einen weiteren blauen Platz an, der anschließend im Zoom verändert werden kann, während der vorherige blaue Platz erhalten bleibt.

Beim Darüberfahren zeigt jede Markierung RX und TX. Liegen mehrere Markierungen dicht beieinander oder auf derselben Frequenz, öffnet ein Klick eine kleine Auswahl mit Abruf- und Löschmöglichkeit. Rote und blaue Plätze bleiben dabei getrennt auswählbar.

Nach Löschen oder Ersetzen lässt sich die Änderung acht Sekunden lang mit **Rückgängig** zurücknehmen, solange keine weitere Speicheränderung erfolgt. Wird der aktive Platz gelöscht, verändert der Zoom keinen Speicher mehr, bis durch Fullband-Klick, **Speichern** oder Abruf einer Markierung wieder ein Platz aktiviert wird.

Speicher und aktive Auswahl sind für RX1/TX1 und RX2/TX2 unabhängig und bleiben in diesem Browser nach Neuladen erhalten. Auf anderen Browsern oder Geräten stehen eigene Speicher zur Verfügung. Das Neuladen ruft keine Frequenzen automatisch ab. Bereits vorhandene Speicher ohne aktive Auswahl lassen sich durch Anklicken einer Markierung wieder zur Feinabstimmung aktivieren.

### Menü Wasserfall

Farbe, Spektrumglättung (**Moving Average**) und Anzeigepegel wählen. Größere Mittelungswerte ergeben ein ruhigeres Spektrum, kleinere reagieren schneller. **Untergrenze/Obergrenze** so einstellen, dass der Wasserfall gut erkennbar ist.

![Wasserfall-Einstellungen](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/wasserfallsetup.png)

### Menü Filter

Eine Bandbreitenvorgabe für RX1 wählen oder **untere und obere Filtergrenze** getrennt einstellen. Der Durchlassbereich ist im RX1-Zoom markiert. **Rauschreduktion** verringert das Audiorauschen; mit einem niedrigen Wert beginnen und nach Gehör erhöhen.

![RX1-Filtereinstellungen](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/filter.png)

### QSO-Bedienelemente

- **RX1 → TX:** TX auf die zu RX1 passende Uplinkfrequenz setzen.
- **TX → RX1:** RX1 auf die zu TX passende Downlinkfrequenz setzen.
- **Lautstärke RX:** Wiedergabelautstärke bei Empfang. Der kleinere rote **TX-Regler** darunter bestimmt die Empfangslautstärke während TX1-PTT, standardmäßig stumm. Das Lautsprechersymbol daneben schaltet auf 0 und beim nächsten Klick auf den vorherigen TX-Wert zurück. Die TX-Mithörlautstärke wird in diesem Browser gespeichert.
- **Kompressor:** hebt die mittlere Sprachlautstärke an. **100 %** ist der normale Ausgangswert; **0 %** schaltet den Kompressor aus.
- **PTT:** Zum Senden die Taste gedrückt halten. Unter **Setup** lassen sich alternativ Ein-/Ausschalten per Klick und optional die Leertaste aktivieren.

![QSO-Bedienelemente](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/operation1.png)

### Bandplan und Frequenzanzeige

Der Bandplan zeigt die Bereiche für die verschiedenen Betriebsarten. Mit **↻** rechts an der Fullband-Skala zwischen Bandplan, Downlink-, Uplink- und Pluto-Frequenzen wechseln.

![Umschalter für Bandplan und Frequenzanzeige](https://raw.githubusercontent.com/wiki/dj0abr/QO100_TRX2/images/bandplan.png)
