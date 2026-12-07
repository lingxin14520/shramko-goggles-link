译自英文 README（上游提交 b6a0c0a）；如有出入，以英文原版为准。 [English README](../../README.md)

> 本仓库是上游 [AndriiShramko/shramko-goggles-link](https://github.com/AndriiShramko/shramko-goggles-link) 的**简体中文版（非官方汉化分支）**：界面新增简体中文语言包，本文档为中文说明。程序本身的功能与上游一致，所有改动都只是语言层。

# Shramko Goggles Link（中文版）

> Shramko Goggles Link 是一个独立的、非官方的开源项目。它并非由 DJI（深圳市大疆创新科技有限公司）或其任何关联公司制作、认可、赞助或支持。DJI、DJI Goggles、DJI Goggles 3、DJI Goggles 2、DJI Goggles Integra 和 DJI Goggles N3 是其所有者的商标；此处使用这些名称，仅用于说明本工具适配哪些眼镜。

**通过 USB 线把电脑屏幕投到 DJI Goggles 3 里——在眼镜里飞任何 FPV 模拟器，还带头部追踪。免费、开源。** 不需要 HDMI 输入，不需要采集卡：一个启动器就能把显示器变成眼镜的 USB 显示屏，以 1080p、约 100 fps 推流。

用户部分的其它语言版本：[Français](README.fr.md) · [Nederlands](README.nl.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Español](README.es.md)。

**目前在 DJI Goggles 3 上可用。** 飞手们在固件 01.00.1300、1400 和 1600 上使用它，用的人已经不少。免费、开源。

本程序使用眼镜自带的“服务模式”，往眼镜里放一个小的接收端。关闭程序后，眼镜会自己回到 DJI 界面。[工作原理与注意事项 →](../../docs/warnings.md)

<sub>使用即表示接受使用条款：自由开源软件（AGPL-3.0），按现状提供，风险自负。[条款 →](../../docs/warnings.md#terms-of-use)</sub>

**▶ 下载现成安装包、看它到底做什么 → https://drony-bydgoszcz.flyreelstudio.eu/en/dji-goggles/**

**▶ 看效果——35 秒演示，DJI Goggles 3 接在电脑上：https://youtu.be/kaMC9F0RkKg**

> **状态（v1.6.4；版本说明见 [docs/releases/1.6.4.md](../../docs/releases/1.6.4.md)）：** 在 **DJI Goggles 3** 和 **DJI Goggles Integra** 上实机可用。对已构建安装包在 Goggles 3 上最近一次完整实机检查是 1.6.0 那次（一台机器，固件 01.00.1400，2026-12-05：断电重启后从零开始，窗口 3.8 秒就绪，从“开始”到出画面 29 秒，停止 4.3 秒；同一供电周期内连续多次和两次 5 分钟会话结束后，眼镜都回到了自己的状态）。Integra 用构建好的安装包在我们自己的 Integra 上出过 54-77 fps 的画面，所以它是**受支持**的，不再称“实验性”。**Goggles 2** 仍是**实验性**：窗口只会在勾选风险提示后从“眼镜”页面启动它，我们自己没有验证过。电脑显示器通过 USB 显示在眼镜里，1080p、50 或 100 fps；Goggles 3 有头部追踪，Integra 没有。需要 **Windows 10/11 64 位**，且**不要安装 DJI 软件**；AMD 和 Intel 显卡我们未验证。安装包是一个带版本号的文件：`ShramkoGogglesLink-Setup-1.6.4.exe`。

> **🍎 macOS（非官方移植）：** 现在有 macOS 版本——用 Apple 的硬件编码器把 Mac 屏幕投到 DJI Goggles 3，约 100 fps / 1080p，带头部追踪。安装与用法见 **[mac/README.md](../../mac/README.md)**。在 Apple Silicon（M1 Pro）、macOS 15+、Goggles 3 固件 01.00.1600 上测过。

---

> **社区团队：** macOS、Linux、Goggles 2 和 N3 版本由贡献者共同开发（Integra 自 1.6.1 起受支持；Mac、Linux、N3 和 Goggles 2 通过验证后转正）——[认识团队](../../README.md#build-it-with-us-the-team)，一起加入。
>
> **🤝 用你的 AI 助手一起参与——不需要会编程。** 每个 open issue 都标了级别：[$20 chat 方案](https://github.com/AndriiShramko/shramko-goggles-link/issues?q=is%3Aopen+label%3A%22level%3A+20%24-chat%22)（调研、在你的眼镜上测试、翻译）、[编码 agent 约 $100](https://github.com/AndriiShramko/shramko-goggles-link/issues?q=is%3Aopen+label%3A%22level%3A+agent-100%22)、[顶级方案 agent](https://github.com/AndriiShramko/shramko-goggles-link/issues?q=is%3Aopen+label%3A%22level%3A+agent-200%22)、[pro](https://github.com/AndriiShramko/shramko-goggles-link/issues?q=is%3Aopen+label%3A%22level%3A+pro%22)。每位贡献者都会被署名。从这里开始：**[指南](https://github.com/AndriiShramko/shramko-goggles-link/discussions/55)** 和 [CONTRIBUTING.md](../../CONTRIBUTING.md#start-here-contribute-with-your-ai-agent)。

## 中文版怎么用

![简体中文窗口](zh-window.png)

1. 双击程序，打开窗口后点右上角（或“更多”下的）**语言**，选 **简体中文**。中文 Windows 上首次运行会自动选中简体中文，通常不用手动设置。
2. 窗口里的每一个页面、每一条状态提示都会显示中文。
3. 语言选择保存在程序自己的设置文件里（`%APPDATA%\ShramkoGogglesLink\settings.json` 的 `window.language`），换版本升级不会丢。
4. 汉化只改语言文件 `gui/ui/i18n/zh-Hans.json`，不碰 USB、adb、接收端和编码器，功能行为与上游 1.6.4 完全一致。日志、报告内容、链接和命令名按上游设计保持英文。

## 它能回答的问题

- **怎么把 DJI Goggles 3 当电脑显示器用？** 用 USB 线把眼镜接到电脑，运行 Shramko Goggles Link。它把眼镜变成一个 USB 显示屏，把 Windows 屏幕推流进去——不用 HDMI，不用采集卡。
- **能在 DJI Goggles 3 里飞 FPV 模拟器吗？** 可以。运行你的模拟器（Liftoff、VelociDrone、我们免费的 [ShramkoGSFPV](https://github.com/AndriiShramko/ShramkoGSFPV)，或者屏幕上任何东西），它就会出现在眼镜里，眼镜的头部追踪数据也会回传给模拟器。
- **1080p、约 100 fps、头部追踪转发到 opentrack** —— 这正是本工具今天做的事。
- **需要采集卡或眼镜上的 HDMI 口吗？** 不需要。DJI Goggles 3 没有 HDMI 输入；本程序把硬件编码的 H.264 直接通过 USB 线送进眼镜。
- **能把 Goggles 3 的头部追踪拿出来给 PC 游戏或模拟器用吗？** 可以——眼镜的姿态（yaw/pitch/roll，100 Hz）会发给 opentrack（UDP 4242）。
- **运行需要什么？** Windows 10/11 64 位 + 一根 USB-C 线连 DJI Goggles 3。别的都不需要：不用 DJI Assistant 2，不需要特定显卡。首次运行程序会自己配好 Windows 的 USB 驱动（会弹一次 Windows 确认框）。
- **支持 Integra 或 Goggles 2 吗？** Integra：支持（自 1.6.1 起），我们在自己的 Integra 上跑过（先在眼镜上打开 *更多 > DJI Virtual Flight*；Integra 没有头部追踪）。第一次 Start 如果没画面，按 Stop 再 Start 一次。Goggles 2：仅实验性，我们自己没验证。N3 不支持。
- **为什么电脑在 USB 上根本看不到 Goggles 3？** 通常是眼镜睡着了、关机了，或者先开机后插线——见下面的[“窗口显示正在等待眼镜”](#窗口显示正在等待眼镜)。

## 它做什么

DJI 眼镜没有 HDMI 输入，正常情况下没法把电脑显示器显示在里面。Shramko Goggles Link 把眼镜变成**电脑的 USB 显示屏**：采集屏幕，在你的 GPU 上编码成 H.264（NVENC），通过 USB 线送进眼镜，由眼镜里的硬件解码器显示到镜片上。结果足够飞模拟器：1080p、50 或 100 fps，并把眼镜的头部追踪回传给电脑。我们实测的延迟以及每个数字的含义在 [docs/STATUS.md](../../docs/STATUS.md)。

- **一个启动器，没有手动步骤。** 它通过 USB 识别眼镜型号，自动走对应通道。
- **DJI Goggles 3（实机验证）：** 在眼镜里通过 USB 调试（ADB）root 运行一个接收端；Windows 侧的发送端（`eyepiece-pc`）推 NVENC H.264 和 Eyepiece 协议。root 和注入的进程持续到眼镜关机；程序停止时 SELinux 会恢复为 enforcing（否则会打印恢复步骤）；`/vendor/natartos/` 和 `/data/local/tmp/` 里的文件会保留到执行 `--uninstall`。**绝不写 `/system`。**
- **DJI Goggles Integra（自 1.6.1 起受支持）和 Goggles 2（实验性）：** 走眼镜内置的 *DJI Virtual Flight* 界面；没有头部追踪。
- **头部追踪：** 眼镜姿态（100 Hz）转发到 opentrack（UDP 4242），在模拟器里可以环顾四周。
- **配套的 FPV 模拟器** —— 在眼镜里飞 [ShramkoGSFPV](https://github.com/AndriiShramko/ShramkoGSFPV)。

## 程序窗口（1.6.0 起）

双击打开带图标的窗口。首页只显示你现在能用的东西。页面有：首页、眼镜（按 USB 名称列设备，“下次开始使用”）、360（看 DeoVR 360）、报告问题（发送前先给你看内容）、模拟器、社区、关于。

- **界面语言：** 英语、俄语、乌克兰语、波兰语、土耳其语，以及本中文版新增的**简体中文**。
- **Integra（受支持）与 Goggles 2（实验性）。** 窗口会说明型号，并提示在眼镜上打开“更多 > DJI Virtual Flight”。这两者都不进服务模式、不用 adb。
- **新版本提示。** 只有存在新版本时首页才多一行。检查请求与以前一样是每天一次到 GitHub；不会发送关于你或眼镜的任何信息。
- **指向自家站点的链接**带活动参数（`utm_source=shramko_goggles_link`、页面、按钮、版本），站点统计能看到用户点了哪个按钮。不点就不会发送任何东西。

## 需求

| 需求 | 是否必须 | 说明 |
|---|---|---|
| Windows 10/11，64 位 | 是 | |
| 显卡 | 任意 | 依次尝试：NVIDIA（`h264_nvenc`）、AMD（`h264_amf`）、Intel（`h264_qsv`），最后用处理器（`libx264`，60 fps）。实机测过：NVIDIA 和纯处理器；AMD、Intel 未在真实硬件上验证 |
| DJI Assistant 2 | 否 | 兼容它的旧驱动（`libusb0_dji`）、新驱动（`libusb0_device`，2023-08 之后的 Assistant）以及不安装的情况：不装时首次运行会绑定 Windows 自带的 WinUSB 驱动。开着的 DJI Assistant 2 会被自动关闭，因为它会独占眼镜 |
| **DJI Goggles 3** | **已验证** | 目前唯一在实机上验证可用并稳定运行的眼镜 |
| DJI Goggles Integra | **受支持**（1.6.1） | 用构建好的安装包在我们自己的 Integra 上跑过；没有头部追踪；先在眼镜上打开 *更多 > DJI Virtual Flight* |
| DJI Goggles 2 | 实验性 | 只能在“眼镜”页面勾选风险提示后启动（或 `--experimental-bridge`）；我们未在发布代码上验证；见过固件 01.13.00.00 |
| Android NDK r26+ | 仅构建 | 只有从源码编译眼镜端接收端时才需要（见快速开始） |

## 快速开始

最省事的是从[下载页](https://drony-bydgoszcz.flyreelstudio.eu/en/dji-goggles/)拿**一键安装包**——不需要任何构建工具。它不作为 GitHub Release 发布，而是放在站点上。

**怎么启动：** 下载安装包，安装，双击程序。会打开一个窗口（没有控制台）并引导你：插上眼镜，按 Start。连接过程中会显示当前步骤和秒数；停止后显示“已停止。眼镜已回到它们自己的状态。” 想要控制台就用 `--cli` 或带任意参数启动。

从源码构建并运行：

```bash
# 1. 克隆
git clone https://github.com/AndriiShramko/shramko-goggles-link
cd shramko-goggles-link

# 2. 从源码构建眼镜端接收端（需要 Android NDK r26+）
#    （先拉取固定版本的上游源码：scripts/fetch_upstreams.ps1）
bash goggles-mods/build.sh

# 3. 用 USB 接上 DJI Goggles 3，运行启动器
python shramko_goggles_link.py
```

启动器会识别眼镜、打开 USB 调试通道、安装接收端并开始推流。完整的 agent/开发者流程见 [AGENT_SETUP.md](../../AGENT_SETUP.md)。也可以脱离眼镜单独检查 Windows 发送端：`python eyepiece-pc/selftest.py`。

**眼镜按键**（1.3.1，实验性，默认关闭）：默认接收端不碰眼镜按键，画面期间请别按（DJI 的隐藏菜单仍会收到按键），在电脑窗口上停止。用 `--goggles-buttons` 启动时，接收端会在画面期间接管眼镜按键（5D 无效），按眼镜上的返回键结束画面；眼镜自有界面约 15 秒后回来；再运行一次程序即可显示画面。这些只在电脑上用模拟按键验证过。

**复位：** 眼镜关机再开机即可结束 root 会话；关闭程序，然后运行 `python shramko_goggles_link.py --uninstall` 移除程序放到眼镜上的文件。细节与恢复顺序见 [docs/warnings.md](../../docs/warnings.md#what-stays-and-how-to-remove-it) 与 [SECURITY.md](../../SECURITY.md)。

## 窗口显示“正在等待眼镜”

这说明 Windows 在 USB 上完全看不到眼镜，电脑侧任何程序都改变不了。12 秒后窗口会说明它看到了什么（一个不是眼镜的 DJI 设备、一个 Windows 无法识别的设备、这副眼镜以前在这台电脑上是否用过）以及该怎么办。在真实 DJI Goggles 3 上找到的原因，按出现频率排序：

| 发生了什么 | 电脑看到什么 | 怎么办 |
|---|---|---|
| 眼镜睡着了或关机了。放着不管它会休眠，休眠 10 分钟后关机 | 什么都没有 | 戴上它；如果屏幕还是黑的就开机：按一次电源键，再按住 2 秒 |
| 眼镜在插线**之前**就开机了。这样它的 USB-C 口会停留在给手机用的模式 | 什么都没有，尽管眼镜开着、线也是好的 | 保持线连着，把眼镜关机再开机 |
| 眼镜关机但正在从电脑充电 | 眼镜会被列出，但不回应任何东西 | 开机；窗口会自己继续 |
| 只能充电的线、用了集线器、插头松动 | 什么都没有，或“未知 USB 设备” | 用眼镜原装 USB-C 线，插电脑机身上的口 |

不必按顺序操作：窗口会等待，眼镜一出现就自己继续。拔线或眼镜重启后它也会自己把画面找回来。没有硬件也能读这些提示：`python scripts/simulate_waiting.py`。

## 在眼镜里飞我们免费的 FPV 模拟器

Shramko Goggles Link 是 **ShramkoGSFPV** 的搭档——那是一个免费开源的 FPV 无人机模拟器，可以在真实地点的 3D 高斯泼溅扫描里飞行。把它投到 DJI Goggles 3 上并开启头部追踪，就像用真的 FPV 眼镜一样飞。

- 模拟器 GitHub：<https://github.com/AndriiShramko/ShramkoGSFPV>
- 直接试玩：<https://gsfpv.flyreelstudio.eu>

**相关开源项目（Shramko FPV 家族）：**

- **[Shramko Analog FPV Link](https://github.com/AndriiShramko/shramko-analog-fpv-link)** —— 姊妹项目，研究如何在 DJI Goggles 3 上看**模拟 5.8 GHz FPV** 图传，软件优先，老实说明哪些能做、哪些不能。
- **[ShramkoGSFPV](https://github.com/AndriiShramko/ShramkoGSFPV)** —— 免费开源的浏览器 FPV 模拟器。

## 给开发者和 AI agent

- [docs/ARCHITECTURE.md](../../docs/ARCHITECTURE.md) —— 两条通道、眼镜协议、结构图。
- [docs/STATUS.md](../../docs/STATUS.md) —— 什么能用、什么不能用、下一步。
- [docs/warnings.md](../../docs/warnings.md) —— 工作原理与安全：程序在眼镜上做了什么、哪些文件会留下、怎么移除、验证过的固件、保修、使用条款。
- [THIRD_PARTY.md](../../THIRD_PARTY.md) —— 依赖的开源项目及其许可证。
- [AGENTS.md](../../AGENTS.md)、[AGENT_SETUP.md](../../AGENT_SETUP.md)、[llms.txt](../../llms.txt) —— 给 AI 编码 agent 的地图与配置。
- [SECURITY.md](../../SECURITY.md) —— 漏洞披露、程序改了什么、恢复顺序。
- 界面翻译：`gui/ui/i18n/<语言代码>.json`，规则见 [docs/i18n/TRANSLATE-THE-WINDOW.md](TRANSLATE-THE-WINDOW.md)。

## 作者与合作

**Andrii Shramko** —— 我做了免费的 [ShramkoGSFPV](https://github.com/AndriiShramko/ShramkoGSFPV) FPV 模拟器，并用无人机和 360° 相机把整座城市和建筑扫描成 3D/4D 高斯泼溅。我写这个工具，是因为当时没有任何办法把电脑屏幕（也就是我的模拟器）放进 DJI Goggles 3 里。

- 📅 预约通话：<https://calendar.app.google/Ff729HqGk4RpzPNDA>
- 💼 LinkedIn：<https://www.linkedin.com/in/andrii-shramko/>
- ✉️ 邮箱：zmei116@gmail.com
- 🐙 GitHub：<https://github.com/AndriiShramko>

## 许可证

**AGPL-3.0-or-later。** 本工具使用并修改了 GPL-3.0 与 AGPL-3.0 下的开源项目（见 [THIRD_PARTY.md](../../THIRD_PARTY.md) 与 [NOTICE](../../NOTICE)），因此同样以兼容的 copyleft 许可证开源。ffmpeg（用于采集屏幕并做 NVENC 编码）以**独立程序**方式调用——属于 GPL 意义上的聚合，不链接进本代码。这是一个独立仓库；它不链接进模拟器代码，也不改变模拟器的许可证。使用请引用——见 [CITATION.cff](../../CITATION.cff)。

本程序是 GNU AGPL-3.0-or-later 下的自由软件，在法律允许的范围内**不提供任何担保**（[LICENSE](../../LICENSE) 第 15、16 条）。按现状提供，风险自负；完整条款与程序所做的全部事情见 [docs/warnings.md](../../docs/warnings.md)。此处不排除法律不允许排除的责任。

中文版由 [lingxin14520](https://github.com/lingxin14520) 汉化，同样遵循 AGPL-3.0-or-later。上游项目、作者与全部贡献者的署名全部保留。
