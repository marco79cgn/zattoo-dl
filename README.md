# zattoo-dl

A tool for browsing and downloading personal Zattoo recordings, with a command-line interface (CLI) and an optional browser-based Python GUI.

### Option A: Browser GUI

<img src="https://github.com/user-attachments/assets/858d0c9d-535f-4242-942e-1a85b72568ab" width="850" alt="Zattoo-DL Python GUI"/>

The GUI provides a visual recording library with thumbnails, channel logos, title and episode filtering, pagination, and a download queue with progress, speed and estimated remaining time. Recordings can be downloaded locally or opened using Downie, MeTube or VLC, where configured.

### Requirements

- Python 3 (standard library only; no additional Python packages required)
- `streamlink` and `ffmpeg` for local single-audio downloads
- `yt-dlp` and `ffmpeg` for multiple audio tracks and optional embedded subtitles
- A web browser and a Zattoo account

On macOS, using Homebrew:

```sh
brew install python streamlink ffmpeg yt-dlp
```

### Start the GUI

```sh
git clone https://github.com/marco79cgn/zattoo-dl.git
cd zattoo-dl
python3 zattoo-gui.py
```

Keep the frontend directory supplied with the repository alongside the Python script. The application opens in your browser automatically. Sign in with your Zattoo account. Press Ctrl+C in the terminal to stop the server.

Optional arguments:

| Argument | Description |
|---|---|
| `--port 8080` | Use a custom HTTP port |
| `--no-browser` | Do not open the browser automatically |
| `-o /path/to/recordings` | Set the download directory (a saved GUI override takes precedence) |
| `--bind 0.0.0.0` | Listen on all network interfaces; use only on trusted networks or behind a secured reverse proxy |

The GUI shares the cookie file and default `output/` directory with the CLI. Local downloads use DASH, with four parallel segment downloads in Streamlink or eight concurrent fragments in yt-dlp. Audio and video are remuxed into MP4 without re-encoding.

## Option B: Command-line interface (CLI)

<img src="https://github.com/user-attachments/assets/2b21c5ac-26a3-45ba-953f-07905565851a" width="850"/>

### Docker

Clone the repository and build the image:

```sh
git clone https://github.com/marco79cgn/zattoo-dl.git
cd zattoo-dl
docker build -t zattoo-dl .
```

Run the container:

```sh
docker run --rm -it -v "$(pwd)":/data zattoo-dl -u 'username' -p 'password'
```

Mount an existing host directory at `/data` inside the container. On Windows, specify an absolute path instead of `$(pwd)`.

| Platform | Volume mapping |
|---|---|
| Linux/macOS | `$(pwd):/data` |
| Linux/macOS | `/Users/marco/zattoo:/data` |
| Windows | `C:\Users\marco\zattoo:/data` |

### CLI parameters

| Parameter | Short | Description | Example | Default / required |
|---|---|---|---|---|
| `--username` | `-u` | Zattoo username | `-u "user@example.com"` | Required |
| `--password` | `-p` | Zattoo password | `-p "mypassword"` | Required |
| `--filter` | `-f` | Case-insensitive title or episode filter | `-f "Tagesschau"` | No filter |
| `--bilingual` | `-b` | Download multiple audio streams | `-b` | Disabled |
| `--external-dl` | `-e` | Forward downloads to MeTube | `-e "192.168.178.14:8086"` | Local download |
| `--limit-results` | `-l` | Limit results; negative values select the last n recordings | `-l 10` or `-l -10` | All recordings |
| `--output-dir` | `-o` | Download directory; also supports `ZATTOO_DL_OUTPUT_DIR` | `-o /Volumes/media/zattoo` | `./output` |

The default local CLI download uses FFmpeg for one video and one audio stream. The bilingual mode uses yt-dlp to download separate streams and multiplex them, including optional subtitles. Limit concurrent MeTube jobs to the number of simultaneous streams permitted by your Zattoo subscription.

### Optional: pre-built GitHub Docker image

```sh
docker run --rm -it -v "$(pwd)":/data ghcr.io/marco79cgn/zattoo-dl -u 'username' -p 'password'
```

### Optional: native CLI (macOS & Linux)

Install `curl`, `ffmpeg`, `yt-dlp`, `jq` and GNU command-line tools (echo, grep, awk and sed). Run the shell script from the repository directory:

```sh
bash zattoo-dl.sh -u 'username' -p 'password'
```
