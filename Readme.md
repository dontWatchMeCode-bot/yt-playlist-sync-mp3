# YT Playlist Sync MP3

Keep a local directory synchronized with a YouTube playlist by downloading new
playlist entries as MP3 files.

The project uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) for playlist and
audio downloads, and FFmpeg for conversion and metadata inspection. It can run
from the published Docker image or as a native Nim executable.

## Docker quick start

### Requirements

- Docker
- Bash and standard Linux command-line tools

Install the wrapper script from a cloned copy of this repository:

```sh
mkdir -p ~/.local/bin
install -m 755 scritps/yt-pl-sync ~/.local/bin/yt-pl-sync
```

Ensure `~/.local/bin` is in your `PATH`, then create or open a directory that
will contain only the playlist's MP3 files:

```sh
mkdir -p ~/Music/my-playlist
cd ~/Music/my-playlist
yt-pl-sync
```

On the first run, enter the playlist URL when prompted. The tool saves it in
`.yt-playlist-sync-mp3.config`, downloads the playlist, and reuses that URL on
future runs.

> [!WARNING]
> Before starting Docker, the wrapper lists all non-MP3 files below the current
> directory, except its configuration file, and offers to delete them. Answer
> `n` unless the directory is dedicated to this tool and those files are safe
> to remove.

- [Install](docs/install.md): run the Docker image directly, or build the native executable.
- [Usage](docs/usage.md): wrapper commands, configuration, synchronization behavior, and troubleshooting.

## License

Licensed under the [MIT License](LICENSE).
