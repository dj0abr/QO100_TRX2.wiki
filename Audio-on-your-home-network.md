English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Audio-im-Heimnetz)

## Audio from another device on your home network

The WebGUI needs a secure browser context for microphone access and AudioWorklet
playback. Opening `http://<SBC-IP>:8080/` is insecure by default, even on your own
Wi-Fi. `localhost` always refers to the device running the browser.
[Secure contexts](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts) · [AudioWorklet](https://www.w3.org/TR/webaudio/#dom-baseaudiocontext-audioworklet)

After opening the WebGUI, select **Start audio** or **Audio / Microphone**.
Allow access to use the microphone.

### HTTP exception in Chrome, Brave and Edge

On a trusted home network, the browser can treat the transceiver's address as a
secure context. The connection remains unencrypted.

1. On desktop, open the corresponding page in the address bar. On Android,
   use the same address if the browser offers the flag.

   | Browser | Address |
   | --- | --- |
   | Chrome / Chromium | `chrome://flags/#unsafely-treat-insecure-origin-as-secure` |
   | Brave | `brave://flags/#unsafely-treat-insecure-origin-as-secure` |
   | Microsoft Edge | `edge://flags/#unsafely-treat-insecure-origin-as-secure` |

2. Under **Insecure origins treated as secure**, enter the complete address
   including the scheme and port, such as `http://192.168.10.152:8080`. Replace
   the example IP with your SBC's address.
3. Select **Enabled**, restart the browser using **Relaunch**, then open the
   WebGUI at the address you entered.

[Chromium documentation](https://www.chromium.org/Home/chromium-security/deprecating-powerful-features-on-insecure-origins/) · [Brave documentation](https://github.com/brave/brave-browser/wiki/Brave-Wallet-developer-information) · [Edge documentation](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/OverrideSecurityRestrictionsOnInsecureOrigin)

### HTTP exception in Firefox on desktop

1. Open `about:config` and search for `dom.securecontext.allowlist`.
   If the preference is missing, create it as a **string**.
2. Enter the SBC's IP address or hostname as a **string**, for example
   `192.168.10.152`. Firefox expects just the host, without `http://`, a port
   or a path. The exception applies to all ports on that host. Separate
   multiple hosts with commas. [Firefox source code](https://searchfox.org/firefox-main/source/dom/security/nsMixedContentBlocker.cpp#1213)
3. Reload the page at `http://<SBC-IP>:8080/` and start audio.

For **Safari**, other **browsers on iPhone and iPad**, and the standard release
of **Firefox for Android**, HTTPS is an option within the home network. Access
can stay entirely on the local network.
[WebKit on microphone access](https://bugs.webkit.org/show_bug.cgi?id=252303) · [Mozilla on Firefox for Android](https://support.mozilla.org/en-US/kb/get-familiar-firefox-android)
