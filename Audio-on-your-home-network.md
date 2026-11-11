English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Audio-im-Heimnetz)

## Audio from another device on your home network

The WebGUI needs a secure browser context for microphone access and AudioWorklet
playback. Opening `http://<SBC-IP>:8080/` is insecure by default, even on your own
Wi-Fi. `localhost` always refers to the device running the browser.
[Secure contexts](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts) · [AudioWorklet](https://www.w3.org/TR/webaudio/#dom-baseaudiocontext-audioworklet)

### HTTPS for desktop, Android, iPhone and iPad

HTTPS is the common solution for Firefox, Safari, Chrome, Brave, Edge and other
current browsers.

1. Put an HTTPS reverse proxy in front of the web bridge. It must forward the
   page and the `/ws` WebSocket endpoint to the web bridge.
   [OPNsense example](https://github.com/dj0abr/QO100_TRX2/blob/main/docs/webbridge.md#opnsense-und-webseite)
2. Open the HTTPS address in the browser. The certificate must match the
   address and be trusted by the device. If you use your own certificate
   authority (CA), the device must trust that CA. On iPhone and iPad, also
   enable full TLS trust for a manually installed CA certificate.
   [Apple instructions](https://support.apple.com/en-us/102390)
3. Click or tap **Start audio** or **Audio / Microphone** in the WebGUI.
   To use the microphone, allow access when the browser prompts. On mobile
   devices, check the browser app's microphone permission if needed.

Use the HTTPS address for **Safari on Mac** and for **Safari, Chrome, Brave,
Firefox and Edge on iPhone and iPad**. The desktop and Android steps below apply
to the platforms listed for each browser. [WebKit on microphone access](https://bugs.webkit.org/show_bug.cgi?id=252303)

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
   WebGUI at the address you entered. Start audio as described above.

If the flag is unavailable, use the HTTPS address.
[Chromium documentation](https://www.chromium.org/Home/chromium-security/deprecating-powerful-features-on-insecure-origins/) · [Brave documentation](https://github.com/brave/brave-browser/wiki/Brave-Wallet-developer-information) · [Edge documentation](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/OverrideSecurityRestrictionsOnInsecureOrigin)

### HTTP exception in Firefox on desktop

1. Open `about:config` and search for `dom.securecontext.allowlist`.
   If the preference is missing, create it as a **string**.
2. Enter the SBC's IP address or hostname as a **string**, for example
   `192.168.10.152`. Firefox expects just the host, without `http://`, a port
   or a path. The exception applies to all ports on that host. Separate
   multiple hosts with commas. [Firefox source code](https://searchfox.org/firefox-main/source/dom/security/nsMixedContentBlocker.cpp#1213)
3. Reload the page at `http://<SBC-IP>:8080/` and start audio.

For **Firefox for Android**, use the HTTPS address. Mozilla points users who
need `about:config` to Firefox Nightly.
[Mozilla support](https://support.mozilla.org/en-US/kb/get-familiar-firefox-android)
