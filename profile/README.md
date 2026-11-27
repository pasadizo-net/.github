<p align="center">
  <img src="https://raw.githubusercontent.com/pasadizo-net/.github/main/assets/banner.png" alt="Pasadizo, a secret passage for your whole network" width="100%">
</p>

**Pasadizo** ("secret passage" in Spanish) builds tools that carry a whole home or office network through tunnels on lossy, filtered lines: one gateway, every device, no client software.

| Project | What it is |
| --- | --- |
| [pasadizo](https://github.com/pasadizo-net/pasadizo) | A proxy platform derived from sing-box, with a load-balance group, a priority fallback group, several QUIC connections per Hysteria2 exit, a webhook for group changes, fair sharing per client, and Prometheus metrics. |
| [hysteria](https://github.com/pasadizo-net/hysteria) | Hysteria 2 for the gateways' exit servers, with one fix: a UDP session resolves a destination host name once, so HTTP/3 through names works. MIT, like upstream. |
| [homebrew-tap](https://github.com/pasadizo-net/homebrew-tap) | Homebrew formulas: `brew install pasadizo-net/tap/pasadizo`. |

Pasadizo is free software under the GNU GPL, version 3 or later. It is derived from [sing-box](https://github.com/SagerNet/sing-box) and is not affiliated with it or its authors. The Hysteria build is derived from [Hysteria](https://github.com/HyNetworks/hysteria) under its MIT license, and is not affiliated with Hysteria or its authors either.
