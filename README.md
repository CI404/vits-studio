## 技术文章

- [为鸿蒙生态补一块砖：端侧语音合成全链路实践](https://github.com/CI404/vits-studio-harmony/blob/main/docs/ARTICLE_HarmonyOS%E7%AB%AF%E4%BE%A7TTS.md) —— 8 个端侧工程坑的完整记录（NAPI 死锁、add_blank、NonZero/GatherND、分档、G2P、时长头、NPU 实测）

---
# VITS Studio · 从经典 VITS 到现代端到端角色语音合成

> 把 2021 年的经典 VITS（22.05 kHz / MoeGoe 推理）角色模型，升级为现代 **GPT-SoVITS v2Pro** 模型，
> 并交付两条推理路径：**Windows 桌面应用** 与 **鸿蒙（HarmonyOS）端上离线推理**。

本仓库是 **总览仓库（parent）**：只放跨项目文档、知识库、交付清单与工具索引。
可执行代码与工程细节在两个 **git submodule** 子仓库里。

> **模型权重不在任何仓库内。** 见 [模型资产放哪里](#模型资产放哪里)。

> **想直接下载构建产物？** → [鸿蒙端 Release v0.1.0（无签名 HAP）](https://github.com/CI404/vits-studio-harmony/releases/tag/v0.1.0) · [桌面端 Release v0.1.0（Windows 整包）](https://github.com/CI404/vits-studio-desktop/releases/tag/v0.1.0)

---

## 1. 三个仓库的关系

```text
                        ┌─────────────────────────────────────────┐
                        │  vits-studio          ← 你在这里         │
                        │  总览：交付清单 / 知识库 / 目录地图 / 工具索引 │
                        └───────────────┬─────────────────────────┘
                                        │  git submodule
              ┌─────────────────────────┴──────────────────────────┐
              ▼                                                    ▼
  ┌───────────────────────────────┐                   ┌───────────────────────────────┐
  │ vits-studio-desktop           │                   │ vits-studio-harmony           │
  │ Windows 桌面端                 │                   │ 鸿蒙端（手机 / 平板）           │
  │                               │                   │                               │
  │  pywebview 原生窗口            │                   │  ArkTS UI (pages/Index.ets)   │
  │        ↕ HTTP (127.0.0.1)     │                   │        ↕                      │
  │  FastAPI 后端 (backend/)       │  ← 同一套模型的  │  端上推理  NAPI(C++) / ORT     │
  │        ↕ 串行加锁              │    另一种端上格式 →│        ↕                      │
  │  GPT-SoVITS v1/v2/v2Pro       │                   │  经典 VITS text2mel+mel2wav   │
  │  零样本 TTS（需本机 GPU/Python）│                   │  端上 G2P（中 / 日）           │
  └───────────────────────────────┘                   └───────────────────────────────┘
              │                                                    │
              └────────────────┬───────────────────────────────────┘
                               ▼
              ┌─────────────────────────────────────┐
              │  模型资产（不在任何仓库里）            │
              │  GPT-SoVITS 权重 · 端上 .ms/.onnx 包 │
              └─────────────────────────────────────┘
```

两条路径的取舍（详见 `vits-studio-harmony/docs/ARCHITECTURE.md`）：

| | 桌面端 | 鸿蒙端 |
|---|---|---|
| 模型 | **GPT-SoVITS v1 / v2 / v2Pro / v2ProPlus**（零样本，音质现代） | **经典 VITS 22.05 kHz**（纯前馈，两个 ONNX/mslite 图） |
| 为什么 | 有 GPU、有 Python、有 BERT，能跑自回归 s1 + s2 | 端上没有 651 MB BERT，也没有跑几十步自回归解码的算力预算 |
| 依赖 | 本机 Python 环境 + torch(CUDA) + GPT-SoVITS 仓库 | 只有 App + 端上模型包（约 120–200 MB / 角色） |
| 联网 | **不需要**（全程 127.0.0.1） | **不需要**（离线） |

---

## 2. 目录结构

```text
vits-studio/                      本仓库（总览）
├── README.md                      ← 本文件
├── LICENSE                        MIT（仅覆盖本仓库文本/代码）
├── NOTICE.md                      版权与用途声明（模型权重不属于本仓库）
├── .gitmodules                    两个子仓库的挂载点
├── docs/
│   ├── DELIVERY.md                交付清单：有什么 / 在哪 / 怎么验 / 缺什么
│   ├── KNOWLEDGE.md               跨项目技术结论 131 条（每条带报错原文与出处）
│   ├── PROJECT_MAP.md             目录地图 + 文档索引 + 环境速查
│   └── TOOLS_INDEX.md             工具索引：每个脚本干什么、怎么调
├── vits-studio-desktop/           子模块 ①：桌面端
└── vits-studio-harmony/           子模块 ②：鸿蒙端
```

---

## 3. 快速开始

### 3.1 克隆（带子模块）

```powershell
git clone --recurse-submodules https://github.com/<GITHUB_USER>/vits-studio.git
cd vits-studio
```

已经 clone 过但子模块是空目录：

```powershell
git submodule update --init --recursive
```

> 本 README 用 `<GITHUB_USER>` 占位以保持文档脱敏；
> **实际的账号名以 `.gitmodules` 里的 URL 为准**（或直接看 `git submodule status`）。

### 3.2 一页速览

| 我想…… | 去哪里 |
|---|---|
| 双击就用，输入文字出 WAV | [`vits-studio-desktop/README.md`](vits-studio-desktop/README.md) |
| 看接口契约、写自己的前端 | [`vits-studio-desktop/docs/API.md`](vits-studio-desktop/docs/API.md) |
| 往应用里加一个自己的模型 | [`vits-studio-desktop/docs/ADD_MODEL.md`](vits-studio-desktop/docs/ADD_MODEL.md) |
| 在鸿蒙手机上离线跑 | [`vits-studio-harmony/README.md`](vits-studio-harmony/README.md) |
| 看端上为什么这么设计（含实测 RTF、NPU 证伪） | [`vits-studio-harmony/docs/ARCHITECTURE.md`](vits-studio-harmony/docs/ARCHITECTURE.md) |
| 接手 / 验收这个工程 | [`docs/DELIVERY.md`](docs/DELIVERY.md) |
| 抄一条别人踩过的坑 | [`docs/KNOWLEDGE.md`](docs/KNOWLEDGE.md) |

### 3.3 最短验证路径（两条链各一条命令）

```powershell
# ── 桌面：起后端 → 健康检查 → 合成一句
<PYTHON> vits-studio-desktop\backend\server.py --port 7788 --models "<MODELS_DIR>\models_out"
curl.exe http://127.0.0.1:7788/api/health

# ── 鸿蒙：装 HAP → 启动 → 看 hilog 里的 SYNTH OK
hdc install -r path\to\entry-default-signed.hap
hdc shell hilog | Select-String "SYNTH OK"
```

完整参数、模型目录布局、验收口径见子仓库 README 与 `docs/DELIVERY.md`。

---

## 4. 模型资产放哪里

**三个仓库都不含任何模型权重**（`*.pth / *.ckpt / *.ms / *.onnx / *.npz / *.npy` 一律被 `.gitignore` 排除）。
原因：体积（单模型 100–300 MB）、许可以及角色音色的版权归属（见 [`NOTICE.md`](NOTICE.md)）。

你需要的模型在运行时按下面两种目录布局放：

```text
# ① 桌面端：GPT-SoVITS 模型（目录即模型）
<MODELS_DIR>/models_out/
└── <model_id>/
    ├── model.json          元数据（id / name / version / speaker / 参考音）
    ├── *.pth                SoVITS 权重（v2Pro / v2ProPlus）
    ├── *.ckpt               GPT 权重
    ├── ref.wav              参考音（3–10 s）
    └── ref.txt              参考音文本（必须与 ref.wav 严格一致）

# ② 鸿蒙端：端上模型包（一个角色一个 zip，解压后即模型目录）
<端上模型包>/
├── model.json              端上清单：符号表 / 分档 / 必需文件
├── text2mel.ms  (或 .onnx)
├── dur.ms
├── mel2wav.t128.ms / t256.ms / t512.ms / t1024.ms
└── g2p 表（可选，缺省用 App 内置）
```

- 桌面端的模型路径通过 `config.json` 的 `models_dir` 或环境变量 `VITS_MODELS`（`;` 分隔多目录）指定。
- 端上模型包由 `vits-studio-harmony/tools/make_ondevice_model.py` 生成（从经典 VITS 目录或已导出的 ONNX 打包），
  再在手机上用「导入模型」文件选择器装入 —— **不需要重新编译 App**。

---

## 5. 已验证的能力（2026-11-26 实测）

### 桌面端

| 模型 | 版本 | 语言 | CER | 输出 |
|---|---|---|---|---|
| HK416 | 1.2.0 | ja | 0.120 | 32 kHz |
| Tong | 1.1.0 | ja / zh | 0.153（中 0.178） | 32 kHz |
| xya | 1.0.1 | ja | 0.109 | 32 kHz |

- 双击启动 → 原生窗口（pywebview / Edge WebView2），全程不出现命令行与浏览器地址栏；
- 12 GB 显存下**同一时刻只驻留一个模型**，推理串行排队，换模型约 15 s 重载；
- 首次合成约 15 s（加载）+ 5.25 s（12 字单句），之后每句 1–5 s；
- 生成 / 播放 / 下载 WAV / 历史 / 「导出到手机」端上模型包，均走本机 HTTP，不出网。

### 鸿蒙端

- 真机（HOP-AL10 / API 26 / arm64-v8a / 16 GB）**离线合成跑通**，hilog 有 `SYNTH OK`；
- 端上 G2P：中文与桌面对齐率 **99.55%**、日文 **99.24%**（真机不一致率分别 0.45% / 0.76%）；
- 支持「导入别人的模型」：文件选择器装 zip → 列表 / 切换 / 合成 / 删除，无需重编 App；
- 长文本分句、分档 mel2wav、语言时长头、进度与取消都有回归记录（见 `docs/REGRESSION.md`）。

### 已被证伪（省你时间）

| 结论 | 依据 |
|---|---|
| 麒麟设备 **NPU 跑 VITS**：MindSpore Lite NNRT delegate、NNRt 直连两条路线都拿不到硬件 | `vits-studio-harmony/docs/NPU_PROBE.md` |
| **int8 动态量化**在 ONNX Runtime Web(WASM) 上不可用（缺 `ConvInteger` 内核） | `vits-studio-harmony/docs/ARCHITECTURE.md` §1 |
| 端上跑 **GPT-SoVITS v2Pro** 不现实（需 651 MB BERT + 自回归 GPT + hubert） | 同上 §2 |

---

## 6. 限制与已知问题

1. **不含模型**，克隆下来是「引擎 + 文档」，没有权重无法直接出声。
2. 桌面端**只在 Windows** 上验证（依赖 pywebview / Edge WebView2、`CREATE_NO_WINDOW` 与 `ctypes.windll`）。
3. 桌面 EXE 不含 Python、torch、GPT-SoVITS 仓库；仍需本机环境（见子仓库 README「前提」）。
4. 鸿蒙端只支持**经典 VITS**；英文 G2P 未实现（中 / 日可用）。
5. 鸿蒙工程路径**不能含中文**（hvigor 限制），需要复制到 ASCII 路径再构建，见 `docs/DEPLOY.md`。
6. 社区模型「能加载」不等于「有授权」，各模型许可请自行确认。
7. 文档中出现的 `<PROJECT_ROOT>` / `<VITS_ENV>` / `<BUILD_DIR>` / `<USER>` / `<DEVICE_SN>` / `<LAN_IP>` /
   `<OTHER_PROJECT>` / `<SIGNING_MATERIAL>` 是**脱敏占位符**，替换成你自己的路径 / 账号即可。

---

## 7. 许可与用途

- 本仓库与两个子仓库的**代码**：MIT，见 [`LICENSE`](LICENSE)。
- **模型权重、训练数据、角色音色不属于本仓库**，权利归各自所有者；
  本工程**仅用于个人研究与学习**，不得商用、不得二次分发角色音色。详见 [`NOTICE.md`](NOTICE.md)。
