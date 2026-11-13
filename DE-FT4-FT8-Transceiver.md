[English](https://github.com/dj0abr/QO100_TRX2/wiki/FT4-FT8-Transceiver) · Deutsch

# FT4/8-Transceiver

Die WebGUI empfängt FT4 und FT8 auf **RX2** und sendet über **TX2**. Der separate FT8-Monitor auf RX3 läuft parallel und ist unter **Monitor → FT8** erreichbar.

## Empfang und Abstimmung

1. Über der Zoom-Kachel **DigiModes → FT4/8** wählen. In der Kachel unter **Betriebsart** FT4 oder FT8 einstellen. Die Auswahl gilt für Empfang und Sendung.
2. Ein Klick auf die Anzeige **RX2 · TX2** stellt RX2 auf **10 489 540 000 Hz** und TX2 auf **2 400 040 000 Hz**. Die Decoderzeilen folgen der eingestellten RX2-Frequenz.
3. Der Wasserfall rechts zeigt das Empfangsfenster von **0 bis 4 kHz** relativ zum eingestellten USB-Träger. Jede Decoderzeile enthält den UTC-Slot, den Signal-Rausch-Abstand in dB, den Zeitversatz in Sekunden, die Audiofrequenz in Hz und die Nachricht.

Die UTC-Uhr und der Balken neben der Frequenzanzeige zeigen die Position im laufenden Slot. Ein FT4-Slot dauert **7,5 Sekunden**, ein FT8-Slot **15 Sekunden**. Die Systemuhr des Rechners, auf dem Webbridge und Decoder laufen, muss synchronisiert sein.

Die obere Empfangsliste zeigt alle dekodierten Nachrichten, die untere nur Nachrichten mit dem eigenen Rufzeichen. Beide Listen lassen sich unabhängig scrollen. Der Abwärtspfeil springt in der jeweiligen Liste zur neuesten Nachricht und setzt das automatische Mitscrollen fort.

## Einmal senden

1. Eine Standardnachricht oder einen Freitext mit höchstens **13 Zeichen einschließlich Leerzeichen** in **TX-Nachricht** eingeben, zum Beispiel `TEST DJ0ABR`.
2. **Audio (Hz)** setzt den Abstand des tiefsten Sendetons vom eingestellten USB-Träger. Mit **TX-Pegel (%)** den Pegel und mit **UTC-Slot** die Folge der Sendeslots wählen. Der Browser merkt sich Audiofrequenz und TX-Pegel.
3. **Einmal senden** plant eine Aussendung. Die Statuszeile zeigt den geplanten UTC-Slot. Während der Aussendung leuchtet **Sendet** rot. **Abbrechen** stoppt eine geplante oder laufende Sendung. Zum Senden sind Bedienerrechte erforderlich.

## Ein QSO führen

Eigenes Standardrufzeichen und einen vier- oder sechsstelligen QTH-Locator eintragen.

- Mit aktiviertem **Auto-QSO** auf eine aktuelle **CQ-Zeile** klicken. Die WebGUI ruft die Station im passenden Gegenslot mit dem eigenen Locator. Auf ihren Rapport antwortet sie mit einem bestätigten Rapport (`R±nn`), auf `RRR` oder `RR73` mit `73`.
- Auch aktuelle Zeilen aus einem fremden QSO sind anklickbar. Die WebGUI ruft die sendende Station, bei `C8K DK2DB 73` also **DK2DB**.
- **CQ rufen** erstellt und plant einen einzelnen CQ-Ruf mit einem Klick. Mit aktiviertem **Auto-QSO** kann danach ein Klick auf eine aktuelle Antwort mit Locator oder Rapport den automatischen Austausch starten.

Bei ausgeschaltetem **Auto-QSO** bereitet ein Klick die Antwort zum manuellen Senden vor. **Abbrechen** stoppt die Automatik auch während der Wartezeit. **QSO beenden** verwirft den Entwurf im manuellen Betrieb. Nach jeder Sendung wartet Auto-QSO zwei Slots auf eine passende Antwort. Bleibt sie aus, wiederholt es dieselbe Nachricht im nächsten verfügbaren Slot der Sendefolge. Nach drei Sendungen desselben Schritts und zwei weiteren Slots ohne passende Antwort endet das QSO.

## Automatisch CQ rufen und antworten

- **Auto-Antwort** startet bei einem Anruf mit Locator an das eigene Rufzeichen automatisch ein QSO, etwa bei `DJ0ABR F6DHD JN38`. Ein eigener CQ-Ruf ist optional. Bei mehreren Anrufen übernimmt die WebGUI die erste passende dekodierte Nachricht und bleibt bis zum QSO-Ende bei dieser Gegenstation. Sie sendet auf den Locator einen Rapport und auf den bestätigten Rapport `RR73`. Das abschließende `73` beendet das QSO. Der Browser speichert die Einstellung von **Auto-Antwort**.
- **Auto-CQ** sendet bei freiem TX2 im nächsten verfügbaren Slot der gewählten Sendefolge. Nach jedem Ruf bleibt ein Empfangsslot für Antworten frei. Während eines QSOs pausiert Auto-CQ und setzt danach wieder ein. Mit **Auto-Antwort** startet ein passender Anruf direkt das QSO. **Abbrechen** schaltet Auto-CQ aus. Nach einem Neuladen oder Verbindungsabbruch muss Auto-CQ erneut eingeschaltet werden.

## ADIF-Logbuch

Die Webbridge protokolliert abgeschlossene QSOs mit ausgetauschten Rapporten in `data/ft4-ft8.adi` auf ihrem Rechner. Die Datei enthält Rufzeichen, UTC-Zeiten, Rapporte, bekannte Locatorangaben und die QO-100-Frequenzen. Sie lässt sich direkt in ein ADIF-fähiges Logbuch importieren. Der Pfad ist in `config/webbridge.conf` unter `ft_log_path` einstellbar.

Ein CQ-Ruf erscheint in der oberen Liste rot, wenn in den letzten 24 Stunden kein QSO mit diesem Rufzeichen im Logbuch steht. FT4 und FT8 zählen dabei gemeinsam. Sobald ein QSO gespeichert ist, verschwindet die rote Markierung für die Gegenstation.

## Die Ansicht wechseln

Beim Wechsel zu **Zoom**, **Monitor** oder **Multimedia-Bake** bleibt FT4/8 ausgewählt und arbeitet im Hintergrund weiter. **Anzeigen** öffnet die FT4/8-Kachel wieder und scrollt beide Empfangslisten zur jeweils neuesten Nachricht. **Aus** beendet den DigiMode einschließlich der Automatik und einer laufenden oder geplanten Sendung. Ein Wechsel zu **SSTV** oder **RTTY** beendet die FT4/8-Automatik und bricht eine laufende oder geplante Sendung sofort ab.

[Technische Details zu Decoder, Konfiguration und UTC-Timing](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/ft8-decoder.md)
