<h1>
  <img src="favicon.svg" width="56" height="56" alt="">
  <img src=".github/wordmark.svg" width="207" height="56" alt="bTorrent">
</h1>

We're designing **bTorrent** from the ground up to be the world's fastest BitTorrent library and headless client. Both will be memory-safe and written entirely in [Blood](https://blood-lang.org/).

## Project goals

- **Beat hand-tuned clients out of the box.** Use one set of adaptive defaults for fast downloads, racing, and long-term seeding.
- **Scale with your hardware.** Get the most out of an old home PC, a 40 Gbit/s seedbox, or a petabyte archive.
- **Optimize for the whole swarm.** Help more peers finish downloads sooner and keep rare torrents available even when busy swarms compete for bandwidth.
- **Work across the BitTorrent network.** Support v1, v2, and hybrid torrents on public and private trackers with strict privacy and accurate accounting.
- **Give developers the full BitTorrent engine.** Build the headless client on the same public API available to every application.

We're exploring ways to steer requests toward cached pieces with [BitTorrent's Fast Extension](https://www.bittorrent.org/beps/bep_0006.html) and connect more peers directly through better [NAT traversal](https://www.bittorrent.org/beps/bep_0055.html).

bTorrent is in early design. [Join us on Discord](https://discord.gg/xWMSfJXyTa) to help shape it.
