# TypeBit documentation

[简体中文](https://github.com/blueokanna/TypeBit/wiki/Home-zh-CN) · [README](https://github.com/blueokanna/TypeBit/blob/main/README.md) · [PolyForm Perimeter License 1.0.0](https://github.com/blueokanna/TypeBit/blob/main/LICENSE)

Applications drive `Engine<H>` by calling `tick` and draining `take_events`. `Host` supplies BitTorrent I/O, storage, time and entropy. Desktop and server applications can use `StdHost`. Embedded targets can implement `Host` with `no_std + alloc`.

| Guide | Topics |
|---|---|
| [Getting started](https://github.com/blueokanna/TypeBit/wiki/Getting-Started) | Bind a listener, load a source, select files and resume a transfer |
| [Transfer formats](https://github.com/blueokanna/TypeBit/wiki/Supported-Formats) | TypeBit links, magnets, `.torrent`, direct downloads, Kubo and interoperability tests |
| [Engine API](https://github.com/blueokanna/TypeBit/wiki/Engine-API) | Session control, provider discovery, storage errors, statistics and events |
| [Architecture](https://github.com/blueokanna/TypeBit/wiki/Architecture) | Event loop, scheduling, verification and caching |
| [Implementing a host](https://github.com/blueokanna/TypeBit/wiki/Implementing-a-Host) | Network, DNS, HTTP and file I/O contracts |
| [C ABI](https://github.com/blueokanna/TypeBit/wiki/FFI-Binding) | Header, callback ownership, return values and binary event format |
| [Performance](https://github.com/blueokanna/TypeBit/blob/main/docs/performance.md) | Measured results, raw samples and reproduction commands |
| [Publishing](https://github.com/blueokanna/TypeBit/wiki/Publishing) | Package verification, documentation and release procedure |

For provider discovery over libp2p, see [distributed discovery](https://github.com/blueokanna/TypeBit/blob/main/README.md#distributed-discovery). The application supplies the bootstrap peers and a running Tokio runtime. A `typebit://` link can also use ordinary BitTorrent discovery or an explicit peer.
