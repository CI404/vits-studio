# 技术沉淀（KNOWLEDGE）

> **怎么用这份文档**：① 按症状/报错原文在【附录 A】检索 → 跳到对应条目；② 接手新项目先读 §0 的「可复用结论 Top 10」；③ 每条都带**触发条件 + 报错原文 + 根因 + 解法 + 出处**，可直接抄。
> **可信度标注**：✅ 已验证（有实测数据/真机证据） ｜ ⚠️ 有坑（已验证但有限制） ｜ ❌ 不可行（已证伪，附判定线） ｜ 🟡 推测/证据不足（附录 B 单独列）
> **出处口径**：`HANDOFF.md` / `ARCHITECTURE.md` / `EMULATOR.md` / `NPU_PROBE.md` / `G2P_MULTI.md` 均在 `<PROJECT_ROOT>\harmony-ondevice\docs\`；`API.md` / `ADD_MODEL.md` 在 `<PROJECT_ROOT>\app\docs\`；`CONTEXT.md` 在 `app\`；`PIPELINE.md` / `CONSUMER.md` 在 `trainer\docs\`；`DATASETS.md` / `ENVIRONMENT.md` 在 `trainer\`。
> 最后更新：2026-11-26（覆盖 §0–§23 全部交付节 + NPU §11 复测 + 训练/推理/评测侧）。

---

## 0. 可复用结论 Top 10（跨项目，先看这个）

| # | 结论 | 为什么重要 | 展开 |
|---|---|---|---|
| 1 | **先证伪再优化**：每个方向先写「判定线 + 最多尝试次数」，不达标就停 | NPU 用了 3 轮改写、2 次装机，拿到 `status=0` 但 0.74× CPU，**当场判定放弃**，省下无底洞 | §6、§8-6 |
| 2 | **端侧 TTS 的瓶颈是「数据相关 shape」而不是算力** | 随机时长预测器的 spline 流贡献 21×`NonZero`+15×`GatherND`+30×`ScatterND`，把整条端上链路堵死；摘掉后全通 | §3-03、§4-10 |
| 3 | **`add_blank` 是隐形杀手** | 训练输入是「音素-0-音素-0…」，喂裸 id 属分布外，音频只有 ~50% 长度（59 帧 vs 230 帧） | §4-05 |
| 4 | **分档 vocoder 是性价比最高的端上优化** | 只算 `y_lengths` 帧，m2w 8773→1643 ms；T128 vs T256 重叠段 SNR 60.8 dB，可安全降档 | §4-06 |
| 5 | **符号表必须与模型一致，而且端上运行时不报错** | 68 符号 G2P 喂 52 符号模型 → 读越界 embedding，MS Lite **不报错**，产出「像语音但内容错」 | §5-03 |
| 6 | **音素前端要和 cleaner 一起搬，不是搬一套表就行** | 同一个模型家族有 `cjke_cleaners2`(IPA/68) 与 `zh_ja_mixture_cleaners`(romaji/52) 两种前端；解耦后都能念 | §5-01、§5-02 |
| 7 | **时长误差是端上最后一块**：LUT 线性模型封顶，搬 `dp` 头才归零 | 中文 <10% 命中 2/9 → 9/9，代价 +32.5 MB/包、+146 ms/句 | §4-12、§5-09 |
| 8 | **签名/权限/路径这类环境坑，比模型坑更耗时** | hvigor 拒中文路径、华为设备拒 OpenHarmony 证书、SELinux 拒 `nnrt_device_service`、`hdc shell` 写不了 Download | §7、§6-06 |
| 9 | **UI/自动化验收必须有两端**：模拟器验流程，真机验性能 | 模拟器 x86_64 推理慢 5–9×，但导入/删除/取消/长文都能验 | §7-12、§9-06 |
| 10 | **一份代码两端跑**（ArkTS `.ets` 复制成 `.ts` 用 Node 24 直跑）把「端上算法对不对」变成可离线回归的单元 | 50+50 句一致性、54 项切分断言都靠它，避免每次装机才知道错 | §8-10 |

---

## 1. GPT-SoVITS 训练（版本识别 / DDP / OOM / 数据 / 文本来源）

| # | 结论 | 触发条件 | 现象 / 报错原文 | 根因 | 解法 | 出处 |
|---|---|---|---|---|---|---|
| 1-01 | ✅ 权重头前 2 字节能判版本 | 加载任何 SoVITS(s2) 权重前 | 无报错，只是**版本判错**后各种 shape mismatch | GPT-SoVITS 把版本写进权重头：`00`=v1、`01`=v2、`05`=v2Pro、`06`=v2ProPlus（`02/03`=v3、`04`=v4、`07/08`=v5） | 读前 2 字节判版本，**以权重头为准**；`model.json.engine_version` 只作候选 | `ADD_MODEL.md` §10.5；`CONTEXT.md` §4.2 |
| 1-02 | ⚠️ 社区包声明版本 ≠ 实际版本 | 社区包里 `engine_version: v2` 而权重是 v2Pro | 日志：`[engine] 警告：TongDeclaredV2 声明 engine_version=v2，但权重内嵌版本是 v2Pro，已按 v2Pro 加载` | 打包者手写 `model.json` 覆盖了真实版本 | 按权重头加载 + `warnings` + `logs\server.log` 双写；UI tooltip 显示 warning | `ADD_MODEL.md` §10.5 |
| 1-03 | ❌ v3/v4/v5 缺底模时必须**加载前**拦下 | 拿到 v3/v4/v5 包 | 直接 `torch.load` 会抛不相干异常 | 需要额外 `s2Gv3.pth`+bigvgan / `gsv-v4-pretrained/s2Gv4.pth`+`vocoder.pth` / v5 底模（约 1 GB） | 在 `torch.load` **之前**判版本并报「引擎版本 vN 暂不可用」+ 缺什么 | `ADD_MODEL.md` §10.1 |
| 1-04 | ✅ v2Pro 的 s2 是自定义容器，必须用官方 loader | 裸 `torch.load('sovits.pth')` | `unpickling stack underflow` | 文件头是版本字节 `05` 而不是 zip 的 `PK` | 用 `GPT_SoVITS\process_ckpt.py:load_sovits_new`（会补 `PK` 头再 `torch.load`） | `CONTEXT.md` §4.2 |
| 1-05 | ⚠️ Windows 单卡上 s1 用 DDP 会崩 | `s1_train.py` 走 DDP（多卡默认） | `RuntimeError: makeDeviceForHostname(): unsupported gloo device` | Windows 没有可用的 gloo 后端 | `devices=1`、`strategy="auto"`（本项目已改） | `PIPELINE.md` FAQ |
| 1-06 | ⚠️ `bucket_sampler` 可能绕过上一条继续调分布式 API | 改了 `devices=1` 但仍起不来 | `Default process group has not been initialized` | sampler 内部无条件调 `dist.get_world_size()` | 加 `dist.is_initialized()` 守卫 | `PIPELINE.md` FAQ |
| 1-07 | ⚠️ 长样本会让 s1(GPT) OOM | 训练集含 30–60 s 长句（Tong 最长 58.31 s） | CUDA OOM（峰值超 6 GB 后溢出） | s1 按 token 序列长度吃显存 | `data.max_sec` 从 54 降到 **24–30** 后稳定 | `DATASETS.md` §6；旧记录 |
| 1-08 | ⚠️ 训练与推理抢 12 GB 显存 | 训练时同时开桌面后端 | `OOM at 10.7 GB`；`torch.OutOfMemoryError` | s2 峰值 **10.7 GB**、s1 约 6 GB，单卡无法共存 | 先杀 `server.py`，设 `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` | `PIPELINE.md` FAQ；`CONSUMER.md` §5-5 |
| 1-09 | ✅ 12 GB 上的训练耗时基线 | HK416 54 条 / Tong 290 条 / xya 177 条 | — | — | s2：**54 条 ×80 epoch ≈26 min**，290 条 ×12 epoch ≈26 min，每 epoch/10 条约 0.4 s；s1：10 epoch **60–110 s** | `DATASETS.md` §6；`PIPELINE.md` §4 |
| 1-10 | ⚠️ wiki 台词表会「一个音频两个台词」 | 同一资源名被两个词条复用（14 个文件） | 训练后**发音含糊**（同一段音频被教成两句话） | 语音表按资源名索引，不是按台词 | 用 ASR 反查、取字符相似度高的一条：`HK416_0_DIALOGUE1_JP` 取 B（0.619 vs 0.100） | `DATASETS.md` §11 |
| 1-11 | ⚠️ 清单会有重复行与 NTFS 备用数据流 | 用 PowerShell 批量整理素材 | 清单 75 行只指向 54 个唯一音频；13 个文件是 `File:<名>.wav` 形态 | 手工整理留了「注音版/简版」两条；解压/拷贝工具写成了 ADS | 按音频名去重（21 行）+ 读取流写成普通 `.wav`（13 个）→ **75 行 → 54 行干净清单** | `DATASETS.md` §11 |
| 1-12 | ✅ 官方台词优先于 ASR | 有官方文本（wiki / 剧情全文）时 | 纯 ASR 的 xya 文本可信度 **0%**；Tong 官方覆盖 41.7%（剧情段 121/216） | ASR 会错字、会丢语气词 | 先按「场景 + 行号/资源名」精确对齐，对齐不上才退回 ASR；HK416 官方 **53/54 = 98.1%** | `DATASETS.md` §1/§2；`PIPELINE.md` §2 |
| 1-13 | ⚠️ 小片段不要用 whisper，用 Vosk | 3 秒内的游戏台词 | whisper 会复读/幻觉 | 短音频 + 低信噪比是 whisper 的已知失败模式 | 用 Vosk（`vosk-model-small-ja-0.22` / `-cn-0.22`）出 `conf`；xya 平均 conf **0.79** | `PIPELINE.md` §2；`DATASETS.md` §1 |
| 1-14 | ⚠️ 数据 < 100 条时音色会贴着底模 | HK416 只有 54 条 | 一听就是底模音色 | 微调数据量不足 | 加到 **60–80 epoch** 硬拉（HK416 就这么救回来的）；长期靠加数据到 150–300 条 | `PIPELINE.md` §4；`CONSUMER.md` §6.2 |
| 1-15 | ⚠️ 训练清单（`*.list`）是唯一真相 | 改了 wav 目录但没重建 list | 训练用的还是旧数据（无报错） | 流水线只认 list | 改素材后必须 `build_gsv_lists.py` 重建；空文本行直接丢弃 | `DATASETS.md` §0；`PIPELINE.md` §3 |

---

## 2. 推理与模型加载（prompt_lang / 显存 / 版本矩阵 / 社区包）

| # | 结论 | 触发条件 | 现象 / 报错原文 | 根因 | 解法 | 出处 |
|---|---|---|---|---|---|---|
| 2-01 | ⚠️ **`prompt_lang` 必须等于参考音语言**，不跟目标语言走 | 参考音是日语、合成中文时把 `prompt_lang` 也改成 `zh` | 输出只有 **0.3 秒**、音色跑偏；无异常 | 参考音的语义/音色编码按错误语言切词 | `prompt_lang = 模型的 ref_lang/language`（恒 `ja`），只有 `text_lang` 跟着 `lang` 变 | `CONTEXT.md` §4.2 |
| 2-02 | ⚠️ `text_lang` 必须与训练语料匹配 | 用只有日语语料的模型念中文 | 能出声但「读不对」 | 前端按目标语言切音素，模型没见过该分布 | 只有 Tong 有中文语料（213 条）；其余模型读中文用 `Tong` | `DATASETS.md` §1 |
| 2-03 | ⚠️ 12 GB 只能驻留一个模型 | 连续切两个角色 / 开两个进程 | 第二句 OOM 或极慢 | 单模型权重约 277 MB 但激活峰值高 | 单模型驻留 + 串行推理 + 换模型先 `unload()` 再 `empty_cache()`；**不要并行开两个实例** | `CONTEXT.md` §4.2；`README.md` FAQ 2 |
| 2-04 | ✅ GPT-SoVITS 输出的数值是 **int16 量级** | 直接把返回数组写 PCM16 | 三个模型**全部爆音/削波**（听起来像破音） | `TTS.run()` 返回远超 ±1.0 的 float | 峰值 >1.5 先 `/32768`，再归一到 **±0.95**（`engine.normalize_audio`） | `CONTEXT.md` §4.2 |
| 2-05 | ✅ 首尾静音裁剪 + 质量闸门 + 重试 | 短句常带 0.3–1 s 空白；GPT 偶发「秒 EOS」 | 偶发「只有 0.1 s 音频」或近乎无声 | 自回归提前 EOS | `trim_silence`（阈值 0.006、首尾各留 30 ms）+ 闸门（时长 ≥0.4 s 且 RMS ≥0.004）+ **最多重试 2 次** | `CONTEXT.md` §4.1 |
| 2-06 | ✅ ≤40 字不分句，>40 字按标点切 | 中文长句一次送进模型 | 长句赶字/漏字 | GPT-SoVITS 的 `text_split_method` | `cut5 if len(text) > 40 else cut0`（`engine.synthesize` 硬编码） | `CONTEXT.md` §4.1 |
| 2-07 | ✅ 社区包支持矩阵（9/9 通过） | 从 HF/群友拿到的包 | — | — | v1✅（`Theresa_e100_s2700.pth` PK 头，32 kHz/2.10 s）、v2✅（构造权重 322→732 / `ref_enc` 1025→704）、v2Pro✅、v2ProPlus✅；v3/v4/v5 ❌ 明确报错 | `ADD_MODEL.md` §10.1/§10.9 |
| 2-08 | ✅ 没有 `model.json` 也能加载 | 社区仓库只丢权重 | 卡片显示名 = 目录名 | 权重/参考音/`config.json` 可自动探测 | 最多向下 3 层探测；`dataset/xxx.wav`+`xxx.txt` 自动配对；文件名不固定（`sovits.pth`/`s2*.pth`/`gpt.ckpt`/`s1*.ckpt`） | `ADD_MODEL.md` §10.2 |
| 2-09 | ✅ 缺 s1 时自动用官方底模 | 只有 `sovits.pth`（常见） | 无报错，日志提示用底模 | s1 只影响韵律 | v2Pro/v2ProPlus → `pretrained_models\s1v3.ckpt`；v1/v2 → 各自官方 s1 | `CONTEXT.md` §4.2 |
| 2-10 | ⚠️ 只有 s2 时音色/韵律可能不搭 | 混搭不同实验的 s1+s2 | 音色对但韵律怪，或 `state_dict` 报错 | — | **s1/s2 必须同一次实验** | `ADD_MODEL.md` §10.6-3 |
| 2-11 | ✅ 权重头是最终权威（有二次确认） | 任意加载路径 | 首次判错会在 `TTS` 构造时再暴露 | GPT-SoVITS 的 `TTS` 自己也会读权重头 | 识别优先级：`model.json.engine_version` → 权重前 2 字节 → `config.json.model.version` → 回退 v2Pro（记 warning） | `ADD_MODEL.md` §10.5 |
| 2-12 | ⚠️ 引擎会 `os.chdir` 到 GPT-SoVITS 目录 | 代码里用相对路径 | 「昨天还能读的文件今天找不到」 | `engine._prepare_sys()` 为满足 GPT-SoVITS 的相对路径依赖而切 cwd | 服务进程内**一律绝对路径**（`installer`/`ondevice` 都这么写） | `CONTEXT.md` §4.2 |
| 2-13 | ⚠️ 打包后缺 `jieba_fast` | PyInstaller 产物启动即崩 | `ModuleNotFoundError: jieba_fast` | 依赖未随包 / 垫片路径失效 | `app\backend\_stubs\` 随包，`engine.STUBS` 兼容开发与打包两种 `__file__` 路径 | `CONTEXT.md` §4.2 |
| 2-14 | ⚠️ `lang=auto` 会被截成 `au` | 调用方传 `lang:"auto"` | 400/500，detail 提到语言非法 | 后端 `lang[:2]` | 只传两字母码 `ja`/`zh`/`en` | `CONSUMER.md` §5-7 |
| 2-15 | ⚠️ CER 不可跨文件比较 | 对比 `manifest.json` 与 `metrics.json` | 同一模型 0.13 vs 0.367，看着像回归 | 口径不同：manifest = 2 句单次；eval-v1 = 固定 6 句（ja 4 + zh 2） | 只在同一口径内比；波动 ±0.1 属正常 | `CONSUMER.md` §4 |
| 2-16 | ⚠️ 并发请求只会排队 | 同时发 5 个 `/api/tts` | 全部变慢，甚至 OOM | 引擎单锁串行 + 单模型驻留 | 客户端串行调用，或自己排队；客户端超时 **≥60 s（建议 180 s）** | `CONSUMER.md` §5-10/§5-8 |

---

## 3. 端侧模型转换（动态 shape / Pow / NonZero / fp16 / Split / converter）

| # | 结论 | 触发条件 | 现象 / 报错原文 | 根因 | 解法 | 出处 |
|---|---|---|---|---|---|---|
| 3-01 | ⚠️ 动态 shape 过不了 pre-infer | ONNX 带动态轴直接转 | `x is dynamic shape and will not be pre-infer`；`Schedule kernels failed: -1`；`Convert model failed` | MindSpore Lite 需要静态形状才能预推 | `--inputShape` 固定：text2mel `x:1,512`、mel2wav `z_p:1,192,128/256/512/1024`；App 侧 padding/截断 | `HANDOFF.md` §8；`EMULATOR.md` §5.1 |
| 3-02 | ⚠️ `Pow(x,2)` 在 MS Lite 2.5 无 CPU 内核 | 图里有 `Pow` | 转换后 `.ms` **无输入**（算子被融掉/无内核）；或转换失败 | `PowFusion` 没有 CPU 内核 | 转换前把 `Pow` 重写成 `Mul(x,x)`（本项目 **6 个**）；工具 `rewrite_pow_to_mul.py` | `HANDOFF.md` §12.1；`EMULATOR.md` §7.3 |
| 3-03 | ❌ 数据相关 shape 算子不支持 | text2mel 的随机时长预测器 `/dp/**` | `[ERROR] InferShape fail! node: /dp/flows.7/GatherND` → `RunGraph failed : -1` | 整图含 **21×`NonZero` + 15×`GatherND` + 30×`ScatterND` + 21×`GatherElements` + 1×`RandomNormalLike`**（rational-quadratic spline 反解） | **摘掉整个 `/dp/**` 子树**，时长改成运行时输入或查表；对齐改成 `cumsum + 比较 + matmul` 的静态 mask 算术 | `HANDOFF.md` §12.1；`EMULATOR.md` §7.2 |
| 3-04 | ❌ int8 动态量化在 ORT Web 不可用 | `quantize_dynamic` 产物 | `Could not find an implementation for ConvInteger node` | JS/WASM EP 没有 `ConvInteger` 内核 | 要量化就走**静态 QDQ**（带校准）或 fp16；不要用动态量化产物 | `ARCHITECTURE.md` §1 |
| 3-05 | ✅ fp16 只减体积、几乎不提速 | mel2wav 四档转 fp16 | 6.07 vs 6.05 ms/帧（**无差异**） | 计算仍是 fp32 累加，只省内存带宽 | 用 fp16 换体积：rawfile **391 MB → 211 MB**，HAP 213.7 MB | `HANDOFF.md` §14.7-4 |
| 3-06 | ⚠️ `--infer=true` 可能被 `Where` 挡住，但**不影响端上运行** | text2mel 加 `--infer=true` | `NNACL where op failed ret 137`（`/encoder/attn_layers.0/Where`） | 本机 converter 环境的 `Where` 内核问题（旧的已知-good ONNX 同样复现） | text2mel **不加** `--infer=true`；真机加载 38 ms、推理正常，体积 30.0 MB | `HANDOFF.md` §14.7-5 |
| 3-07 | ✅ ONNX int64 输入会被降成 int32 | 图里 `x` 是 int64 | 端上枚举出 `dtype=34 (int32)` | converter 自动降位 | ArkTS 侧喂 `Int32Array`（本项目 text2mel/`dur.ms` 都是 int32） | `EMULATOR.md` §6；`HANDOFF.md` §22.3 |
| 3-08 | ⚠️ MinGW 版转换器缺 DLL 直接起不来 | 直接双击 `converter_lite.exe` | `0xC0000135`（找不到 DLL） | 缺 `libgcc_s_seh-1` / `libwinpthread-1` / `libssp-0` / `libstdc++-6` | 把 `converter-2.5.0\lib` 加进 `PATH` 再调用 | 旧版 `KNOWLEDGE` §2.1（未在本轮复现，见附录 B） |
| 3-09 | ❌ 多输出 `Split` 过不了 HiAI DDK 图序列化 | mel2wav 的 `ResidualCouplingBlock`（`torch.chunk(x,2,dim=1)`） | `the source op[/flow/flows.6/Split] must has only one output` → `Build Graph failed` → `failed to serialize IR model` | DDK `SetInput` 要求上游算子只有一个输出 | 把 4 个 `Split` 换成 8 个单输出 `Slice`（**主机上 bit-identical，`max\|Δ\|=0.000e+00`**） | `NPU_PROBE.md` §11.1/§11.2 |
| 3-10 | ❌ NPU 不支持负 stride 的 flip | `/flow/flows.{1,3,5,7}/Slice`（`steps=-1` 整通道翻转） | `strided_slice_desc.cc InitWeightsValue(190)::strides(4294967295) should be greater than 0` | DDK 只接受 stride > 0 | flip → **1×1 Conv 置换矩阵**（数学 bit-exact） | `NPU_PROBE.md` §11.5 |
| 3-11 | ❌ fp16 会让 DDK 的 CPU 回退核直接 Init 失败 | `--fp16=on` + 上 NPU | `input0 dtype should be one of [DT_FLOAT,DT_INT32,DT_UINT8,DT_BOOL], but now it is 1`（dtype 1 = fp16）；`ReshapeUpdate::param["input0Type_"] is not equals to["input1Type_"]` | CPU 回退 kernel 不接受 fp16 | NPU 路线必须 **fp32 重导**（去掉 `--fp16=on`）；这条也是「大 T conv 被 `check elem support scope` 拒」的根因 | `NPU_PROBE.md` §10-3、§11.5-3 |
| 3-12 | ⚠️ converter 给 conv1d 插的 `ExpandDims` 可能 `not support permuteCase!` | 上游是 Slice 导致 unsqueeze 无法融合 | `expanddims_check_support.cc CheckExpandDimsSupport(43)::not support permuteCase!` | 本 SoC 只吃「不需要 permute」的 ExpandDims | 用**显式 `Reshape`** 把 `[1,C,T]→[1,C,1,T]→Conv→[1,Cout,T]`，不给 converter 插 unsqueeze 的机会 | `NPU_PROBE.md` §11.5-2 |
| 3-13 | ✅ 静态化样条/Where 后 `dur.ms` 能过 `--infer=true` | 导时长头 | 原图同样被 `Where ret 137`/坏 kernel 挡 | 布尔索引 / `gather` / `masked_fill` 都是数据相关或坏 kernel | ①布尔索引 → `inside*y+(1-inside)*x`，先把输入 clamp 到 `[-5+1e-6, 5-1e-6]` 防 NaN；②`gather(-1,bin_idx)` → onehot×params 再 `ReduceSum`；③`Where` → `cond*X+(1-cond)*Y`；④`Pow→Mul` | `HANDOFF.md` §22.3 |
| 3-14 | ⚠️ 「换一档」是重新转换，不是 resize | 想给 mel2wav 加 T192 | — | 静态图把 T 烘进权重/形状 | 每档一个 `.ms`：T128 46,838,952 B / T256 47,133,864 / T512 47,723,688 / T1024 48,903,336 | `HANDOFF.md` §14.4 |
| 3-15 | ✅ 图重写必须证明「逐位等价」 | 任何为了转换而改图 | — | 改了图就可能改数值 | 用 teacher 版 vs 原始 ONNX、`noise_scale_w=0` 比：`m_p/logs_p/y_mask max\|Δ\| = 0.000e+00`，长度 109 帧一致 | `HANDOFF.md` §12.2 |

---

## 4. 端侧运行时（predict 死锁 / NAPI / TypedArray / add_blank / 分档 / 时长头 / ORT / 长文）

| # | 结论 | 触发条件 | 现象 / 报错原文 | 根因 | 解法 | 出处 |
|---|---|---|---|---|---|---|
| 4-01 | ❌ ArkTS Kit 的 `Model.predict()` 会死锁 | 用 `@ohos.ai.mindSporeLite` 的 Kit 跑推理 | Promise 永不 resolve；系统判 `Reason: THREAD_BLOCK_6S`（appfreeze），**CPU 0%**；真机/模拟器、静态/动态模型都一样 | Kit 的 predict 在 UI 线程上等一个不会再来的回调 | **不要用 Kit 跑推理** | `HANDOFF.md` §10/§11；`EMULATOR.md` §7.1 |
| 4-02 | ✅ 解法：NAPI + C API + 双层线程 | 需要端上推理 | — | 绕开 Kit | `napi_create_async_work` 的 execute 里**再起一条 `std::thread`** 跑 `OH_AI_ModelPredict`，JS 线程只拿 Promise；链 `libmindspore_lite_ndk.so`（SDK 自带，无需另打包） | `HANDOFF.md` §11.1 |
| 4-03 | ⚠️ C++ 侧 `OH_LOG_Print` 打不进 hilog | native 里加日志 | hilog 里 **一行都没有**（ArkTS `hilog` 正常），domain `0x0000`/`0x3300` 都试过 | 本工程/设备的隐性问题（未定位到根因） | 取证改成「ArkTS 回传 native 数值再打日志」；native 侧保留 `LogI/LogE` 备用 | `HANDOFF.md` §11.3 |
| 4-04 | ⚠️ ArkTS 把任何 TypedArray 都报成 `napi_uint8_array` | NAPI 读入参类型 | `napi_get_typedarray_info` 返回的 `type` 恒为 uint8 | NAPI 桥的类型推断限制 | 元素个数按 **`byteLength / 声明 dtype 的字节宽`** 算（`vitsms.cpp: ParseFeedEntry`） | `HANDOFF.md` §11.3 |
| 4-05 | ✅ **`add_blank=true` 是隐形杀手** | 训练 config `data.add_blank=true` | 日语同一句：裸 40 id → **59 帧 / 0.685 s**（读不完）；含 0 的 **81 token → 230 帧 / 2.670 s** | 训练输入是「音素-0-音素-0…」，裸 id 属**分布外** | N 音素 → **2N+1 token**（40→81、68→137）；`ids > 511` 截到 510 | `HANDOFF.md` §14.2 |
| 4-06 | ✅ 分档 vocoder 是最大收益 | mel2wav 固定 T=1024 时只用到 59 帧 | m2w **8773 ms** → 分档后 **1643–1762 ms**（§14.1 三连发实测；§14.4 基准表单测 1838 ms） | 固定档算全部 1024 帧 | 4 档 T128/256/512/1024 + 选档 `need = ceil(melFrames*1.04)`；T128 vs T256 重叠段 **SNR 60.8 dB**（可安全降档）；ms/帧 6.07/7.18/7.88/8.05 | `HANDOFF.md` §14.4 |
| 4-07 | ⚠️ `z_p` 必须按 channel-major 重排 | 用「平铺前缀」方式填 padding | 音频错乱/不符合预期 | mel2wav 期望 `index = c*T + t` | 用 `packZ` 按 `index = c*T + t` 排；不能平铺 | `HANDOFF.md` §14.4 |
| 4-08 | ⚠️ 固定档时必须在 `y_lengths` 处截断 | 用 T1024 档合成短句 | mask 之外是垃圾能量（**RMS 0.44**） | 卷积把 padding 也算了 | 按 `melFrames × 256` 截断输出 | 旧版 `KNOWLEDGE` §2.3（本轮未单独复测；分档实现见 §14.4） |
| 4-09 | ✅ 4 线程、不绑核 | 调线程数/亲和性 | 8 线程**略慢**；`affinity=1`（大核 1 核）1423 ms、`affinity=2` 2141 ms | 绑核反而限制了调度 | `NATIVE_THREADS=4`、`NATIVE_AFFINITY=0` | `HANDOFF.md` §14.7-6 |
| 4-10 | ✅ 时长改成**运行时输入**（teacher 逐 token） | 摘掉 `/dp/**` 后没有时长 | LUT 只有 79 帧（0.92 s）、上下文 head 122 帧；teacher 230 帧 | 静态图不能跑随机时长；per-id LUT 看不到上下文 | 导出 `dur[1,512]` 输入：`w_ceil = dur * x_mask * length_scale`；`dur` 离线用真模型 `dp(noise_scale=0)` 算 `ceil(exp(logw))` | `HANDOFF.md` §14.3 |
| 4-11 | ❌ 「只导 cond + 线性头」是错的 | 想用小头替换 `dur` | 丢掉 flow ⇒ `logw ≡ 0` ⇒ 每 token 1 帧：Tong zh1 **178→137（-23%）**、ja2 **248→107（-57%）** | 本模型 `dp` 是 `StochasticDurationPredictor`，**没有线性头**；`noise_scale=0` 时 flow 仍作用在 z=0 上 | 必须导**整条确定性路径**（`enc_p` + dp reverse@z=0，6.4 M 参数） | `HANDOFF.md` §22.3 |
| 4-12 | ✅ `dur.ms` 把时长误差归零 | 用 §19 的 LUT/线性时长 | 中文 <10% 命中 **2/9**（均值 12.8%）、日语 8/9（5.4%） | LUT 是上下文无关近似 | 端上 `dur.ms`：中文 **9/9**、日语 **9/9**，18/18 帧数与桌面 `dp(noise=0)` 相等；逐 token **1902/1902 = 100%**。代价 **+32.5 MB/包、+146 ms/句** | `HANDOFF.md` §22.1/§22.5 |
| 4-13 | ✅ ORT 与 MS Lite 数值等价 | 同输入跑两个引擎 | — | — | `m_p max\|Δ\| = 5.484e-6`、`logs_p 1.222e-6`、帧数 230=230（<1e-4 PASS）；mel2wav 音频 **SNR 57.1 dB**（对照 fp16 档，差异即量化噪声） | `HANDOFF.md` §20.5 |
| 4-14 | ⚠️ ORT 首跑比 MS Lite 慢，但换来动态长度 | 换引擎 | t2m load **173 ms vs 36 ms**；推理 143 vs 122 ms；m2w 1786（动态 T=230）vs 1838（T256） | ORT session 初始化更重 | RTF 0.73 vs 0.74（打平）；价值在「PC 侧零转换 + 任意长度 + 不分档」 | `HANDOFF.md` §20.5/§20.8-2 |
| 4-15 | ✅ 无限长文本 = 分段推理 + 流式拼接 | 文本超 511 token | 超长会**静默截断**（`ids>511` 截到 510，后半句不念） | 静态图 `x[1,512]`、`T_MEL=1024` | 切分器（句末→次级标点→硬切 + 4 条避让）+ 段间 **150 ms** 静音 + 流式写 WAV；993 字 → **33 段 / 134.147 s**、渲染 162.25 s | `HANDOFF.md` §21.2/§21.5 |
| 4-16 | ⚠️ 帧数估算**不能逐 token 取整** | 分段器估每段帧数 | 289 字被切成 **19 段**（实际应 10 段），每段都被误判超限 | `dur` 进图后直接 `cumsum`，**没有逐 token 取整** | 用 `ceil(Σdur/speed)` 估；截断二次校验用真实 `Σdur` 并二分（`bisectChunk`，≤4 层） | `HANDOFF.md` §21.2 |
| 4-17 | ⚠️ 取消只能在段边界生效 | 长文生成中点取消 | `CANCELLED ... cancelLatency=4076ms` | `vitsms.run()` 在原生线程里跑、无法中断 | 接受「当前段算完再停」；要在段内中断得在 `vitsms.cpp` 加分块预测 | `HANDOFF.md` §21.7-1 |
| 4-18 | ✅ 长文内存不会线性涨 | 993 字长文 | 单段峰值 PSS 499,368 kB vs 1000 字 815,793 kB = **1.63×（<2×，达标）** | 已完成音频直接写文件，不驻留 | 峰值 = 一段的中间张量（`m_p/logs_p/y_mask` 各 192×1024 f32 ≈786 KB，`z`+`zPad`≈1.2 MB） | `HANDOFF.md` §21.6 |
| 4-19 | ✅ 单段路径必须与旧实现逐字节一致 | 给老代码加长文分支 | — | 回归风险 | `segs.length===1` 时原封不动走旧 `prepareSpeech()+synthesize()`；`writeWav()` 与旧 `DataView.setInt16` 量化逐字节一致（40 万字节 0 差异） | `HANDOFF.md` §21.4 |

---

## 5. 端侧 G2P（双前端 / 符号解耦 / 汉字词典 / 去浊 / 助词 / 时长）

| # | 结论 | 触发条件 | 现象 / 报错原文 | 根因 | 解法 | 出处 |
|---|---|---|---|---|---|---|
| 5-01 | ✅ 前端由 `cleaner` 决定，两套并存 | 模型 cleaner 不同 | 同一段文本两套音素风格 | `cjke_cleaners2` → **IPA**（`ko↑nn^itʃiwa`，68 符号）；`zh_ja_mixture_cleaners` → **罗马字**（`koNniʧiwa`，52 符号） | `frontendFor(cleaner)`：ipa / romaji；缺失时按符号数推断（68→ipa、52→romaji）并记日志 | `G2P_MULTI.md` §2 |
| 5-02 | ✅ 符号表解耦（id 来自**模型自己的** `symbols`） | 给 52 符号模型念任意文本 | 旧方案整句回退包内示范句 | 旧实现用固定 68 表下标 | `mapPhonemes()` 贪心最长匹配目标表；缺的音素**丢弃 + 计数 + 记日志**，绝不越界；守卫 `dropped/(kept+dropped) ≤ 30%` | `G2P_MULTI.md` §3/§5 |
| 5-03 | ❌ 符号表不一致会**静默**出错 | 68 符号 G2P 喂 52 符号模型 | **MS Lite 不报错**，只读越界 embedding → 输出「像语音但内容错」；实测 `mel=166/1.927 s`（正确应 247 帧/2.868 s） | id 是表下标，越界读不触发检查 | 守卫 `g2pMatches`（§16）→ 升级为 `g2pGuard`（§19）；不匹配回退包内示范句 + toast/hilog | `HANDOFF.md` §15.9/§19.3 |
| 5-04 | ✅ 日语汉字词典直接从 pyopenjtalk 的 `sys.dic` 派生 | 端上要读汉字 | 无网络、无服务可用 | 桌面 cleaner 用的就是 naist-jdic，另做一套读音会与桌面不一致 | 解析 MeCab 0.996 二进制（72 B 头 + darts trie + token + feature CSV），取 **pron（第 9 段）**：382,407 词条 + 4,419 单字 = **12.25 MB / 12.33 MB**；Jōyō **2136/2136** 覆盖 | `HANDOFF.md` §17.3 |
| 5-05 | ✅ 纯最长匹配会被「跨词假词条」骗，要加汉字锚点（KALM） | 日语分词 | `傲慢な種族ですね` 被切成 `傲慢｜な種(なたね)｜族`；`お気遣い` 被切成 `お気(おき)｜遣い` | 词典里有跨词边界的假词条（`さい少`/`な種`/`お気`） | 若最长匹配从假名开头、而窗口内更靠后的汉字能匹配到伸得更远的词 → 从汉字重匹配：**1.63% → 1.44%（72 句全量）**，50 句验收 1.53% | `HANDOFF.md` §17.4 |
| 5-06 | ✅ 去浊（I/U）**必须做** | 两个无声辅音之间的 i/u | 不去浊时 HK416/xya 日语不一致率 **4.30%** | pyopenjtalk 把 i/u 标成 `I`/`U`（IPA 分支变 `i*`/`ɯ*`、罗马字分支保留大写），两者都是两套表里的**独立符号** | 规则「前一个 ∈ `ksthpʃʧʦf` 且（后一个 ∈ 同类∪{Q} 或 句末/标点）」→ i→I、u→U；**4.30% → 1.281%**（Tong 0.885% → 0.531%） | `G2P_MULTI.md` §2.3 |
| 5-07 | ⚠️ 片假名 ハ/ヘ 永远读 `ha/he` | 假名 は/へ 既可能是助词也可能是音节 | `には` 被读成 `niwa`、`タイヘン` 变 `taieN` | 端上没有 mecab 词性 | 只按拼写：平假名 は/へ 才可能是助词 `wa/e`；这条把 `には/タイヘン` 拉回 `niha/taiheN` | `G2P_MULTI.md` §2.3、§7-2 |
| 5-08 | ⚠️ 线性时长模型封顶：短句误差 20%+ | 用 LUT+句级 ridge 预测时长 | 留出集 \|Δ\|：中文 mean **9.2%**/median 7.2%/p90 20.2%；日文 10.6%/5.7%/26.8%；**<60 token 的短句最差可 >20%**（离线候选 -12.20% / +21.98%） | 句首 blank 教师时长方差极大（1–52 帧），查表只能取均值 | 短句风险最高，长句（>150 token）多在 1–3%；彻底解决要把 `dp` 头搬上端 | `HANDOFF.md` §16.5/§16.10-4 |
| 5-09 | ✅ 搬 `dur.ms` 后时长误差归零 | 端上有时长头 | 中文 <10% 2/9 → **9/9**；日语 8/9 → **9/9** | — | 见 4-12；老包（无 `dur.ms`）自动回退 LUT（真机验证：`[dur] 包内没有 dur.ms（model=tongromaji）→ 时长回退 G2P/LUT`） | `HANDOFF.md` §22.1/§22.6 |
| 5-10 | ⚠️ `length_scale` 只能乘一次 | 前端按 `1/speed` 预缩放 dur，图里又乘 | 语速滑块呈**平方**效果（1.2× → 帧数掉到 0.69×） | 两处都缩放了 | `G2p.speech()` 输出**未缩放** dur，只由图内 `length_scale` 乘一次；真机复测 1.00→150 帧、1.20→**125 帧**（150.8/1.2=125.7） | `HANDOFF.md` §16.7 |
| 5-11 | ⚠️ 中文未移植 jieba 的 finalseg HMM | OOV 连续单字（`驻点`/`麾下`/`南鱼座`） | 端上多/少一个**词间空格** | HMM 会用 BMES 合并 OOV | 影响 25/5552 字符 = **0.45%**，不影响可懂度；要真对齐得移植 HMM | `HANDOFF.md` §16.3/§16.6 |
| 5-12 | ⚠️ 用户打假名 `きょう` 时端上是 `kyou`，桌面是 `kyoo` | 假名输入的长音 | 时长/听感略有差 | pyopenjtalk 在假名层做长音合并，端上不做 | 汉字词走词典读音（带 `ー`）时两边一致；纯假名输入需要用户写 `ー` | `G2P_MULTI.md` §7-3 |
| 5-13 | ⚠️ 端上没有重音/文节模型 | 日语产出 | 没有 `↑↓` 与文节空格（语调平） | 无 accent 模型 | 中文的 `→↑↓` 是**声调不能丢**；日语重音只影响韵律，可在验收时归一化去掉再比 | `G2P_MULTI.md` §7-1 |
| 5-14 | ⚠️ `tools\G2pCore.ts` 是 `.ets` 的手工副本 | 改了 `.ets` 忘了同步副本 | 离线评估**所有模型时长整体 ×0.4**，撞 `factor` 下限 | 用的是旧核心 | 重跑离线评估前先同步 `.ets → .ts`（§19.9 坑①） | `HANDOFF.md` §19.9 |
| 5-15 | ✅ 汉字表懒加载，内存可接受 | 首次 `lang=ja` | 基础表 **475 ms**；汉字表 **723–749 ms**（1.52–1.58×）；PSS **167,283 → 244,199 kB = 1.46×**（绝对 +76,916 kB ≈75 MB） | 382,407 词条 + 4,419 单字字符串 | 只在首次日语请求时加载、同进程只加载一次；`jaKanjiMax` 用 `Object.keys` 扫一遍后不保留 keys | `HANDOFF.md` §17.7 |
| 5-16 | ✅ 词典许可可交代 | 对外分发 | — | — | 读音派生自 **naist-jdic（BSD-3）**/open_jtalk，只分发派生的「词→假名」表；`g2p_joyo.txt` 的 grade 来自 kanjidic2（EDRDG, CC BY-SA） | `HANDOFF.md` §17.3 注 |

---

## 6. NPU 证伪（完整结论 + 数据，全文见 `NPU_PROBE.md`）

> **一句话**：手机上有麒麟 9030 Pro 的 NPU，系统里 NNRt/HiAI DDK 也在跑；但第三方 HAP 拿不到 `nnrt_device_service`，原始 `.ms` 过不了 DDK 图序列化。把图改写后 NNRT **真的在真机跑通了**（`status=0`、SNR 96.55 dB），但**比 4 线程 CPU 慢 35%**、冷启动多 2.0 s、小尺寸还会静默算错 → **不接入**。

| # | 结论 | 触发条件 | 现象 / 报错原文 | 根因 | 解法/判定线 | 出处 |
|---|---|---|---|---|---|---|
| 6-01 | ❌ 路线 1：MS Lite 的 NNRT/NPU delegate | `target=nnrt` + ACCELERATOR 加载 `Tong.mel2wav.t256.ms` | `NPU#1 nnrt/accelerator load ok=false loadMs=207 ... status=4294967295 msg=ModelBuildFromFile failed status=-1`（= `OH_AI_STATUS_LITE_ERROR`） | 图序列化失败（见 6-03） | 判定线：`ModelBuildFromFile` 返回 0 **且** `predictMs` 明显 <1200 ms | `NPU_PROBE.md` §2.2/§2.5 |
| 6-02 | ⚠️ `OH_AI_DeviceInfoCreate()` 能创建 ≠ 该 target 被支持 | 枚举设备 | cpu/gpu/kirin_npu/nnrt **四种都返回非空**；但 `kirin_npu` 实际 `IsValid# NPU is not supported.` | 真正的门槛在 Context 校验，不在 DeviceInfo 创建 | 不要用「能创建 DeviceInfo」当能力探测 | `NPU_PROBE.md` §2.1/§2.4 |
| 6-03 | ❌ 多输出 `Split` 卡在 HiAI DDK IR 构建 | 原始 mel2wav（4 个 `Split`，2 输出、`axis=1`、`[96,96]`） | `operator_impl.cpp SetInput(50)::"the source op[/flow/flows.6/Split] must has only one output"` → `Node /flow/flows.6/pre/Conv_unsqueeze_0 ExpandDims 0 not link input` → `Build Graph failed` → `failed to serialize IR model` | DDK 要求上游算子单输出 | 改写为 8 个单输出 `Slice`（主机 bit-identical） | `NPU_PROBE.md` §11.1/§11.2 |
| 6-04 | ❌ `HIAI_F` 只吃华为 DDK 预编译的离线模型 | 按名字选 `HIAI_F` | `NPU#2 nnrt/HIAI_F load ok=false loadMs=27`；`BuildOfflineModel# not third party model` | 该分支走离线模型路径（`.om` 一类） | 放弃（工程成本远超收益） | `NPU_PROBE.md` §2.3 |
| 6-05 | ❌ 随 SDK 分发的 `libmindspore_lite_ndk.so` 不支持 legacy `kirin_npu` | `target=kirin_npu` | `CAP kirin_npu/target-support load ok=false loadMs=0 status=4294967294`；`inner_context.cc:213 IsValid# NPU is not supported.` | NDK 版被裁掉 NPU target（与模型无关的**硬边界**） | 不要在这条路上花时间 | `NPU_PROBE.md` §2.4 |
| 6-06 | ⚠️ 路线 2：NNRt 能「看见」NPU，但拿不到硬件 | dlopen `libneural_network_runtime.so` + `OH_NNDevice_GetAllDevicesID` | 枚举成功：`NPU_ohos.boot.hardware.Kirin9030Pro_v2_0`（type 3 = accelerator）；同时 `avc: denied { get } for service=nnrt_device_service ... scontext=o:r:debug_hap:s0`、`get hdi service nnrt_device_service failed, -19`、`RegisterBackend failed` | 第三方/调试 HAP 无 `nnrt_device_service`（HDF，`hdf_socslt_service` 域）`get` 权限；`-19 = ENODEV` | 对「把现有 `.ms` 跑上 NPU」等价于不可用；release 签名只会更严 | `NPU_PROBE.md` §3.2 |
| 6-07 | ⚠️ NNRt 是算子级建图 API，不能加载 `.ms`/`.onnx` | 想直接用 NNRt | SDK 无 ArkTS 绑定（无 `@ohos.ai.nnrt.d.ts`）；只有 C 头文件与 `.so` | `OH_NNModel_AddOperation` 逐个 op 搭图 | 要用这条路等于重搭约 973 节点/1970 tensor 的图 → 放弃 | `NPU_PROBE.md` §3.1/§3.3 |
| 6-08 | ✅ 改写后 NNRT **真机跑通**（本任务最大进展） | 3 轮改写（Split→Slice / flip→Conv / conv 包 Reshape + fp32） | `NPU[F] load ok=true loadMs=1996`、`status=0`、`model_builder_impl.cpp BuildModel(42)::"build model success."` | — | 数值可信：NNRT vs 同模型 CPU `maxAbs=3.06e-05 / SNR=96.55 dB / corr=0.9999999994` | `NPU_PROBE.md` §11.0/§11.4 |
| 6-09 | ❌ 但 NPU 比 CPU **慢 35%** | 同一 `.ms`、4 线程、3 次取 median | NPU **2695 ms** vs CPU **1991 ms** = **0.739×**；RTF 0.91 vs 0.67 | 日志里**没有** `PreGraphSplit`/`CPUGraphExecutor::Init`（整图都给了 NPU），卡的是「跑得不快」 | 判定「不接入」 | `NPU_PROBE.md` §11.4 |
| 6-10 | ❌ T=8 时快 6.6× 但**算错** | `T_mel=8` | NPU **12 ms** vs CPU 79 ms = **6.583×**，但 `maxAbs=0.8399 / SNR=−13.79 dB / corr=0.0026`，高频能量暴涨（6–11 kHz 1372 vs 1.13） | 该 DDK/kernel 组合在「1-D conv + 极小 T」上会算错 | 静默错误是真接入的致命风险 | `NPU_PROBE.md` §11.4 |
| 6-11 | ✅ 理论上限被 decoder 锁死（解释为什么慢） | 算子级 FLOP 统计 | 总计算量 **170.8 GFLOP**，`/flow/*`（T=256）只占 **3.6 GFLOP / 2.1%**，decoder 占 **97.9%** | 形状是 `[1,C,T]`、末端 C 只有 32，中间要 NCHW↔NHWC 变换；NPU 在「1×T 一维卷积 + 超长 T」上利用率极低 | 就算把 flow 全放 NPU，上限也只有 ~2% | `NPU_PROBE.md` §11.5 |
| 6-12 | ⚠️ 每次冷启动多付 2.0 s 编译 | 首次加载 NNRT | `loadMs=1996` vs CPU 90 ms | DDK 编译 | 收益为负时代价无法接受 | `NPU_PROBE.md` §11.4/§11.5 |
| 6-13 | ⚠️ shell 里跑不了原生测试 ELF | 把 `ortprobe` 推到 `/data/local/tmp/` 再 exec | `Permission denied` | `data_local_tmp` 不允许 shell 域执行 ELF | 所有 ORT/NPU 验证都走 App 内 Ability（更接近真实链路） | `NPU_PROBE.md` §3.2 注；`HANDOFF.md` §20.8-1 |
| 6-14 | ✅ 设备侧旁证（NPU 真的存在） | — | `HIAI_Foundation_Init::"init hiai foundation success."`、`"DDK pipe is HCL."`、`version 109.636.120.010`；`NNRTDeviceDesc sorted, 1npu devices found`；`hiaiserver`(pid 1131) 在跑 NPU 任务 | — | 「设备有 NPU」成立、「我们的 App 能用它跑 VITS」不成立 | `NPU_PROBE.md` §4 |

**给后来者的判定线（可直接复用）**：`ModelBuildFromFile` 返回 0 → 且 `predictMs` 明显低于 CPU 基线（本项目 1200 ms）→ 且小/大尺寸都数值等价。任一不满足即判失败，**不要在「能跑」上继续投入**。

---

## 7. 鸿蒙工程（路径 / BOM / 签名 / ArkWeb / hdc / 锁屏 / 并行）

| # | 结论 | 触发条件 | 现象 / 报错原文 | 根因 | 解法 | 出处 |
|---|---|---|---|---|---|---|
| 7-01 | ❌ hvigor 拒绝非 ASCII 路径 | 在 `<PROJECT_ROOT>\...` 里构建 | 构建失败（路径解析异常） | hvigor 对中文路径不支持 | 构建副本放 **`<BUILD_DIR>\app`**（纯英文）；源工作区只做编辑，改完双向同步 | `HANDOFF.md` §3-1；`DEPLOY.md` §2 |
| 7-02 | ⚠️ 资源 JSON 带 UTF-8 BOM 会报错 | 用 PowerShell `Set-Content` 写 json5/json | `format is invalid` | 资源解析器不认 BOM | 写文件确保无 `EF BB BF`（`-Encoding utf8NoBOM` 或 python `encoding='utf-8'`） | `HANDOFF.md` §3-2 |
| 7-03 | ❌ 华为设备不认 OpenHarmony 自带证书 | 用 `OpenHarmony.p12` 签 HAP | `fail to verify pkcs7` | 华为校验 AGC/DevEco 自动签名材料 | 用 DevEco 自动签名（`default_app_*.p12/p7b`）；**命令行 hvigor 能直接用该材料签名** | `HANDOFF.md` §3-7；`DEPLOY.md` §2 |
| 7-04 | ⚠️ `signingConfig` 与 `targetSdkVersion` 写法 | 手工改 `build-profile.json5` | 签名不生效 / 构建报错 | 字段语义 | `products[].signingConfig` 必须写成签名配置名（如 `"default"`）；`targetSdkVersion: ""` 要删 | `HANDOFF.md` §3-5 |
| 7-05 | ⚠️ `app_name` / `$media:app_icon` 有唯一性约束 | 加了 AppScope 又加 entry | 编译报重复/找不到资源 | 资源合并规则 | `app_name` 不能同时出现在 AppScope 与 entry；`$media:app_icon` 两处都要放 PNG | `HANDOFF.md` §3-3/§3-4 |
| 7-06 | ❌ ArkWeb 里 `resource://rawfile` 不支持 `fetch/XHR` | WebView 方案加载模型/资源 | `Failed to fetch` | 该 scheme 没有网络栈 | 端上推理**不要走 WebView**；新 SDK 的拦截 API 是 `WebSchemeHandler` | `HANDOFF.md` §3-6；`ARCHITECTURE.md` §3 |
| 7-07 | ✅ `hdc shell` 写不了沙箱/Download，但 `hdc file send` 可以 | 想 push 模型/取 WAV | `mkdir: Permission denied`（uid 2000 shell，SELinux 拒） | shell 域无权限；`file send` 由 **hdcd** 执行 | 自动化：`hdc file send` 到 `/storage/media/100/local/files/Docs/Download/`，再用 App 文件选择器导入；`hdc file recv` 反向取 `files/vits_native.wav` | `HANDOFF.md` §15.4；`EMULATOR.md` §4 |
| 7-08 | ⚠️ 真机锁屏时启动失败 | 锁屏状态下 `aa start` | `10106102 ... screen is locked` | 系统限制 | 先 `hdc shell power-shell wakeup` 或手动解锁 | `HANDOFF.md` §3 注/§11.4 |
| 7-09 | ⚠️ 改过 `rawfile` 后必须删中间目录 | 换 `rawfile\models\*.ms` 再构建 | `Failed to delete ...\rawfile\models\xxx.ms` | 中间产物锁/残留 | `Remove-Item -Recurse -Force entry\build\default\intermediates\res` 再构建 | `HANDOFF.md` §18.9；`EMULATOR.md` §1 注 |
| 7-10 | ⚠️ `uitest ... keyEvent Back` 在无键盘时会退出 App | 自动化脚本拿 Back 当万能返回 | App 退出前台 | Back 是系统返回键 | 只在「键盘/选择器已打开」时按 Back；否则用 `aa start` 重新拉前台 | `HANDOFF.md` §19.9 坑② |
| 7-11 | ⚠️ `uinput` 点击可能重复触发 | 自动化点击「生成语音」 | 同一次点击执行两次合成 | 注入事件残留 | 验收用 **hilog 计数**而不是只看截图 | `HANDOFF.md` §13-7 |
| 7-12 | ⚠️ 模拟器 x86_64 慢 5–9× | 在模拟器测性能 | 首测 `m2w=45557ms` vs 真机 8773 ms；UI 版实测 m2w 9.6–25.6 s，渲染 10–26 s | x86_64 无 arm 优化 + 模拟开销 | 模拟器只验流程/UI/导入/删除/取消；**性能基准只能真机** | `EMULATOR.md` §2；`HANDOFF.md` §18.6/§18.8-10 |
| 7-13 | ⚠️ 多个 agent 并行改同一工程会互相覆盖 | 两个子任务同时改 `<BUILD_DIR>\app` | 构建产物互相顶掉；一次装机打断了另一方的验收（3 条数据被污染） | 共享构建目录 | 划分写作用域；构建/装机**只由一方负责**；文档里写明「本节验收来自哪一版」 | `HANDOFF.md` §15.8 注；`NPU_PROBE.md` §11.7 |
| 7-14 | ⚠️ 屏幕坐标会变，不要写死 | 换布局/换构建后自动化点击 | 点空了/点错卡片（点最右 80 px 会触发系统侧滑返回） | 布局随内容变化 | 用 `uitest dumpLayout` 现算坐标（`dev22.ps1`），并避开边缘手势区 | `HANDOFF.md` §18.9/§22.9 |

---

## 8. 工程化（打包 / 目录即模型 / 多引擎 / 可证伪原则）

| # | 结论 | 触发条件 | 现象 / 报错原文 | 根因 | 解法 | 出处 |
|---|---|---|---|---|---|---|
| 8-01 | ✅ EXE 用 **onedir + pywebview + 隐藏 uvicorn** | 要一个双击即用的桌面应用 | — | 把 torch 打进单文件不可行（GB 级） | PyInstaller onedir：exe **9.8 MiB** + `_internal` **76.6 MiB** ≈86 MB；模型/torch 留在本机 venv | `README.md`「打包 EXE」 |
| 8-02 | ⚠️ 打包后 `__file__` 在 `_internal` | 用了相对路径读资源 | `FileNotFoundError` | `sys._MEIPASS` 语义 | 所有相对路径按 frozen 分支处理（`engine.STUBS` 就是范例） | `CONTEXT.md` §4.2 |
| 8-03 | ✅ **目录即模型** | 用户想加角色 | — | 硬编码模型清单不可扩展 | 扫根目录第一层；`model.json` 可选；权重头/文件名兜底；UI 显示「缺什么」；三个根目录 `models_out` / `VITS标准模型` / `community_models` 按 id 去重保留最高版本 | `ADD_MODEL.md` §1/§4 |
| 8-04 | ✅ 动态加载三件套 | 端上要换模型 | — | — | 约定目录（`filesDir/models/<id>/`）+ 同名 `model.json` 元信息 + 「版本高者覆盖」；导入走**系统文件选择器**（沙箱限制绕不过） | `HANDOFF.md` §8/§15.4 |
| 8-05 | ✅ 多引擎共存用「有 ONNX 才走 ORT」分流 | 同一个 App 要同时支持 `.ms` 与 `.onnx` | — | 两条链路的模型契约不同 | `OrtEngine.hasOnnx(dir)` 分流，返回结构与 `NativeTestResult` 1:1；`init`/`unloadAll`/`activate` 各加一行 ORT 生命周期；同进程先 ORT 再 MS Lite 互不影响 | `HANDOFF_ORT.md` §2/§6；`HANDOFF.md` §20.3 |
| 8-06 | ✅ **实验必须可证伪**：先写判定线 + 有界尝试 | 任何"能不能上 NPU/换引擎/换时长模型"的探索 | — | 没有判定线就会无限试 | 例：NPU 定「每路最多 2 次加载、改写 3 轮即判定」；判定线「build 返回 0 且 predict <1200 ms」；结果 3 轮后如实判失败 | `NPU_PROBE.md` §0/§11.0 |
| 8-07 | ✅ 验收要参数化，不看截图备注 | 写验收报告 | — | 截图会挂错版本 | 坐标用 `dumpLayout` 现算；数字取 hilog 的 `SYNTH OK` 行；WAV 用 `(bytes-44)/2/sr` 复核；离线预测与真机逐项对照（差 −0.1%～−0.3%） | `HANDOFF.md` §21.5 |
| 8-08 | ✅ 打包器**只有一份实现** | 桌面 UI 也要「导出到手机」 | — | 两份实现必然漂移 | 桌面 `app/backend/ondevice.py` **import 复用** `make_ondevice_model.py`；实测两边产物的 `.ms` SHA256 完全相同 | `README.md`「导出到手机」 |
| 8-09 | ✅ 打补丁脚本要「检测到已打过就报错退出」 | 给共享树打结构补丁（长文本功能） | — | 幂等补丁第二次会破坏锚点 | `long_text_patch.py` 对「已打补丁/被别人改过锚点」的树**直接报错退出**（刻意设计） | `HANDOFF.md` §21.8 |
| 8-10 | ✅ **一份代码两端跑**：`.ets` 复制成 `.ts` 用 Node 24 直跑 | 端上算法要离线回归 | — | 装一次机才知道对错，太慢 | `G2pCore.ets`/`TextSplitter.ets` → `.ts`（**不改一行**）+ `g2p_node.mjs`/`text_splitter_test.mjs`；50+50 句一致性、54 项切分断言都靠它 | `HANDOFF.md` §16.9/§21.8 |
| 8-11 | ⚠️ 端上包体积是产品约束，不是技术细节 | 四档全带 vs 只带两档 | — | mel2wav 每档 ~47 MB | 四档 ≈**212 MB**（+`dur.ms` 32.5 MB）；`--tiers 128,256` ≈130 MB；档位不全时超长句**报错不静默截断** | `HANDOFF.md` §15.6-2/§22.7 |

---

## 9. 数据与评测（CER / 参考音 / 音色 / 内存口径）

| # | 结论 | 触发条件 | 现象 / 报错原文 | 根因 | 解法 | 出处 |
|---|---|---|---|---|---|---|
| 9-01 | ✅ CER 的完整口径必须写死 | 报质量数字 | — | 口径不同数字无意义 | 固定 6 句（ja 4 + zh 2，`trainer/eval/sentences.json`）→ 合成 → **Vosk 转写** → 字错率；`temperature=1.0` **单次采样** | `DATASETS.md` §7；`manifest.json.metrics.protocol` |
| 9-02 | ⚠️ 单次采样波动 ±0.1 | 重测同一模型 | 「再测一次变差 0.1」 | 采样随机性 | 要比较就同口径多次取均值；**不要把 0.1 的差当回归** | `CONSUMER.md` §4 |
| 9-03 | ✅ CER 0.06–0.3 都算正常 | 判「质量是否正常」 | — | — | 0.06≈逐字正确；0.3≈能听懂但错字多；三模型 0.120 / 0.153 / 0.109 | `CONSUMER.md` §4 |
| 9-04 | ✅ 参考音决定音色（3–10 s，无 BGM，与 `ref.txt` 逐字一致） | 换参考音 | 音色不像 / 串音 | 参考音是音色锚点 | HK416 换 `HK416_WIN_JP`（F0 **238**）后音色才贴合；参考音 4.25 / 4.47 / 5.68 s | `manifest.json`；`README.md` FAQ 4 |
| 9-05 | ✅ 音色用 `timbre_self`（LTAS 自匹配）度量 | 判断「像不像本人」 | — | CER 不衡量音色 | `timbre_self`：HK416 **0.128**、Tong 0.118、xya **0.184**；`timbre_ok = yes` 全通过 | `CONTEXT.md` §5；`ADD_MODEL.md` §10.9 |
| 9-06 | ⚠️ 内存必须用 `hidumper --mem <pid>` 的 `Total Pss` | 判断有无泄漏 | `dumpsys meminfo` 在这台机不可用、`/proc/*/smaps_rollup` 读不到 | 鸿蒙没有 Android 的工具链 | 用 `hidumper`；口径要注明「冷启后第一次」；注意 ArkTS **懒回收**（boot 瞬间 P0 曾 229,705 kB，滚动后回落到 167,283 kB） | `HANDOFF.md` §17.7 |
| 9-07 | ✅ 静音比是数据质量的主指标 | 评估素材干净度 | — | — | 20 ms 帧 RMS→dB；门限 = 10 分位噪声 + `max(8, 0.35×SNR)` dB；静音比 = 1 − 有声帧占比。HK416 22.1% / Tong 24.5% / xya 29.3% | `DATASETS.md` §6/§7 |
| 9-08 | ✅ 长句风险要提前量 | 素材含 30–60 s 长句 | 训练 OOM / 对齐失败 | — | HK416 最长 34.56 s、Tong 58.31 s、xya ≤15 s；切分到 ≤15 s 最稳 | `DATASETS.md` §6 |
| 9-09 | ✅ 端上「帧数对齐」比 CER 更硬的验收 | 端上改了 G2P/时长 | — | 目标模型不在端上，算不了 CER | 用「设备 mel 帧 vs 桌面 `dp(noise_scale_w=0)` 帧」逐句比：§22 做到 18/18 相等；§16 做到 5/5 <10% | `HANDOFF.md` §16.7/§22.5 |
| 9-10 | ✅ 中文天然更差（同模型内） | Tong 的 ja vs zh | `cer_ja_mean 0.157` vs `cer_zh_mean 0.429` | 中文靠日语参考音驱动，字数越多越容易串 | 中文文本宜短句；Tong 是唯一有中文语料的模型 | `CONSUMER.md` §4 |
| 9-11 | ⚠️ 所有素材仅个人/研究，非商业 | 对外交付 | — | 三个数据集全部是第三方作品语音 | 明示禁止商用/再分发原始音频或 wiki 抓取件；合成音频进公开产品需另行授权 | `DATASETS.md` §8 |

---

## 10. 如果重做这个项目，我会怎么做

1. **先定「端上能力边界」再动手**：第一天就写清「只做经典 VITS v1 22.05 kHz / 静态 shape / 无 G2P → 后来补」这张表，避免中途才发现 GPT-SoVITS 根本上不了端（`ARCHITECTURE.md` §2）。
2. **把「图能不能进 MS Lite」做成自动审计**：`NonZero/GatherND/ScatterND/GatherElements/Pow/RandomNormalLike` 计数 + `--infer=true` 试转，进 CI 前置；而不是每次手工发现（§3-03、§3-13 的 `audit` 子命令已经是雏形）。
3. **时长不要走 LUT 弯路**：第一次就上 `dur.ms`（`enc_p` + dp reverse@z=0）。LUT 花了 §16/§19 两轮，最后还是被 `dur.ms` 一次归零（中文 2/9 → 9/9），成本 +32.5 MB/包 换来 0 误差，划算（§4-12、§5-08）。
4. **符号表从第一天就和 cleaner 一起参数化**：`symbols/cleaner/dur` 全放 `model.json`，端上按模型走前端与映射。§15.9 那次「越界读 embedding 还不报错」的隐错，是本项目最危险的一类 bug（§5-02、§5-03）。
5. **签名/权限/路径这三件事先花半天一次性打通**：ASCII 构建目录、DevEco 自动签名、`hdc file send` 到 Download。这三条各卡过一整轮（§7-01、§7-03、§7-07）。
6. **性能优化按「档位 > 线程 > 引擎」排序**：分档 vocoder 8.8 s → 1.6 s（5×），线程与亲和性反而更差（4 线程最优），引擎替换只是打平（§4-06、§4-09、§4-14）。
7. **UI 与推理同时做**：真机验收时「工程页」会被要求整体重做（§18 整页重写 877→1672 行）；对标桌面令牌成本远低于返工。
8. **每个新功能都留一个「单段/单句回归」基线**：§21 改动之所以敢合，是因为 16 字中文 `tokens=159 mel=200 samples=51200` 一字节不差（§4-19）。
9. **验收写成脚本 + hilog 计数，不写「我看过了」**：坐标现算、数字取 `SYNTH OK` 行、WAV 用字节复核；`uinput` 会重复触发点击（§7-11、§8-07）。
10. **证伪也要交付产物**：NPU 那条路最终没接入，但产出 `Split→Slice`/`flip→Conv` 的改写脚本、等价性验证与 0.74× 的明确数字——这比「试过，不行」有价值得多（§6、`NPU_PROBE.md` §11.7）。

---

## 附录 A：报错原文 → 条目索引（可检索）

| 关键字（可直接 Ctrl+F） | 条目 |
|---|---|
| `unsupported gloo device` / `Default process group has not been initialized` | 1-05 / 1-06 |
| `unpickling stack underflow` | 1-04 |
| `OOM at 10.7 GB` / `torch.OutOfMemoryError` | 1-08 |
| `prompt_lang` / 输出只有 0.3 秒 | 2-01 |
| `ModuleNotFoundError: jieba_fast` | 2-13 |
| `x is dynamic shape and will not be pre-infer` | 3-01 |
| `PowFusion` / `Mul(x,x)` | 3-02 |
| `InferShape fail! node: /dp/flows.7/GatherND` | 3-03 |
| `Could not find an implementation for ConvInteger node` | 3-04 |
| `NNACL where op failed ret 137` | 3-06 / 3-13 |
| `0xC0000135` | 3-08 |
| `must has only one output` | 3-09 / 6-03 |
| `strides(4294967295) should be greater than 0` | 3-10 / 6-08 |
| `input0 dtype should be one of [DT_FLOAT...]` / `not equals to["input1Type_"]` | 3-11 |
| `not support permuteCase!` | 3-12 |
| `THREAD_BLOCK_6S` | 4-01 |
| `napi_uint8_array` | 4-04 |
| `add_blank` / 59 帧 vs 230 帧 | 4-05 |
| `packZ` / channel-major | 4-07 |
| `logw ≡ 0` / 每 token 1 帧 | 4-11 |
| `CANCELLED ... cancelLatency` | 4-17 |
| `g2pMatches` / `音素表 52 符号 ≠ 端上 G2P 的 68 符号` | 5-03 |
| `naist-jdic` / `sys.dic` / `KALM` | 5-04 / 5-05 |
| `4.30%` / 去浊 I/U | 5-06 |
| `factor` 下限 / 时长 ×0.4 | 5-14 |
| `status=4294967295` / `ModelBuildFromFile failed status=-1` | 6-01 |
| `build model success` / `status=0` | 6-08 |
| `not third party model` | 6-04 |
| `IsValid# NPU is not supported.` | 6-02 / 6-05 |
| `nnrt_device_service` / `RegisterBackend failed` / `-19` | 6-06 |
| `format is invalid`（BOM） | 7-02 |
| `fail to verify pkcs7` | 7-03 |
| `Failed to fetch`（`resource://rawfile`） | 7-06 |
| `10106102 ... screen is locked` | 7-08 |
| `Failed to delete ...\rawfile\models\*.ms` | 7-09 |
| `Permission denied`（hdc shell mkdir） | 7-07 |

---

## 附录 B：证据不足 / 推测（🟡，勿当结论引用）

| 项 | 现状 | 建议 |
|---|---|---|
| whisper 幻觉的具体样本（`アアアア…` / `eat eat eat`） | 仅见旧版 `KNOWLEDGE.md` 记录，**没有落盘证据文件**；上游 `PIPELINE.md` 只写「会复读/幻觉」 | 引用时用「短片段 ASR 建议 Vosk（`PIPELINE.md` §2）」，不要引用具体字符串 |
| 「wiki 对齐 53/58 命中」 | 旧记录；现在的正式数字是 **HK416 53/54 = 98.1%**（`DATASETS.md` §1）与 Tong 剧情 **121/216**（`PIPELINE.md` §2） | 用后两个 |
| Vosk 置信区间「0.79–0.86」 | 旧记录；正式记录的只有 xya 平均 conf **0.79**（`DATASETS.md` §1） | 用 0.79 |
| s2「≤30 条 ×20 epoch ≈3 分钟」、s1「10 epoch ≈61 秒」 | 旧记录；正式基线是 **54 条 ×80 epoch ≈26 min**、s1 10 epoch **60–110 s** | 用正式基线 |
| 真实 v2 权重（非构造） | 本机无真实 v2 公开权重，用 v1 权重按 v2 结构（322→732 / `ref_enc` 1025→704）构造验证 | 只能说「v2 网络分支可用」，**不能说 v2 音质已验证**（`ADD_MODEL.md` §10.1 注） |
| `--onnx <dir>` 打包路径 | 逻辑与 `--dir` 后半段相同，未单独实跑一轮（`HANDOFF.md` §15.2） | 首次使用请先用 `inspect` 校验包 |
| 长文失败降级（「第 N 段失败」） | 代码链路已实现，**未在真机人为造失败**（§21.7-4） | 造法：把某个 `mel2wav.t*.ms` 改成 0 字节后生成 |
| 守卫分支「符号缺失 >30%」 | 只在 Node 侧验证，真机构造不出这样的包（§19.8-6） | 需要时用 `make_degraded_pack.py` 造 IPA/romaji 错配包 |
| 模拟器上的 ORT 引擎 | `.so` 已随 HAP 打包（15.0 MB），**未实测**（§20.8-4） | 要验就先在 `127.0.0.1:5555` 跑 ORT 包，注意慢 5–9× |
| 5000 字输入上限 | 实测到 1000 字（33 段 / 162 s），5000 字是线性外推（§21.7-7） | 真要支持先做后台任务 + 断点续算 |
| 「fp16 不提速」 | 基于 6.07 vs 6.05 ms/帧（单次测量，§14.7-4） | 幅度小于平台抖动（±10%），结论方向可靠、幅度别引用 |
| NPU `T=8` 静默算错 | 单次观察（`SNR=−13.79 dB / corr=0.0026`），未做多 seed 复现 | 作为「风险证据」引用，不要当「必然」 |
| 「端上 RTF 0.62」 | 旧版记录（22.05 kHz + 分档），后续 §14 实测 0.67–0.72（日语）/0.84–0.86（中文） | 用 §14.1 的区间 |
| converter 缺 MinGW DLL 的 `0xC0000135` | 旧版记录；本轮所有转换都通过 `$env:PATH` 前置 `lib` 目录调用，未复现该错误，也未找出完整缺失清单 | 遇到时按「PATH 加 `converter-2.5.0\lib`」试；不要引用具体 DLL 名单 |
