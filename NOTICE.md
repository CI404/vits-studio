# NOTICE · 版权与使用范围

本文件适用于 `vits-studio` 及其两个子模块 `vits-studio-desktop`、`vits-studio-harmony`。

## 1. 代码：MIT

本工程的**源代码与文档**采用 **MIT License**，全文见各仓库根目录的 [`LICENSE`](LICENSE)。

## 2. 模型权重与角色音色：**不属于本仓库**

本仓库**不包含**任何模型权重、训练数据或音频素材。具体地：

- GPT-SoVITS 微调权重（`*.pth` / `*.ckpt`）、端上模型文件（`*.ms` / `*.onnx`）、
  时长/音素中间表（`*.npz` / `*.npy`）——**全部未入库**；
- 角色语音（HK416 / Tong / xya 等）的训练语料来源于**游戏 / 动画的公开语音**，
  其**角色形象权、音色权与声优的表演者权归原作及各自权利人所有**；
- 模型文件即使由本项目代码产生，**其权利也不随 MIT 许可转移**。

因此：

> **代码是 MIT 的；模型权重与角色音色不是。**
> 模型与音色的权利归各自所有者，本工程**仅用于个人研究与学习**。

## 3. 使用限制

1. **不得商用**：不得将本工程或其产物（含合成语音）用于任何商业用途。
2. **不得二次分发角色音色**：不得公开分发由本工程导出的角色模型 / 音色包 / 合成音频。
3. **不得用于冒充、欺诈、诽谤或任何违法用途**；不得用于让人误以为是真人或官方内容。
4. 使用前请自行确认所在司法辖区关于**声音权、肖像权与生成式 AI** 的法律要求。
5. 社区模型的加载能力**不等于**获得该模型的授权；各社区模型有各自的许可，请分别遵守。

## 4. 第三方组件

| 组件 | 许可 | 出处 |
|---|---|---|
| GPT-SoVITS | MIT | <https://github.com/RVC-Boss/GPT-SoVITS> |
| ONNX Runtime（含 Web / OpenHarmony 头文件） | MIT | <https://github.com/microsoft/onnxruntime> |
| MindSpore Lite | Apache-2.0 | <https://gitee.com/mindspore/mindspore-lite> |
| jieba / pypinyin / opencc 等文本前端 | 各自许可（MIT / Apache-2.0 等） | 上游项目 |

`vits-studio-harmony/app/entry/src/main/cpp/third_party/onnxruntime/` 下仅保留 ONNX Runtime 的
**公开头文件与 LICENSE / VERSION_NUMBER**，未包含其二进制库；原生库 `libonnxruntime.so`
需按 `vits-studio-harmony/README.md` 的说明自行放置，未入库。

## 5. 免责

本工程按 **「AS IS」** 提供，不附带任何明示或暗示担保。作者不对因使用本工程产生的
任何直接或间接损失、侵权或法律后果负责。使用者自行承担全部风险与合规责任。
