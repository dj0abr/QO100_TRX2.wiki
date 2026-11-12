[English](https://github.com/dj0abr/QO100_TRX2/wiki/SSTV-Transceiver) · Deutsch

# SSTV-Transceiver

Diese Anleitung gilt für Entwicklungsbuilds von QO100_TRX2 mit integrierter SSTV-Unterstützung. Der Transceiver empfängt über **RX2** und sendet über **TX2**. Beide Wege arbeiten gleichzeitig. Die Bedienung erfolgt direkt im Browser, auch ohne QSSTV oder virtuelle Audiogeräte.

## Empfang und Abstimmung

1. In der Auswahl oberhalb des Zoom-Wasserfalls **SSTV** anklicken. Links steht die TX-Vorschau, rechts erscheint das empfangene Bild Zeile für Zeile. Der kleine Wasserfall darunter zeigt das RX2-Audio. Er und der Bilddecoder arbeiten auch bei ausgeschaltetem Browser-Audio.
2. Den **Modus** auf **Auto** stellen, um **Martin M1** und **Scottie 1** automatisch zu erkennen. Ein fest gewählter Modus beschränkt den Empfang auf dieses Format. Beim Einstieg in eine laufende Sendung kann der Decoder anhand des Zeilentakts ein Teilbild empfangen.
3. RX2 wie gewohnt grob abstimmen. Zur Feinabstimmung das **Mausrad über dem kleinen SSTV-Wasserfall** verwenden. Bei fokussiertem Wasserfall funktionieren auch **↑** und **↓**. Jeder Schritt ändert ausschließlich RX2 um **10 Hz**. Das laufende Bild bleibt bei kleinen Korrekturen erhalten.

Die gestrichelte Linie markiert den **1200-Hz-Syncton**, das markierte Band rechts davon die **Bildtöne von 1500 bis 2300 Hz**. Beim Abstimmen die Sync-Spur zur gestrichelten Linie schieben. Der angezeigte **AFC-Versatz** gibt die Abweichung des erkannten Synctons von 1200 Hz an. Der Decoder gleicht diesen Versatz intern aus.

## Bild vorbereiten und beschriften

1. Eine Bilddatei auf die linke TX-Fläche ziehen oder die Fläche anklicken und eine Datei auswählen. Die Vorschau zeigt das **320 × 256 Pixel** große Sendebild. Das Seitenverhältnis des Originals bleibt erhalten.
2. Mit **Edit** den Bildeditor öffnen. **Mein Rufzeichen**, **Rufzeichen der Gegenstation** und **QTH-Locator** lassen sich unabhängig im Bild verschieben und formatieren. Die Schriftart, Größe und Fettdruck sind einstellbar. Leere Felder erscheinen ohne Beschriftung.
3. Bis zu fünf Freitexte eingeben. Zum Platzieren eine der Zeilen anklicken und den Text im Bild verschieben. Alle fünf Freitexte verwenden dieselbe Position und Formatierung. Mit **Fertig** schließen und neben **Start** den gewünschten Freitext **1–5** wählen. Die TX-Vorschau aktualisiert sich sofort.

Texte, Positionen, Formatierung und Freitextauswahl bleiben im selben Browser gespeichert. Nach einem Neuladen das Bild erneut auswählen.

## Senden und abbrechen

1. **RX2** als Empfängerpaar auswählen und die **TX2-Frequenz** wie gewohnt einstellen. Bei **Auto** sendet der Encoder in **Martin M1**. Für **Scottie 1** den Modus ausdrücklich auswählen.
2. Unter der TX-Vorschau einen **Pegel** über 0 % einstellen und **Start** drücken. Das angezeigte Bild wird an die Webbridge übertragen und über TX2 gesendet. Währenddessen läuft der Empfang über RX2 weiter.
3. Den Pegel bei Bedarf während der Sendung ändern. Bei **0 %** ist das TX-Audio stumm, der Bildtakt läuft weiter. Mit **Stop** lässt sich die Sendung abbrechen. Auch eine Änderung der TX2-Frequenz beendet eine laufende Sendung.

**Start** erfordert Bedienerrechte, ein geladenes Bild und einen Pegel über 0 %. Wenn ein externes Programm einen aktiven Wiedergabestream zu `toQO100` offen hält, meldet die Webbridge **TX2 ist belegt**. In diesem Fall den Ausgabestream des externen Programms schließen und erneut starten. [RX2/TX2 und virtuelle Audiogeräte](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md)
