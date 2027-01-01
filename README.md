# nv-uefi-unlocker 之 老黄刀法回退器

**被阉割核心单元的 GeForce 正以半速跑 AI——这个工具在驱动加载前把它修复。**

## GTX 16 + RTX 20 + RTX 30 + RTX 40 系列通用的 UEFI 预驱动 NVIDIA GPU 解锁工具 ##

解开 NVIDIA 显卡的 Tensor 计算性能限制。从 U 盘启动，解锁后自动进入 Windows 或 Linux 或任意操作系统，无需刷写 VBIOS；断电后恢复原状。

**实测 FP16 / BF16 / TF32 张量吞吐最高约 2.6× · FP8 最高约 1.9× · 图像 / 视频生成 +14–75% · DirectML 推理算子最高 +94% · LLM 推理 prefill 最高 +19%（decode +5%）· 无 VBIOS 刷写，断电即复原**（增益受功耗墙与精度路径制约——LLM 行为双卡 MoE 实测，非微基准外推）

![开核能力表](media/unlock-capability.png)

*开核能力表——汇总 Issue / Discussion 开核实录与同构工作站卡，按 TPC 粒度枚举可能开出的 SM 数（粗体为实测），条形表示标称 → 可能开出上限。*

![理论解锁上限天梯图](media/tflops-ceiling.svg)

*理论解锁上限天梯图（FP16 · 桌面卡）：FP32/TF32/FP16/BF16/FP8 五个精度页签、含 GTX 9 – RTX 50 桌面/笔记本/专业卡/移动工作站/矿卡/数据中心全量、可切换显示出厂现值。理论标尺与上方实测数字口径不同。*

## 兼容性速览

> 开核兼容性表：各代能开什么、边界在哪（四系均支持笔记本与台式）。

| 系列 · 家族 | 算力速率（SM / Tensor） | 开核（SM / TPC / GPC） | Quadro 硬件图形 | ReBAR / 大 BAR1 |
| --- | --- | --- | --- | --- |
| **GTX 16** · Turing TU116/TU117（含 CMP 30HX）；TU106 版 GTX 1650 `1f0a` 例外 | ✅ 易失 fuse-shadow 清 `OPT_SM_SPEED_SELECT_*`（读回已证；实测吞吐增益待基准量化） | ✅ `tpc_unlock` 回收健康 `[OFF]` TPC（GTX 1650 14→16 SM；1650 SUPER 20→24 SM）；整 GPC 两段式 `gpc_unlock` 为候选；**TU106 版 GTX 1650 `1f0a` 已成功：rc7 整 GPC0 + 全部 TPC 复活 14→36 SM（CUDA 核心 +157%），Tensor/RT 阵列随满血 TU106 恢复（GTX 变 RTX 能力）** | ❌ 不支持（标准流程跳过） | ✅ loader XVE pair（Turing ReBAR，`rebar = auto`） |
| **RTX 20** · Turing TU102/TU104/TU106（含 CMP 40HX/50HX） | ✅ FEAT `SS0/SS1`：FP16·FP32acc 张量半速解除（最高约 2×） | ✅ `tpc_unlock`（2080 Ti 34→36 TPC / 68→72 SM；2060 移动 30→34 SM）；✅ `gpc_unlock` 整 GPC 两段式 FLR（RTX 2060 30→44 SM 首证；其余 TU102/TU106 逐卡候选，无 FLR 卡不适用） | ✅ 默认开启（RTX 2070 OpenGL 路径 26–36×） | ✅ loader XVE pair，BAR1 可扩至 64 GiB |
| **RTX 30** · Ampere GA10x（含 CMP 90HX） | ✅ FEAT `SS0/SS1`：FP16/BF16/TF32 半速解除（最高约 2×） | ❌ 当前无法回收（DSOV 封死 Row-0/1 re-sense；GA102 实验臂无实机成功，现场读回为 `ResenseBlocked`） | ✅ 默认开启（3080 Ti FE 27.95× 等） | ✅ 原生 ReBAR；loader 可放置/扩窗 |
| **RTX 40** · Ada AD10x | ✅ FEAT `SS0/SS1`：FP16/BF16/TF32/FP8 半速解除（最高约 2×） | ⚠️ 仅 plain `[REC]` 切口：系统内 `ssdiag --ovr-race` 三阶段 OVR 复活（4050 20→24 SM、4080 76→80 SM、4090 128→130 SM 等）；`tpc_unlock`/整 GPC 不适用 | ✅ 默认开启（同 30 系寄存器路径；Ada 实测待补） | ✅ 原生 ReBAR；解锁事务后反序 XVE pair（4090 48G 可试 64 GiB 档，受平台窗口约束） |
| Pascal 及更早 / GA100 / Hopper / RTX 50 | ❌ | ❌ | ❌ | — |

**表注**

- **GTX 1650 TU106 版 `1f0a` 的特别说明**：它挂 GTX 16 品牌但使用 RTX 20 系的 **TU106 die**；rc7 `gpc_unlock=all-off` + `tpc_unlock=all-off` 把 GPC0 整组与 5 个额外 TPC 全部复活（14→36 SM，CUDA 核心 **+157%**，3/3 GPC、0 cuts），Turing 每 SM 内的 Tensor 阵列和 1 个 RT core 随之恢复，消费级 GTX 卡首次具备完整 Tensor/RT 硬件能力（stock Tensor 路径实际为死：HMMA 0.79 TFLOPS、FP16 比 FP32 慢 3.3×；解锁后 HMMA 45–61 TFLOPS，Cyberpunk DLSS Transformer2 20.19→71.39 fps，RT Medium 11.87→32.41 fps）。卡仍识别为 4 GB/90 W 的 `10de:1f0a` GTX 1650；只有 TU106 版 1650 含该隐藏硬件，TU116/TU117 确实没有 RT/Tensor。**驱动栈注意**：目前该型号开核后似乎必须使用 GSP 驱动模式，legacy（`EnableGpuFirmware=0`）下 Windows 驱动报代码 43；这不代表 Turing 全系都必须 GSP（TU106 台架 2070 的 legacy 路径已系统内验证可用），代码 43 也不代表这张卡不能开核。
- **RTX 3050A Laptop `28e3` 的特别说明**：它挂 RTX 30 品牌但使用 **Ada AD107 die**（14 SM / 1792 CUDA，满 die 24 SM；RTX 3050A 非 GA10x），标准算力速率 / Quadro / ReBAR 路径按 Ada `ad102` 资产族处理。只读 TPC 扫描为 GPC0 整组 OPT/DEF/CP 关闭（`OPT_GPC_DISABLE=OPT_GPC_DEFECTIVE=GPC_DISABLE_CP=1`）+ GPC1.TPC2 DEF/CP，0 RECONF、0 fuse/OFF、5 个受保护 DEF → **无核心开核候选**（Ada `--ovr-race` 只取消 plain `[REC]`，不适用）。
- 所有解锁状态均易失，每次引导由 loader 重放，完全断电即复原。`tpc_unlock`/`gpc_unlock` 与 ReBAR 等拓扑改动不兼容 S3（S3 恢复不经过 loader），请用 S4 或冷启。
- 算力速率：20/30/40 系解除的是出厂半速的 FP32 累加张量路径；FP16（FP16acc）/INT8/INT16/INT32/FP32/FP64 本为全速，不在解锁范围。CMP 矿卡另有 ÷32 全路钳制（理论上限 32×）。
- 开核只回收健康 `[OFF]` TPC，保留工厂 `[DEF]`/DISABLE_CP；强开 `[DEF]` 会导致驱动崩溃或非法地址错误。40 系 OVR 由系统内 `ssdiag --ovr-race`（Linux `diag-unlock.py --ovr-race`）在驱动启用窗口执行，只能取消 plain `[REC]` 切口，`[OPT]`/`[DEF]`/整 GPC 禁用不可回收。
- 16 系标准流程 = 四门 64 KB 金标 + 易失 fuse-shadow Row-0/1 re-sense + clean post-Gen3 FLR（四门保持 OPEN；Windows 接受由下游 cmp30hx-unlocker 实测打通）；同时清三条 Gen3 禁用影子并应用 XVE/XP Gen3 策略/TLS。CMP 40HX 独立 Gen3 阶段默认关闭、仅离线实现（+2 SM/TPC 扩展延后），CMP 50HX Gen2 为研究档。
- Quadro 默认开启（20/30/40 系；16 系跳过），只影响 `GL_LINE_SMOOTH`、`GL_LIGHT_MODEL_TWO_SIDE`、CAD 线框等特定硬件路径（约 26–39×），不是通用算力提升；`quadro = false` 或 `\tx-no-quadro.txt` 可关闭。
- 不支持族：Pascal 及更早 / GA100 / Hopper / RTX 50。Blackwell（RTX 50）引导链无 SEC2 段，载具不存在。

逐精度理论提升（简单分类口径）：

| 精度档 | 执行单元 | 出货钳制（RTX 20–40） | 理论上限 |
| --- | --- | --- | --- |
| FP16 · BF16 · TF32（FP32 累加张量路径） | 二~四代张量核 | 半速出货 | **2×** |
| FP8（E4M3/E5M2） | 四代张量核（SM89+） | 半速出货 | **2×** |
| FP16（FP16acc）/ INT8 / INT16 / INT32 / FP32 / FP64 | 张量核 / CUDA 核 / FP64 核 | 无（出厂全速） | 1× |

实际倍数受功耗墙、显存带宽与逐 die 分箱制约（典型 1.5–2×，同频归一化贴近 2×）；CMP 矿卡例外（÷32 全路钳制，上限 32×）。

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [nv-uefi-unlocker-x64.7z](../../releases) | Run installer → launch nv-uefi-unlocker |
| **Linux x64** | [nv-uefi-unlocker-Linux-x64.run](../../releases) | `chmod +x` → run installer |

## 开始使用

### 1. 检查前置条件

发布包不附带 NVIDIA 固件，制盘脚本会自动下载指定版本并校验、生成所需文件。

准备一个 FAT32 U 盘，先备份其中的文件。目标机器须使用 UEFI 启动，关闭 Secure Boot，或为 EFI 自签并信任证书。

**Turing 用户（RTX 20 / GTX 16）：** 2.2.0 起默认 small-WPR（960 KiB 堆）**已移除“必须 GSP 模式”的硬前置**——TU106 台架（本机 2070 为显示输出卡）的系统内验证里，legacy（`EnableGpuFirmware=0`，`GSP Firmware: N/A`）与 GSP-ON 两种驱动栈都接受了解锁终态（legacy 下 stock / 六写 pivot 尾 / 纯 pivot 三种载荷终端均可用；GSP 用 pivot 系终端，六写 stocktail 终端勿用）；此前“legacy 初始化 TDR/Code 43”的矩阵全部产生于大 WPR 几何（回归对照用 `tx.ini` 的 `wpr = big`）。

GSP 仍是经过最多实机验证的推荐路径。若选择 GSP，先在目标 Windows 的管理员 PowerShell 运行一次并重启，确认 GSP 固件已运行后再制盘：

```powershell
.\enable-turing-unlock.ps1
```

选择 legacy 可跳过这一步。Linux Turing 目标同理：small-WPR 下 CPU-RM（`NVreg_EnableGpuFirmware=0`）不再是硬前置；仍应检查 RTD3，避免进入系统后掉电丢失解锁。

### 2. 制作启动 U 盘

在**目标机**（要解锁的机器）的解压目录直接运行：脚本自动识别本机显卡代际，只生成并下载对应固件。脚本会在自身目录与其 `EFI/BOOT/` 子目录两处自动寻找 `BOOTX64.EFI`（发布包 zip 是后一种布局，仓库 checkout 是前一种；两处都没有时报错并列出这两个候选路径）。

Windows PowerShell：

```powershell
.\make-usbroot.ps1
```

Linux / WSL / Git Bash：

```bash
bash make-usbroot.sh
```

在另一台机器上制作时显式指定代际：40 系 `-Family 40`，30 系 `30`，20 系 `20`，16 系（GTX 16 / CMP 30HX / `tu11x`）用 `-Family 16`；**一台机器里有多个代际的卡时把代际逗号并列**（如 `-Family 30,40`，只打这两代、不拖无关资产；跨代含 16 系则如 `-Family 16,30,40`）。`-Family all` 覆盖全部四代（`tu10x,tu11x,ga102,ad102`）。漏掉某一代，那张卡启动时会被跳过并在 `loader.log` 里点名。

20 系 TU10x 制盘时可选两套已钉金标：默认 `-Tu10xPayload all-gates` / `--tu10x-payload all-gates`（12 写，含 SS0/SS1、Gen3/TPC/PMGR PLM 门与 WPR2；`tpc_unlock`/`tpc_lock` 必需），或用 `ss` 选历史 2 写保守金标（`FEAT_PLM`+`WPR2_HI`，host 再写 SS0/SS1；不需要任何额外 PLM 门，但不能与 TPC 阶段同用，否则 loader 在事务前拒绝）。选择结果记录在 `nvuu-stick.json` 的 `tu10x_payload`；40 系没有此选项，固定使用 `FEAT_PLM + XVE_PLM + RECONFIG_PLM` 三开门默认金标。

30 系 GA102 制盘时可选两套金标：默认 `-Ga102Payload default` / `--ga102-payload default`（场证 1 写 `2a0aa1f8…`，保持不变），或 `aon-all` 可选 42 写 all-AON 候选金标（SHA-256 `136f4a1d…`，FNV-1a32 `0xeac06958`）：打开 GA102 AON 存活的 FEAT/XVE/XP3G/PTRIM/P2P/PMGR PLM 门并预写 SS0/SS1/Quadro/witness，供 `ecc` / `rebar_cap` / `sriov` 等 opt-in 臂使用；它**不写** SR-IOV/ReBAR/ECC/row-remap 的值，功能仍由 `tx.ini` 显式开启并读回，且 42 写链在硅上仍标 UNPROVEN、先做读回确认；默认保守金标不变。选择结果记录在 `nvuu-stick.json` 的 `ga102_payload`。

Windows 需要 PowerShell 5+；Linux 版需要 glibc ≥ 2.34（如 Ubuntu 22.04+ / Debian 12+）。首次生成需要联网，下载或校验失败时先处理错误，不要换固件版本。

生成的文件位于本地 `usbroot/`，其中已含 `EFI/BOOT/BOOTX64.EFI`，且只包含运行所需的文件。把 `usbroot/` 的**内容**复制到 U 盘根目录即可（不要连目录一起拷成 `U:\usbroot\`）。

```text
U 盘（FAT32）
├── EFI/BOOT/BOOTX64.EFI
└── 固件文件（脚本末尾列出的 .bin 文件）
```

保留脚本生成的 `v67-*.bin` 解锁文件。

**免手动复制（可选）**：生成完成后脚本会探测本机**现有** FAT32 分区并询问是否一键安装——内置盘上**非引导**的数据 FAT32 分区提示"持久化安装"（此后只从主板一次性启动菜单选择该卷引导，无需 U 盘；部分主板不枚举内置盘 FAT 分区，U 盘仍是通用路径），U 盘上的 FAT32 分区提示"安装到 U 盘"。对陌生目标安装只追加文件：同内容文件跳过，同名异内容文件拒绝整个目标并逐个列出；只有盘根 `nvuu-stick.json` 标明是本项目先前安装的布局时才允许原地升级（覆盖旧文件并清理已淘汰的旧配置/中间产物）。绝不创建/调整/格式化分区、绝不写系统 ESP、绝不添加 NVRAM 启动项。

**内置盘持久化注意**：文件会留在内置盘上，拔掉 U 盘不会恢复原状——不再使用时请删除该数据分区上的本工具布局（至少 `EFI/BOOT/BOOTX64.EFI` 与盘根资产）；该 FAT32 分区在系统内可读写、不受完整性保护，勿让不可信用户或程序改动其内容；固件本身可能自动枚举或记住内置 FAT 卷的启动项（工具不写 NVRAM，但无法阻止固件添加），首次使用后请在固件启动菜单/启动顺序中核对并去掉不需要的条目，之后仍只从一次性启动菜单进入；自行缩容系统盘/新建分区前先备份数据并确认 BitLocker 恢复密钥，分区操作由用户自行完成。两处都没有可用目标时会打印两条路线的准备指引。脚本化场景用 `-NoInstallPrompt` / `--no-install-prompt` 跳过询问，或 `-InstallTo D:\` / `--install-to <挂载点>` 指定已存在的目标。

替换已有 `EFI/BOOT/BOOTX64.EFI` 前先备份。不要复制到系统 ESP，也不需要调整永久启动顺序。

不确定机器或驱动状态？先跑一次只读预检：Windows 运行 release 页单独附带的 `ssdiag-x86_64-windows.exe --inventory`（免管理员）。它给出家族准入判定（IN-SCOPE/OUT-OF-SCOPE）和已知风险提示（Secure Boot、Turing GSP 模式、特定驱动族回锁等）。

### 3. 启动并验证

1. 从固件的一次性启动菜单选择 U 盘。
2. 版本屏按 **空格或回车**运行；其他键或 30 秒不操作会中止事务并交回系统引导器。目标 GPU 暂时黑屏或冻结末帧属正常现象。
3. 等待工具完成并自动链回系统，日志在 U 盘根目录 `loader.log`。
4. Windows 下用 release 页**单独附带的** `ssdiag-x86_64-windows.exe` 检查系统内状态，并用相同负载比较解锁前后的性能。Linux 路径见 release 页对应说明。每次冷启动需要重放。

选了 U 盘一闪回到启动菜单（或直接进系统）、盘上没有 `loader.log`，说明 EFI 根本没被执行——此时也没有任何写入；多数是缺 `EFI/BOOT/BOOTX64.EFI` 或 Secure Boot 还开着。

遇到 STOP、异常或黑屏卡死，**同会话不要重试**；完全断电后拔掉 U 盘、不走该一次性启动项（内置盘持久化安装则直接选原系统引导项，或先删除该数据分区上的本工具布局）再检查。

解锁日志全绿、Windows 却起不来（`0xc000009a` 恢复屏）？机制与已默认的修复见交棒前的低位内存说明。

EFI 事务成功、进系统却没有解锁？多数是平台侧的复位或掉电事件，不是驱动在反制。

## 与 nvoc 配合

本工具解除 Tensor 计算性能限制；nvoc 在系统内提供功耗、电压和超频控制，两者可以叠加。

1. 先完成本工具的解锁，在系统内确认状态并记录基准。
2. 选择适用于显卡的 nvoc 控制方式。kmd 功耗墙解锁在移动端可用，10/20 系桌面卡的效果尚待验证；`set-volt-rail-limit` 的电压墙控制适用于 10 系及之后 GPU。
3. 用 cli-stressor-cuda-rs 在相同负载下对比，监控功耗、Hot Spot 和限频原因。

组合后功耗和温度可能大幅超过原厂包络，需自行确认散热与供电余量。

## 安全约束

- 只读链式加载 ESP 的 `\EFI\Microsoft\Boot\bootmgfw.efi`，永不覆写 ESP 任何文件；替换 U 盘 `BOOTX64.EFI` 前先备份。
- 无常驻引导项：只从 U 盘/启动菜单一次性进入，不动 NVRAM BootOrder。
- 每张卡钉死身份：PCI vendor:device + ROM/PROM hash 校验通过才继续；换卡/换 ROM 即拒绝。
- NVIDIA 固件不分发；钉住的下载失败时不得换用其他版本。
- STOP/异常后同会话绝不重试，完全断电后再走正常引导。

## License

GPL-2.0-only
