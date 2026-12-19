# TypeBit 文档

[English](https://github.com/blueokanna/TypeBit/wiki/Home) · [项目说明](https://github.com/blueokanna/TypeBit/blob/main/README.zh-CN.md) · [PolyForm Perimeter License 1.0.0](https://github.com/blueokanna/TypeBit/blob/main/LICENSE)

应用通过 `tick` 驱动 `Engine<H>`，通过 `take_events` 读取事件。`Host` 提供 BitTorrent 网络、存储、时钟与随机数。桌面和服务器应用可直接使用 `StdHost`。嵌入式平台可在 `no_std + alloc` 环境中实现 `Host`。

| 文档 | 内容 |
|---|---|
| [快速开始](https://github.com/blueokanna/TypeBit/wiki/Getting-Started-zh-CN) | 绑定监听端口、添加来源、选择文件与恢复下载 |
| [下载格式](https://github.com/blueokanna/TypeBit/wiki/Supported-Formats) | TypeBit 链接、磁力链接、种子文件、直链、Kubo 与互通测试 |
| [引擎 API](https://github.com/blueokanna/TypeBit/wiki/Engine-API-zh-CN) | 任务控制、提供者发现、存储故障、统计与事件 |
| [架构](https://github.com/blueokanna/TypeBit/wiki/Architecture-zh-CN) | 事件循环、调度、分片校验与缓存 |
| [实现 Host](https://github.com/blueokanna/TypeBit/wiki/Implementing-a-Host-zh-CN) | 网络、DNS、HTTP 与文件读写接口 |
| [C ABI](https://github.com/blueokanna/TypeBit/wiki/FFI-Binding-zh-CN) | 头文件、回调生命周期、返回值与二进制事件格式 |
| [性能测量](https://github.com/blueokanna/TypeBit/blob/main/docs/performance.md) | 实测结果、原始数据与复现命令 |
| [发布](https://github.com/blueokanna/TypeBit/wiki/Publishing-zh-CN) | 发布包验证、文档构建与发布流程 |

通过 libp2p 查找提供者时，应用需提供引导节点和运行中的 Tokio 运行时，详见[分布式发现](https://github.com/blueokanna/TypeBit/blob/main/README.zh-CN.md#分布式发现)。`typebit://` 链接也可使用标准 BitTorrent 发现机制或显式指定的节点。
