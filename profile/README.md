<p align="center">
  <img src="../assets/banner.png" width="100%" alt="k* Labs banner" />
</p>

# k* Labs

**kstar-labs** 维护一组面向裸机内核的独立 freestanding C 库：从早期启动、
基础类型、内存管理、任务调度和 Linux syscall ABI，到 ext4、lwIP、virtio
驱动 SDK 和可在 x86_64 / AArch64 上运行 BusyBox 的参考内核。

我们的目标不是再做一个完整操作系统，而是把内核拆成边界清楚、可以单独测试
和组合的部件，让每一层都能被理解、替换和复用。

> Small, modular C libraries for bare-metal kernels — boot to Linux ABI
> userspace, filesystems, networking, virtio drivers, and the tooling that
> ties them together.

## 项目

| 仓库 | 说明 |
|---|---|
| [`kb`](https://github.com/kstar-labs/kb) | 早期启动库：统一 boot info、入口、早期调试、CPU bring-up、关机/复位；支持 QEMU x86_64、AArch64 和 RISC-V 64 |
| [`ktypes`](https://github.com/kstar-labs/ktypes) | 共享基础类型和编译器工具宏，不依赖 libc |
| [`kalg`](https://github.com/kstar-labs/kalg) | 基础数据结构与算法：侵入式链表、红黑树、hash、vec、ring、bitset 和 heap；不依赖 `km`/`kt` |
| [`km`](https://github.com/kstar-labs/km) | 内存管理：内存地图、PMM、buddy、slab、页表、MMU/TLB 接口、vmalloc 和页缓存 |
| [`kt`](https://github.com/kstar-labs/kt) | 任务、调度器、锁、等待队列、时间与 SMP 运行时 |
| [`kproc`](https://github.com/kstar-labs/kproc) | Linux 用户态支持：用户地址空间 port、ELF64 装载、初始用户栈、每进程 Linux 状态、fd 表、文件 mmap/mremap |
| [`ks`](https://github.com/kstar-labs/ks) | Linux syscall ABI：分发、用户指针检查、errno、signal/futex 语义和 host ops 边界；`linux-abi-kproc` 分支复用 `kproc` 的每进程状态类型 |
| [`klwext4`](https://github.com/kstar-labs/klwext4) | ext2/3/4 文件系统库：从 lwext4 fork 提取，保留 `ext4_*` API；提供 allocator 和 block ops 两类 host port |
| [`klwip`](https://github.com/kstar-labs/klwip) | lwIP 2.2.0 网络协议栈库：`NO_SYS` IPv4 raw API、loopback、通用 Ethernet netif 适配和 host ops |
| [`kvirtio`](https://github.com/kstar-labs/kvirtio) | virtio 协议/队列核心与 legacy virtio bus（x86 PCI / AArch64 MMIO），基于 `kd` 注册设备 |
| [`kd`](https://github.com/kstar-labs/kd) | 驱动 SDK core：runtime、device/driver/bus、IRQ/DMA/event/worker、net/block class 和 host ops 边界 |
| [`virtio_net`](https://github.com/kstar-labs/virtio_net) | 独立 legacy virtio-net 驱动包，通过 `kd_netdev` 发布网络设备 |
| [`virtio_blk`](https://github.com/kstar-labs/virtio_blk) | 独立 legacy virtio-blk 驱动包，通过 `kd_blkdev` 发布块设备 |
| [`kpm`](https://github.com/kstar-labs/kpm) | k* 的工作区、包管理器和轻量构建驱动：多版本 registry、版本选择、manifest、lockfile、sync、build graph 和 QEMU run |
| [`mykernel`](https://github.com/kstar-labs/mykernel) | x86_64 / AArch64 参考内核：4 CPU、用户态、BusyBox shell、`/mnt` ext4、lwIP 网络和 virtio 驱动包；`linux-abi-kproc` 分支接入 `kproc` |

## 架构关系

```text
mykernel
├─ 设备驱动      kd, kvirtio, virtio_net, virtio_blk
├─ 存储 / 网络   klwext4, klwip
├─ Linux ABI     ks, kproc
└─ 基础运行时    kb, km, kt, kalg, ktypes
                    ↑
                   kpm 管理源码、生成、构建、锁定和运行
```

- `kb` 负责在 loader 之后把 CPU 交给内核，并提供统一的 boot info；
- `ktypes` 是所有库共享的最小基础层；`kalg` 提供不依赖分配器/锁的数据结构；
- `km`、`kt`、`ks`、`kproc` 通过 host port 与具体内核解耦；`ks` 复用 `kproc` 的每进程 Linux 状态类型；
- `klwext4` 和 `klwip` 分别把 ext4 和 lwIP 收敛成带 host ops 的 k* 库；
- `kd` 是驱动 SDK core，`kvirtio` 在其上提供 virtio bus；`virtio_net`/`virtio_blk` 只依赖 `kd` + `kvirtio`；
- `kpm` 负责把独立的 k* 仓库生成、锁定、编译和运行起来，并支持 registry 多版本和显式版本选择。

## 快速开始

```sh
# 安装 kpm 后
git clone https://github.com/kstar-labs/mykernel
cd mykernel
kpm build
kpm run
# 也可以指定 AArch64 target
kpm run --target aarch64-qemu-virt
```

也可以从某个库开始：

```sh
git clone https://github.com/kstar-labs/kb
cd kb
make check
```

每个库的根目录 README 都按「k* 库与 kpm、支持的平台、API、添加新平台与运行测试」
组织，具体契约和测试命令见对应仓库的 `docs/`。

## 设计原则

- **freestanding**：核心不依赖 libc，能在 `-nostdinc -ffreestanding` 环境编译；
- **模块化**：boot、内存、任务、syscall、文件系统、网络、驱动运行时和构建工具分开维护，边界清晰；
- **host port**：架构和内核对象通过 port/ops 注入，核心保持可移植；
- **driver SDK**：驱动只依赖 `kd`/`kvirtio` 等稳定接口，不直接依赖内核私有 API；
- **可复现**：单头生成器 + `kpm` lockfile 固定版本、源码 commit 和产物哈希；
- **platform-first**：QEMU 板级资源集中到 `kb` 的 platform profile 和 transport 层，架构实现留在 `arch/`，运行时不解析 DTS；
- **可测试**：核心编译检查、单头检查、宿主集成测试和 QEMU smoke 测试。

## 参与

欢迎提 issue 和 PR。当前库接口和文档仍在演进，改动前建议先读对应仓库的
README、`docs/` 和契约说明；涉及跨库接口时，优先保持 k* 库之间的边界清楚。
新设备驱动建议作为独立包，基于 `kd`/`kvirtio` 接口实现，并用 class 设备向宿主
暴露 net/block 能力。

## License

大多数 k* 库使用 MIT License；`klwext4` 和 `klwip` 使用 BSD-3-Clause；参考内核
中嵌入的 BusyBox 使用 GPLv2。具体版本和许可证见对应仓库的 `LICENSE`。
