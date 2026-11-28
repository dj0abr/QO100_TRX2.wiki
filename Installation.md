English · [Deutsch](https://github.com/dj0abr/QO100_TRX2/wiki/DE-Installation)

## Installation

Open a terminal on the SBC or Linux PC:

On minimal Debian without `sudo`, run `apt update` and `apt install sudo` once as
root, grant the normal user access with `usermod -aG sudo USERNAME`, then log in again.
Run the following steps as that normal user.

```sh
sudo apt update
sudo apt install -y git ca-certificates
git clone https://github.com/dj0abr/QO100_TRX2.git
cd QO100_TRX2
./build_all.sh
```

The script installs the required packages and builds everything. On an SBC, missing libraries are built automatically for its processor.
The script installs dependencies on every build.

The ADI libraries **libiio** and **libad9361** are installed automatically through
the Debian packages `libiio-dev` and `libad9361-dev`; the bundled Pluto driver is
built from source. No separate ADI driver installation is required.
NumPy/SciPy for the decoders and the audio dependencies are included as well.
For RX2/TX2 on a minimal system, the script adds PulseAudio if neither PulseAudio
nor `pipewire-pulse` is present. Existing sound servers are preserved.
After the first installation, log in again and run `./start_all.sh` as the normal
user so that the virtual devices are available in that user's audio session.
Install FLdigi/WSJT-X and a browser separately if needed.

On a minimal system without a desktop, check the audio connection with `pactl info`
before the first start. If the PulseAudio installation added by the script is not
running yet, run `pulseaudio --start` as the normal user, then check `pactl info`
again. No physical sound card is required. Run PulseAudio and the stack as the same
user, without `sudo`.

Without local digital programs, use `./start_all.sh --no-digital-audio`;
browser RX1/TX1 and the three monitoring decoders do not need a sound card in the VM.

### Set up QRZ Logbook

To enable the optional QRZ.com upload, sign in to QRZ and copy the API key for
your chosen logbook. The logbook owner needs an active QRZ subscription at the
XML level or higher for API access. [QRZ Logbook API keys](https://www.qrz.com/docs/logbook30/api)

Run the script from the project directory as the Linux user who runs
`start_all.sh`. Replace the placeholder in the command with your API key.
[Installation script](https://github.com/dj0abr/QO100_TRX2/blob/main/install_qrz_api.sh)

```sh
./install_qrz_api.sh 'YOUR_QRZ_LOGBOOK_API_KEY'
```

The script stores the key in `~/.config/qo100-trx2/qrz.env` with file mode
`600`. Passing a key also replaces a previously saved one. Running
`./install_qrz_api.sh` without an argument creates a template if needed.
Replace the placeholder in a text editor and keep the single quotes.

`./start_all.sh` loads the key automatically the next time it starts. An
existing `QO100_QRZ_API_KEY` environment variable takes precedence. With ADIF
logging enabled, QO100_TRX2 saves new completed FT4 and FT8 QSOs locally before
uploading them to QRZ.
