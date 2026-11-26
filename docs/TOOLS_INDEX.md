# 工具索引（TOOLS_INDEX）

> 一句话用途 + 在哪 + 怎么调。所有脚本都以**仓库根为工作目录**举例，
> 路径里的 `<PROJECT_ROOT>` / `<VITS_ENV>` / `<BUILD_DIR>` / `<DEVICE_SN>` 是脱敏占位符，替换成你自己的。

---

## 0. 你要做的事 → 用哪个

| 目标 | 命令 | 所在仓库 |
|---|---|---|
| 桌面端一键出 EXE | `powershell -File build_exe.ps1` | `vits-studio-desktop` |
| 只起桌面后端（调试 / 手机联调） | `python backend\server.py --port 7788 --models <MODELS_DIR>` | `vits-studio-desktop` |
| 往桌面端加一个模型 | 见 `docs/ADD_MODEL.md`；辅助脚本 `tools/install_community_model.py` | `vits-studio-desktop` |
| 把经典 VITS 打成**端上模型包** | `python tools\make_ondevice_model.py ...` | `vits-studio-harmony` |
| 构建 HAP | `powershell -File tools\build.ps1` | `vits-studio-harmony` |
| 装到真机 / 取证据 | `tools\dev.ps1`、`tools\dev22.ps1`、`tools\run22.ps1` | `vits-studio-harmony` |
| 桌面浏览器先验证 WASM 链路 | `python tools\serve.py 8765` | `vits-studio-harmony` |
| 重建端上 G2P 词典 | `python tools\g2p_kanji_build.py`、`python tools\g2p_export.py` | `vits-studio-harmony` |
| 体检 / 回归 | `tools\g2p_consistency.py`、`tools\compare_frames.py`、`tools\wav_check.py` | `vits-studio-harmony` |

---

## 1. 桌面端（`vits-studio-desktop`）

| 文件 | 用途 |
|---|---|
| `desktop.py` | 启动器：`pywebview` 原生窗口 + 以子进程拉起 FastAPI（127.0.0.1 随机端口），关窗即退出 |
| `build_exe.ps1` | PyInstaller onedir 打包 → `dist\VITS Studio\VITS Studio.exe` |
| `config.example.json` | 可选的 `config.json` 样例（覆盖 python / models_dir 默认值） |
| `backend\server.py` | FastAPI 路由层：`/api/health`、`/api/models*`、`/api/tts`、`/api/audio/*`、`/api/ondevice/*`、`/api/shutdown` |
| `backend\engine.py` | 推理引擎：GPU 单模型驻留、串行加锁、调 GPT-SoVITS |
| `backend\registry.py` | 模型发现：扫描模型目录、读/补 `model.json`、识别 v1/v2/v2Pro/v2ProPlus |
| `backend\installer.py` | 模型安装/删除（本地目录、社区包） |
| `backend\ondevice.py` | 「导出到手机」：把桌面模型转成鸿蒙端上模型包 |
| `backend\_stubs\*.py` | 无 GUI / 无重依赖环境下的可选依赖桩（gradio / opencc / jieba_fast / cached_path） |
| `tools\install_community_model.py` | 命令行安装社区模型（不经过 UI） |
| `tools\ondevice_ui_smoke.mjs` | 端上导出面板的 UI 冒烟脚本（Node + CDP） |
| `web\index.html` `web\app.js` `web\style.css` | 单页前端（模型卡片、合成、历史、播放、下载、端上导出） |

---

## 2. 鸿蒙端（`vits-studio-harmony`）

### 2.1 构建 / 部署 / 取证据

| 文件 | 用途 |
|---|---|
| `tools\build.ps1` | 调 hvigor 出 debug HAP（自动设 `DEVECO_SDK_HOME` / `NODE_HOME`） |
| `tools\serve.py` | 桌面端 WASM 验证服务（静态 + COOP/COEP + `/save` 回传）；服务的 `web/` 目录未随仓库发布 |
| `tools\sign_hap.py` | 用 OpenHarmony 工具链对 HAP 签名（**需你自己的证书**，仓库不含任何签名材料） |
| `tools\verify_device.py` | 装机后自检：版本、模型列表、hilog 关键行 |
| `tools\dev.ps1` / `dev22.ps1` | 真机操作函数库（Tap / Swipe / Shot / hilog / 拉 wav），供验收脚本 `. ` 引用 |
| `tools\run22.ps1` | 跑一条验收用例（选模型 → 语言 → 清空 → 输入 → 合成 → 取证） |
| `tools\make_evidence.py` | 汇总一次验收的证据目录（截图 + wav + 日志 → 报告） |
| `tools\wav_check.py` / `tools\wav_stream_check.mjs` | 校验 WAV 头 / 时长 / 流式拼接 |
| `tools\dur22_report.py` / `tools\g2p19_report.py` | 把一次批量验收结果汇总成 Markdown 表格 |

### 2.2 端上模型打包（经典 VITS → .ms / .onnx）

| 文件 | 用途 |
|---|---|
| `tools\make_ondevice_model.py` | **主入口**：从 VITS 目录或已导出 ONNX 打包成端上模型包（含 `model.json`） |
| `tools\export_text2mel_static.py` | 把 text2mel 重导出为「无 NonZero / GatherND」的静态图（`dur` 作为运行时输入） |
| `tools\export_dur_model.py` / `tools\dur_build.py` | teacher 逐 token 时长导出（替代端上跑 duration predictor） |
| `tools\fill_optional_inputs.py` | 补齐可选输入的默认值，便于固定 shape |
| `tools\rewrite_int64_inputs.py` / `tools\rewrite_pow_to_mul.py` | 图改写：int64 输入、Pow → Mul（mslite 兼容） |
| `tools\bake_scalars.py` | 把标量常量烘焙进图，减少动态输入 |
| `tools\install_builtin_dur.py` / `tools\make_dur_fixed.py` | 把内置时长表 / 固定时长写进包 |
| `tools\make_degraded_pack.py` | 造一个「降级包」用于测容错路径 |
| `tools\prepare_rawfile.py` | 把模型包铺进 `app/entry/src/main/resources/rawfile/models/` |
| `tools\train_dur_head.py` | 训练轻量时长头（实验用） |
| `tools\pe_exports.py` / `pe_imports.py` | Windows PE 导出/导入表检查（排查原生库依赖） |

### 2.3 G2P（文本 → 音素）

| 文件 | 用途 |
|---|---|
| `tools\g2p_export.py` | 从 pypinyin / opencc 导出「汉字→拼音」等端上字典 |
| `tools\g2p_kanji_build.py` | 构建**日文汉字读音表** `rawfile/g2p/ja_kanji.json`（MeCab/IPADIC 派生，未入库，见下节） |
| `tools\g2p_joyo.txt` | 常用漢字表（`g2p_kanji_build.py` 的输入之一） |
| `tools\g2p_ref.py` | 桌面参考实现（真值），供端上对拍 |
| `tools\g2p_consistency.py` | 端上 vs 桌面 G2P 一致性统计 |
| `tools\g2p_node.mjs` / `g2p_pack_node.mjs` / `g2p_kanji_node.mjs` / `g2p_eval.mjs` | Node 侧跑同一套 ArkTS 逻辑做快速迭代 |
| `tools\g2p_corpus.json` / `g2p_kanji_corpus.json` / `g2p_joyo.txt` | 对拍语料（中日文） |
| `tools\g2p_*_arkts_out.json` | ArkTS 侧产出快照（回归基线） |
| `tools\g2p_dur_eval.py` / `g2p_dur_exp.py` / `g2p_dur_study.py` / `g2p_dur_tune.py` / `g2p_make_dur_corpus.py` | 时长头实验：语料生成、评估、调参 |
| `tools\g2p_frames2.py` / `tools\compare_frames.py` / `tools\compare_durations.py` | 帧数 / 时长与桌面逐项对比 |
| `tools\build_lut_lang.py` | 生成语言 LUT（端上按语言选时长表） |
| `tools\long_text_patch.py` | 长文本分句补丁生成 |
| `tools\text_splitter_plan.mjs` / `text_splitter_test.mjs` | 分句器设计验证与用例 |

---

## 3. 体积预算说明（为什么有的东西不在仓库里）

| 未入库项 | 体积 | 怎么拿回来 |
|---|---|---|
| `rawfile\g2p\ja_kanji.json` | 11.7 MB | `python tools\g2p_kanji_build.py`（需要 MeCab/IPADIC 词源；`ja_kanji_solo.json` 已在库，可作退化回退） |
| `app\entry\libs\**\libonnxruntime.so` | 12.9 + 15.0 MB | 从 ONNX Runtime 官方 release 或自己编译，按 ABI 放回 `entry/libs/` |
| `rawfile\models\*.ms` | 约 120–200 MB / 角色 | `python tools\make_ondevice_model.py` 生成，或用 App 里的「导入模型」装入 |
| 所有 `*.pth / *.ckpt / *.onnx / *.npz / *.npy` | 数十 MB – 数百 MB | 训练 / 导出产物，见各仓库 README |
