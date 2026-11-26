# 工作区地图（PROJECT_MAP）

> 用途：接手任何子项目时先看这里，避免在 18 GB、5 万+ 文件里迷路。
> 原则：**只保留一条主链**，历史产物进 `_archive/`，临时研究产物直接删。

## 1. 主链（当前维护）

| 路径 | 角色 | 状态 |
|---|---|---|
| `app/` | **桌面版 VITS Studio**（FastAPI + Web UI + PyInstaller 启动器） | 主维护 |
| `harmony-ondevice/` | **鸿蒙端**（ArkTS + NAPI + MindSpore Lite + 端上 G2P） | 主维护 |
| `models_out/` | 三个自有 GPT-SoVITS 模型（训练产物 + manifest + MODEL_CARD） | 主维护 |
| `VITS标准模型/` | 同一批模型的**标准分发包**（含 metrics/SHA256/试听） | 主维护 |
| `community_models/` | 社区模型回归样本（v1/v2Pro/v2ProPlus） | 回归用 |
| `trainer/` | 训练/评测/打包工具链（配 `configs/`、`docs/`） | 主维护 |
| `训练模型/` | 用户原始素材（不可再生，勿删） | 只读 |
| `gsv_data/` | 训练清单 + 切分音频（可由 `训练模型` 重生成） | 可再生 |
| `dataset_*/` | 训练中间数据集（同上） | 可再生 |

## 2. 归档/清理策略

| 路径 | 处理 | 原因 |
|---|---|---|
| `inference - xya/`、`inference-HK416/`、`inference-Tong/` | ✅ **已删除**（保留 essentials 于 `_archive/legacy-vits/`） | 老版 MoeGoe 推理 exe 的 PyInstaller 散包（4.4 GB / 3.7 万文件）；`vits-upgrade/registry.json` 已改为指向 `_archive/legacy-vits/*` |
| `vits-upgrade/.venv/` | 保留（导出/评测用） | 1.28 GB，删了要重装 |
| `vits-upgrade/onnx/` | 保留（端上模型的源 ONNX） | 452 MB，`harmony-ondevice/web/models` 是副本 |
| `_work/community_test/` | 默认保留，交付后可删 | 1.67 GB 社区模型回归样本 |
| `_work/{pyz,py37*,venv-tools,inference.exe_extracted}` | 已删 | PyInstaller 逆向研究残留，结论已写入 `vits-upgrade/docs/升级路线.md` |
| `app/build/`、`app/logs/`、`**/__pycache__` | 已删 | 全可再生 |

## 3. 文档索引（按重要性）

| 文档 | 内容 |
|---|---|
| `harmony-ondevice/docs/HANDOFF.md` | 端上全貌 **§0–§23**：NAPI、静态重导出、add_blank、G2P、导入/删除、长文本、时长头、ORT |
| `harmony-ondevice/docs/{G2P_MULTI,NPU_PROBE}.md` | 通用端上 G2P 设计；NPU 加速证伪（含 §11 复测数据） |
| `harmony-ondevice/docs/ARCHITECTURE.md` | 端上可行性论证与实测（为什么不能跑 GPT-SoVITS） |
| `harmony-ondevice/docs/EMULATOR.md` | 模拟器/真机部署与验证 |
| `app/README.md` | 桌面应用用户向说明（双击 EXE、功能、打包） |
| `app/CONTEXT.md` | 桌面应用**开发者交接**（架构、端点、引擎坑） |
| `app/docs/API.md` | 桌面 REST 接口（含 `/api/models/load`） |
| `app/docs/ADD_MODEL.md` | 桌面加模型（v1/v2/v2Pro/v2ProPlus + 社区包 + 端上导出） |
| `docs/DELIVERY.md` | **交付清单**（接手/验收先看：有什么、在哪、怎么验、缺什么） |
| `models_out/manifest.json` | **机器可读总清单**（版本/文件哈希/指标），其它 AI 只读这个 |
| `models_out/<id>/MODEL_CARD.md` | 单模型卡（参考音、指标、限制，自动生成） |
| `VITS标准模型/模型包索引.md` | 三个模型的**标准分发包**说明（含 SHA256 与试听脚本） |
| `docs/旧VITS模型_APP开发指南.md` | 旧 VITS（22.05k/MoeGoe）接 APP 的全部坑与修复（含 HK416 恢复记录） |
| `trainer/README.md` | 训练端入口（配置驱动流水线） |
| `trainer/docs/{CONSUMER,ENVIRONMENT,DATASETS}.md` | 训练侧消费契约、环境、数据卡 |
| `trainer/docs/PIPELINE.md` | 训练每步 IO 契约 + FAQ |
| `vits-upgrade/README.md` | 旧 VITS 现代化基座（推理/VC/ONNX 导出） |
| `vits-upgrade/docs/升级路线.md` | 旧 VITS 升级到 GPT-SoVITS 的路线与踩坑（**历史文档**，时效性见文首提示） |
| `docs/KNOWLEDGE.md` | **跨项目可复用的技术结论**：9 章 131 条（训练/推理/转换/运行时/G2P/NPU/鸿蒙/工程化/评测），每条带报错原文与出处；附录 A 报错索引、附录 B 证据不足清单 |

> 2026-11-26 已删除的过时文档：`vits-upgrade/docs/三个模型交付说明.md`（被 `models_out/<id>/MODEL_CARD.md` 与 `VITS标准模型/模型包索引.md` 取代）、`vits-upgrade/docs/数据评估与训练方案.md`（被 `trainer/DATASETS.md` 取代）。

## 4. 环境速查

| 用途 | 路径 |
|---|---|
| 训练/推理（torch 2.8+cu129） | `<VITS_ENV>\venv-modern\Scripts\python.exe` |
| GPT-SoVITS 仓库 | `<VITS_ENV>\GPT-SoVITS` |
| 端上转换器 `converter_lite` 2.5.0 | `<BUILD_DIR>\tools\mslite\converter-2.5.0\` |
| 端上构建副本（ASCII 路径，必须） | `<BUILD_DIR>\app` |
| DevEco SDK / hdc | `C:\Program Files\Huawei\DevEco Studio\sdk\default\openharmony\toolchains\hdc.exe` |
| 真机 | `<DEVICE_SN>`（HOP-AL10 / API 26 / 16 GB） |
| 模拟器 | `127.0.0.1:5555`（Pura X Max, x86_64） |
