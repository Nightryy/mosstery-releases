# Mosstery

Lightweight, modern voice and text chat, with a server you run yourself.

## Client

**[Download for Windows](https://github.com/Nightryy/mosstery-releases/releases/latest)** (10 or 11, 64-bit): the file `Mosstery_…_x64-setup.exe`

The client can also run a server on your computer: choose "Run a server on this computer" on the start screen. The file `Mosstery-with-server_…_x64-setup.exe` has the server part inside, and the ordinary one downloads it when needed.

## Server for Linux

Works around the clock and does not need the client. For Linux (x86-64) with Docker, installed with one command. On Ubuntu, Docker is installed automatically.

```bash
bash <(curl -fsSL https://github.com/Nightryy/mosstery-releases/releases/latest/download/get.sh)
```

To install by hand, download `Mosstery-server_…_linux-x64.tar.gz` from the [latest version](https://github.com/Nightryy/mosstery-releases/releases/latest), copy it to the server and run:

```bash
tar xzf Mosstery-server_*.tar.gz && bash mosstery/install.sh
```

> Mosstery is at an early stage of development and has not had an independent security audit. It is provided "as is", without warranty, and the author is not liable for damages arising from its use, to the extent permitted by law.

## License

Free of charge, closed source. See [LICENSE.txt](LICENSE.txt). This page holds the installers only.
