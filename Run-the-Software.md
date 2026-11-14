English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Software-starten)

## Run the Software

**Raspberry Pi 4:** Run `./start_all.sh` from the project folder on the Pi.
The backend and Web bridge run on the Pi. On another computer on your home
network, open `http://<Pi-IP>:8080/` or the HTTPS reverse-proxy address in the
browser. Use `./start.sh` on more powerful computers, as it also opens a local
browser.

### Startup commands

From the project folder:

```sh
./start_all.sh
```

For the backend and browser on the same computer, use this single command:

```sh
./start.sh
```

This starts the same stack as `start_all.sh` and then opens the default browser
at **http://127.0.0.1:8080/**. A different configured HTTP port is respected.
All `start_all.sh` options, such as `--no-digital-audio`, can also be passed to
`start.sh`. Browser launch uses `xdg-open` (the `xdg-utils` package), falling back
to `gio open`. Leave the terminal open; **Ctrl+C** stops the backend stack.

You can also open the GUI manually in your browser:

- **On the same computer:** <http://localhost:8080/>
- **From another computer:** `http://<SBC-IP>:8080/`, or your HTTPS reverse-proxy address.

**Microphone access and audio playback require a secure browser context:** HTTPS,
`localhost`, or the [browser exception for home networks](https://github.com/dj0abr/QO100_TRX2/wiki/Audio-on-your-home-network).
Leave the terminal open. **Ctrl+C** stops all programs.
