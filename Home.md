# Velvet Onion setup and troubleshooting

Velvet Onion is an open-source remote Firefox workspace for Linux and cloud virtual machines. Docker Compose runs Firefox ESR, Tor and the noVNC desktop gateway. Firefox web requests use Tor SOCKS5 routing for standard websites and v3 onion services.

## Install on a cloud VM

1. Install Docker Engine, Docker Compose 2.33.1 or newer, and OpenSSL on a Linux host.
2. Download the deployment ZIP and checksum from [GitHub Releases](https://github.com/itspsr/velvet-onion/releases/tag/v0.1.0). Run `sha256sum -c SHA256SUMS.txt` beside the ZIP, then extract it.
3. Follow the [README quick start](https://github.com/itspsr/velvet-onion#quick-start) to create the password and build the Compose stack. The gateway listens on the server loopback address. Open it through an SSH tunnel from your computer.
4. Sign in, select **Connect**, then select **Check Tor** inside the desktop workspace.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The gateway does not load | Confirm `docker compose ps` shows the gateway running and that your SSH tunnel forwards local port 8080. |
| The desktop fails to connect | Inspect `docker compose logs browser gateway`. For an HTTPS reverse proxy, preserve the host and WebSocket upgrade headers. |
| Websites and onion services fail to load | Inspect `docker compose logs tor` for bootstrap status. Run `bash smoke-test.sh velvet` after bootstrap. |
| You need a clean desktop | `docker compose up -d --force-recreate browser` clears the temporary browser profile and downloads. |

Every signed-in client shares one desktop. The host operator can observe the remote session. Velvet Onion uses Firefox ESR and lacks the official Tor Browser fingerprinting protections. For sensitive browsing, use the [official Tor Browser](https://www.torproject.org/download/) on a trusted device.