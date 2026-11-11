[English](https://github.com/dj0abr/QO100_TRX2/wiki/Audio-on-your-home-network) · Deutsch

## Audio von einem anderen Gerät im Heimnetz

Das WebGUI benötigt für Mikrofonzugriff und Audiowiedergabe per AudioWorklet
einen sicheren Browser-Kontext. Beim Aufruf über `http://<SBC-IP>:8080/`
fehlt dieser standardmäßig, auch im eigenen WLAN. `localhost` bezeichnet
immer das Gerät, auf dem der Browser läuft. [Sichere Kontexte](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts) · [AudioWorklet](https://www.w3.org/TR/webaudio/#dom-baseaudiocontext-audioworklet)

### HTTPS für Desktop, Android, iPhone und iPad

HTTPS ist die gemeinsame Lösung für Firefox, Safari, Chrome, Brave, Edge und
andere aktuelle Browser.

1. Einen HTTPS-Reverse-Proxy vor die Webbridge setzen. Er muss die Webseite
   und den WebSocket-Endpunkt `/ws` an die Webbridge weiterleiten.
   [Beispiel mit OPNsense](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/webbridge.md#opnsense-und-webseite)
2. Die HTTPS-Adresse im Browser öffnen. Das Zertifikat muss zur aufgerufenen
   Adresse passen und vom Gerät als vertrauenswürdig erkannt werden. Bei einer
   eigenen Zertifizierungsstelle (CA) muss das Gerät dieser CA vertrauen. Auf
   iPhone und iPad muss bei einem manuell installierten CA-Zertifikat zusätzlich
   das volle Vertrauen für TLS aktiviert werden. [Apple-Anleitung](https://support.apple.com/de-de/102390)
3. Im WebGUI **Audio starten** bzw. **Audio / Mikrofon** antippen oder anklicken.
   Für den Mikrofonbetrieb den Zugriff in der Browserabfrage erlauben. Auf
   Mobilgeräten bei Bedarf auch die Mikrofonberechtigung der Browser-App prüfen.

Für **Safari auf dem Mac** sowie **Safari, Chrome, Brave, Firefox und Edge
auf iPhone und iPad** die HTTPS-Adresse verwenden. Die folgenden Desktop- und
Android-Schritte gelten für die jeweils genannten Plattformen. [WebKit zum Mikrofonzugriff](https://bugs.webkit.org/show_bug.cgi?id=252303)

### HTTP-Ausnahme in Chrome, Brave und Edge

Im vertrauenswürdigen Heimnetz kann der Browser die Adresse ausnahmsweise als
sicheren Kontext behandeln. Die Verbindung bleibt unverschlüsselt.

1. Am Desktop die passende Seite in der Adressleiste öffnen. Unter Android
   dieselbe Adresse verwenden, sofern der Browser das Flag anbietet.

   | Browser | Adresse |
   | --- | --- |
   | Chrome / Chromium | `chrome://flags/#unsafely-treat-insecure-origin-as-secure` |
   | Brave | `brave://flags/#unsafely-treat-insecure-origin-as-secure` |
   | Microsoft Edge | `edge://flags/#unsafely-treat-insecure-origin-as-secure` |

2. Bei **Insecure origins treated as secure** die vollständige Adresse mit
   Protokoll und Port eintragen, z. B. `http://192.168.10.152:8080`. Die
   Beispiel-IP durch die IP des eigenen SBC ersetzen.
3. **Enabled** wählen, den Browser mit **Relaunch** neu starten und das WebGUI
   unter der eingetragenen Adresse öffnen. Danach Audio wie oben starten.

Falls das Flag fehlt, die HTTPS-Adresse verwenden.
[Chromium-Dokumentation](https://www.chromium.org/Home/chromium-security/deprecating-powerful-features-on-insecure-origins/) · [Brave-Dokumentation](https://github.com/brave/brave-browser/wiki/Brave-Wallet-developer-information) · [Edge-Dokumentation](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/OverrideSecurityRestrictionsOnInsecureOrigin)

### HTTP-Ausnahme in Firefox am Desktop

1. `about:config` öffnen und nach `dom.securecontext.allowlist` suchen.
   Falls der Eintrag fehlt, ihn als **Zeichenkette** anlegen.
2. Die IP oder den Hostnamen des SBC als **Zeichenkette** eintragen, z. B.
   `192.168.10.152`. Firefox erwartet nur den Host ohne `http://`, Port oder
   Pfad. Die Ausnahme gilt für alle Ports dieses Hosts. Bei mehreren Einträgen
   die Hosts durch Kommas trennen. [Firefox-Quellcode](https://searchfox.org/firefox-main/source/dom/security/nsMixedContentBlocker.cpp#1213)
3. Die Seite unter `http://<SBC-IP>:8080/` neu laden und Audio starten.

Für **Firefox für Android** die HTTPS-Adresse verwenden. Mozilla verweist für
`about:config` auf Firefox Nightly. [Mozilla-Support](https://support.mozilla.org/en-US/kb/get-familiar-firefox-android)
