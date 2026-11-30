# MewfyUI

MewfyUI is an iPhone and iPad client for ComfyUI servers you run yourself. Add a server by its
address on your network or VPN, then use that server's own ComfyUI interface with touch, a
hardware keyboard and a pointer. A server can also be set to start over SSH, so connecting
starts ComfyUI there when it isn't running.

- **Support:** open an issue at https://github.com/catblob-hash/MewfyUI/issues
- **Privacy:** see [PRIVACY.md](PRIVACY.md). MewfyUI has no account and no analytics, and only
  connects to the servers you add.

## Getting started

1. On a Mac or PC, start ComfyUI so other devices can reach it, for example
   `python main.py --listen 0.0.0.0`.
2. In MewfyUI tap **+** and enter the computer's address, for example `192.168.1.20:8188`.

Or turn on **Start over SSH** in the server's settings, enter the SSH host, user and the
command that runs ComfyUI, and add this device's public key (shown there) to
`~/.ssh/authorized_keys` on the server.

MewfyUI is an independent app and is not affiliated with Comfy Org.
