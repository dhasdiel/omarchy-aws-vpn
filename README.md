# AWS VPN — Omarchy bar widget

<p>
  <a href="https://omarchy.org/"><img alt="Built for Omarchy" src="https://img.shields.io/badge/built%20for-Omarchy-8aadf4?style=for-the-badge"></a>
  <img alt="Omarchy Quattro" src="https://img.shields.io/badge/Omarchy-Quattro-c6a0f6?style=for-the-badge">
  <img alt="Bar widget" src="https://img.shields.io/badge/kind-bar%20widget-91d7e3?style=for-the-badge">
  <img alt="Widgets category" src="https://img.shields.io/badge/category-Widgets-a6da95?style=for-the-badge">
  <img alt="MIT license" src="https://img.shields.io/badge/license-MIT-f5a97f?style=for-the-badge">
</p>

<p>
  <img alt="Tag: vpn" src="https://img.shields.io/badge/tag-vpn-494d64?style=flat-square">
  <img alt="Tag: bar" src="https://img.shields.io/badge/tag-bar-494d64?style=flat-square">
  <img alt="Tag: quickshell" src="https://img.shields.io/badge/tag-quickshell-494d64?style=flat-square">
</p>

**Plugin ID:** `io.github.dhasdiel.aws-vpn` · **Version:** `1.1.0` · **Marketplace category:** `Widgets` · **Tags:** `vpn`, `bar`, `quickshell`

Bar toggle for an [AWS Client VPN](https://github.com/dhasdiel/aws-vpn)
connection with SAML login, for the Omarchy shell.

- **Left click:** connect / disconnect (SAML login opens in the browser)
- **Right click:** open the OpenVPN log
- Icon is dimmed when off and changes while connecting

## Requirements

- Omarchy shell (Quickshell)
- The [aws-vpn](https://github.com/dhasdiel/aws-vpn) client installed and
  working — the widget shells out to its `vpnctl` script
- `xdg-open` for the browser login and log view

## Install

1. Install the client first and verify it works. Only the fixed commit
   (v1.1.3) is fetched — no branch tip is ever downloaded — see
   [releases](https://github.com/dhasdiel/aws-vpn/releases) for newer tags.
   The chained command stops if the pinned fetch or checkout fails:

   ```sh
   git init ~/aws-vpn &&
     cd ~/aws-vpn &&
     git remote add origin https://github.com/dhasdiel/aws-vpn &&
     git fetch --depth 1 origin c9863e28c6c14aa2ad1ea761e5857b77ff7cd3ad &&
     git checkout --detach c9863e28c6c14aa2ad1ea761e5857b77ff7cd3ad &&
     ./setup.sh <your-profile.ovpn> &&
     ./build.sh &&
     ./install.sh &&
     ./vpnctl status
   ```

2. Install the plugin:

   ```sh
   omarchy plugin add https://github.com/dhasdiel/omarchy-aws-vpn.git --enable
   ```

3. If your aws-vpn clone is not at `~/aws-vpn`, point the widget at its
   `vpnctl`:

   ```sh
   omarchy bar set io.github.dhasdiel.aws-vpn vpnctlPath "$HOME/Projects/aws-vpn/vpnctl"
   ```

   `AWSVPN_VPNCTL=/path/to/vpnctl` in the shell environment also works.

## Remove

```sh
omarchy plugin remove io.github.dhasdiel.aws-vpn --yes
```

To remove the VPN client itself, run `uninstall.sh` in the aws-vpn repo.

## External dependencies

The plugin itself is a thin QML wrapper. Runtime behavior comes from
`vpnctl`, which uses `pkexec`/`polkit`, `python3` (stdlib HTTP server for the
SAML callback), `openssl`, `resolvectl` and `xdg-open`. See the
[aws-vpn README](https://github.com/dhasdiel/aws-vpn#readme) for details and
its security notes.

## License

MIT — see [LICENSE](LICENSE).
