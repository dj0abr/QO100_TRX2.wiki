[English](https://github.com/dj0abr/QO100_TRX2/wiki/RTTY-Transceiver) · Deutsch

# RTTY-Transceiver

Die WebGUI empfängt RTTY über **RX2** und sendet über **TX2**. Das Profil ist **45,45 Baud**, **170 Hz Shift**, **ITA2 mit 5 Datenbits** und **1,5 Stopbits**. Die Töne werden als AFSK über USB übertragen.

## Empfang und Feinabstimmung

1. Oberhalb der Zoom-Kachel **DigiModes → RTTY** auswählen. Empfangene Zeichen erscheinen im **RX-Textfeld**. Der Decoder und der Wasserfall arbeiten auch bei ausgeschalteter Browser-Audiowiedergabe.
2. RX2 auf das Signal abstimmen. Der kleine Wasserfall rechts unter dem TX-Feld zeigt einen **800-Hz-Ausschnitt** des RX2-Zooms mit Linien für **Mark (1.000 Hz)** und **Space (830 Hz)**.
3. Das **Mausrad über dem kleinen Wasserfall** stimmt ausschließlich RX2 um **10 Hz pro Schritt** ab. Bei fokussiertem Wasserfall funktionieren auch **↑** und **↓**. Beide Tonspuren mit den Linien zur Deckung bringen. **Reverse** vertauscht Mark und Space im Empfang.

## Senden und abbrechen

1. Zum Einstellen der Sendefrequenz **RX2** als Empfängerpaar wählen und **TX2** abstimmen. In der RTTY-Ansicht den **TX-Pegel** einstellen.
2. **Start** rechts neben **SEND** drücken. Der Cursor springt in das TX-Textfeld. TX2 sendet nach einem kurzen Mark-Vorlauf wiederholt das Buchstaben-Umschaltzeichen LTRS, solange die Warteschlange leer ist. Diese Diddles machen beide Töne im Wasserfall sichtbar. Beim Tippen reiht die Webbridge die Zeichen zur Übertragung ein. Der Puffer fasst **512 ITA2-Rahmen** einschließlich Umschaltzeichen.
3. Mit **Stop** die Sendung beenden. Dabei verwirft die Webbridge noch gepufferte Zeichen.

Während der RTTY-Sendung bleibt RX2 verfügbar. Du kannst zu RX1 oder in eine andere Monitoransicht wechseln. Auf RX1 steuert **PTT** das SSB-Senden über TX1, während RTTY über TX2 weiterläuft. Zum Beenden der RTTY-Sendung zur RTTY-Ansicht zurückkehren und **Stop** drücken.

Senden erfordert Bedienerrechte. SSTV, RTTY und der externe Audioweg `toQO100` nutzen TX2 exklusiv. Eine Änderung der TX2-Frequenz beendet die laufende RTTY-Sendung. [RX2/TX2 und virtuelle Audiogeräte](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/digital-audio.md)

## Textvorlagen

Mit **EDIT** beide Rufzeichen und bis zu fünf Textvorlagen eingeben. Der Browser speichert die Eingaben und die ausgewählte Nummer.

| Platzhalter | Funktion |
|---|---|
| `%` | Eigenes Rufzeichen |
| `$` | Rufzeichen der Gegenstation |
| `&` | Zeilenumbruch |
| `§` | Beendet die Aussendung nach dem gepufferten Text |

Die Vorlage `$ DE %&TNX FER QSO 73§` sendet die Anrede in der ersten Zeile und `TNX FER QSO 73` in der zweiten. Danach endet die Aussendung. Mit der Auswahlliste **1–5** eine Vorlage wählen und **SEND** drücken. Bei einer mit **Start** geöffneten Sendung reiht **SEND** den Text hinter den bereits gepufferten Zeichen ein. Bei freiem TX2 startet **SEND** eine einzelne Sendung, die nach dem Text endet. **Stop** kann auch diese Sendung abbrechen.

`§` funktioniert auch bei der laufenden Eingabe im TX-Textfeld. Der Text vor `§` wird zusammen mit den bereits gepufferten Zeichen gesendet. Alles hinter `§` entfällt.
