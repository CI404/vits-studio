# 交付清单（DELIVERY）

> 用途：把「这次到底交了什么、在哪、怎么证明它没坏」写成一张可核对的表。
> 读者：接手的开发者 / 验收方 / 其它项目。
> 口径：只列**本机真实存在且实测过**的东西；未经真机或未经复现的，一律在「证据强度」列标注。
> 生成时间：2026-11-26（数据取自当日 19:5x 的文件系统实况 + 各交付节实测记录）。
> 配套文档：[`KNOWLEDGE.md`](KNOWLEDGE.md)（为什么这么做）、[`PROJECT_MAP.md`](PROJECT_MAP.md)（工作区地图）。

**状态图例**：✅ 已验收（有真机/实跑证据） ｜ 🟡 可用但未逐项验收 ｜ ⛔ 明确不做/不支持 ｜ 🔧 仅工程入口（验收临时件，非发布物）

---

## 0. 一页速览

| # | 交付物 | 一句话 | 绝对路径 | 体量 | 状态 |
|---|---|---|---|---|---|
| 1 | 桌面应用 | GPT-SoVITS v1/v2/v2Pro/v2ProPlus 三角色合成器（窗口 UI + 本地 HTTP） | `<PROJECT_ROOT>\app\dist\VITS Studio\VITS Studio.exe` | exe 9.8 MiB；整目录 ≈86 MiB | ✅ |
| 2 | 鸿蒙应用 | 离线经典 VITS 合成（NAPI + MindSpore Lite，可选 ORT 引擎） | `<BUILD_DIR>\app\entry\build\default\outputs\default\entry-default-signed.hap` | 307,823,177 B（293.6 MiB） | ✅ 真机+模拟器 |
| 3 | 自有模型 ×3 | GPT-SoVITS v2Pro s1+s2 微调，32 kHz | `<PROJECT_ROOT>\models_out\{HK416,Tong,xya}` | 836.4 MiB（整目录） | ✅ |
| 4 | 标准分发包 ×3 | 同上模型的对外分发版（含 SHA256/试听/metrics） | `<PROJECT_ROOT>\VITS标准模型\*_VITS模型` | 831.5 MiB | ✅ |
| 5 | 端上模型包 | 手机可导入的 `<id>.zip`（经典 VITS v1，22.05 kHz） | `<BUILD_DIR>\out\packs\{xya,hk416,tong}.zip` | 212.1 / 212.1 / 129.6 MiB | ✅ 真机导入出声 |
| 6 | 工具链 | 打包 / 转换 / 构建 / 签名 / 验收 / G2P 一致性 | `<PROJECT_ROOT>\harmony-ondevice\tools\` | — | ✅ |
| 7 | 技术文档 | 端上全貌 §0–§23、NPU 证伪、G2P 设计、证据 | `<PROJECT_ROOT>\harmony-ondevice\docs\` | 483 文件 / 65.8 MiB 证据 | ✅ |
| 8 | 训练端 | 配置驱动训练/评估/打包流水线 | `<PROJECT_ROOT>\trainer\` | 16 文件 / 0.1 MiB（脚本） | ✅ |

**两条最短验证路径**（细节见 §7）：

```powershell
# 桌面：起后端 → 健康检查 → 合成一句
<VITS_ENV>\venv-modern\Scripts\python.exe <PROJECT_ROOT>\app\backend\server.py --port 7788
curl.exe -s http://127.0.0.1:7788/api/health

# 端上：装 HAP → 启动 → 看日志里的 SYNTH OK
& 'C:\Program Files\Huawei\DevEco Studio\sdk\default\openharmony\toolchains\hdc.exe' `
    install -r '<BUILD_DIR>\app\entry\build\default\outputs\default\entry-default-signed.hap'
```

---

## 1. 桌面版：VITS Studio

### 1.1 EXE 与整目录构成

| 项 | 值 | 校验命令 |
|---|---|---|
| EXE | `<PROJECT_ROOT>\app\dist\VITS Studio\VITS Studio.exe` · 10,288,009 B | `Get-Item '<上面路径>' \| Select Length` |
| 运行时依赖目录 | `<PROJECT_ROOT>\app\dist\VITS Studio\_internal\` · 159 文件 / 76.6 MiB（Python 3.12 + pywebview + pythonnet + PIL + numpy + yaml + cryptography） | `Get-ChildItem '...\_internal' \| Measure-Object` |
| 日志 | `<PROJECT_ROOT>\app\dist\VITS Studio\logs\{desktop.log,server.log}`（首次运行后生成） | 打开即看 |
| 导出产物（可选） | `<PROJECT_ROOT>\app\dist\VITS Studio\ondevice_out\hk416.zip` · 187.7 MiB | `Get-ChildItem '...\ondevice_out'` |
| 整目录合计 | **274.2 MiB**（163 文件）；**不含 `ondevice_out\` 时 ≈86.4 MiB**，与 `app/README.md`「合计约 86 MB」一致 | `Get-ChildItem '...\VITS Studio' -Recurse -File \| Measure-Object Length -Sum` |

> 分发时必须**整个 `VITS Studio` 文件夹**一起拷；只拷 exe 启动失败（`app/README.md`「打包 EXE」）。
> 加 `ondevice_out\` 的 187.7 MiB 是「导出到手机」示例产物，不属于运行时必需。

### 1.2 启动方式（三种，按使用者区分）

| 场景 | 命令 | 说明 |
|---|---|---|
| A 最终用户 | 双击 `<PROJECT_ROOT>\app\dist\VITS Studio\VITS Studio.exe` | pywebview 窗口 + 子进程 FastAPI 绑 `127.0.0.1:<随机端口>`；关窗即退出（调 `/api/shutdown`） |
| B 开发者 | `<VITS_ENV>\venv-modern\Scripts\python.exe <PROJECT_ROOT>\app\desktop.py`（或双击 `app\启动开发模式.bat`） | 后端固定 7788，前端热改 |
| C 只起后端 / 手机联调 | `...\python.exe app\backend\server.py --host 0.0.0.0 --port 7788` | 手机连 `http://<PC-IP>:7788`（`app/README.md`「场景 C」） |

> ⚠️ 不要同时开 EXE 和一个手工后端：两份权重各占一份显存，12 GB 会 OOM（`app/README.md` 场景 B 注）。

### 1.3 硬依赖（不在安装包里，README 已声明）

| 依赖 | 绝对路径 | 缺了会怎样 |
|---|---|---|
| Python 环境（torch 2.8.0+cu129） | `<VITS_ENV>\venv-modern\Scripts\python.exe` | 启动失败，`logs\desktop.log` 有原因 |
| GPT-SoVITS 仓库 + 底模 | `<VITS_ENV>\GPT-SoVITS`（`GPT_SoVITS\pretrained_models\`） | 加载模型即抛异常 |
| 模型目录 | `<PROJECT_ROOT>\models_out`（默认；可 `--models` 覆盖，多根用 `;`） | 列表为空 |
| GPU | ≥8 GB 显存（本机 RTX 5070 Ti Laptop 12 GB） | 退化到 CPU（很慢）或 OOM |
| ffmpeg（PATH） | `<VITS_ENV>\bin` | GPT-SoVITS 内部调用失败 |

换机器时用 `config.json`（exe 同级）或环境变量：`VITS_PYTHON` / `VITS_MODELS`，优先级 **环境变量 > config.json > 内置默认**（`app/README.md`「换机器 / 路径不同」）。

### 1.4 已验证功能

| 功能 | 结果 | 证据 / 校验 |
|---|---|---|
| 3 个内置模型列出 + 卡片标签（版本/CER/语言） | ✅ | `GET /api/models`（`app/docs/API.md` §4.2） |
| 合成 WAV（`/api/tts`，二进制 `audio/wav`） | ✅ 32 kHz / PCM16 | `curl.exe -X POST .../api/tts --data-binary "@body.json" -o out.wav` |
| 响应头 | ✅ `X-Audio-Seconds` / `X-Render-Seconds` / `X-Sample-Rate` | `curl.exe -s -D - -o out.wav ...` |
| 单模型驻留 + 串行推理 | ✅ 换模型约 15 s 重载 | `app/README.md` FAQ 1/2 |
| 目录即模型（丢文件夹 → 重新扫描） | ✅ | `POST /api/models/reload`（`ADD_MODEL.md` §1/§4） |
| 社区包兼容（v1/v2/v2Pro/v2ProPlus 共 9 用例） | ✅ 9/9 | `app/docs/ADD_MODEL.md` §10.9 |
| v3/v4/v5 明确报错（不静默失败） | ✅ | 同上 §10.1 |
| 加模型界面（本地目录 / HuggingFace / 免训练零样本） | ✅ | `ADD_MODEL.md` §6/§11 |
| 「导出到手机」打包端上 zip（含自检 + hdc 推送） | ✅ `xya` 四档 197 MB / 44.5 s / 9 条目 | `app/docs/API.md` §4.8、`ADD_MODEL.md` §12、截图 `app\docs\evidence\ondevice_0*.png` |
| 按钮/接口一致性 | ✅ 24 行端点表 | `app/docs/API.md` §2 |

### 1.5 校验命令（复制即用）

```powershell
$py = '<VITS_ENV>\venv-modern\Scripts\python.exe'
# 健康检查
& $py <PROJECT_ROOT>\app\backend\server.py --port 7788 &
curl.exe -s http://127.0.0.1:7788/api/health
# 合成（请求体写文件，避免 PowerShell 吃引号）
'{"model":"Tong","text":"こんにちは、今日はいい天気ですね。","lang":"ja","speed":1.0}' |
    Set-Content <PROJECT_ROOT>\_work\body.json -Encoding utf8
curl.exe -s -X POST http://127.0.0.1:7788/api/tts -H "Content-Type: application/json" `
    --data-binary "@<PROJECT_ROOT>\_work\body.json" -o <PROJECT_ROOT>\_work\out.wav
# 校验 WAV：应为 44 字节头 + PCM16
# 秒数 = (bytes-44)/2/32000
curl.exe -s -X POST http://127.0.0.1:7788/api/shutdown
```

### 1.6 不交付 / 已知限制

| 项 | 状态 | 说明 |
|---|---|---|
| 把 torch / GPT-SoVITS 打进 EXE | ⛔ | 只在 `_internal` 带 Python 运行时；模型与 torch 从本机环境读 |
| 单文件 `--onefile` 打包 | ⛔ 不推荐 | 每次启动解包慢 2–5 s，排错难（`app/README.md`） |
| 端上跑 GPT-SoVITS | ⛔ | 见 §2.3 与 `harmony-ondevice/docs/ARCHITECTURE.md` §2 |
| 并发合成 | ⛔ | 设计为串行；并发只会排队甚至 OOM（`CONSUMER.md` §5-10） |

---

## 2. 鸿蒙端：`com.vitsstudio.ondvice`

### 2.1 HAP（发布候选）

| 项 | 值 | 校验 |
|---|---|---|
| 签名 HAP | `<BUILD_DIR>\app\entry\build\default\outputs\default\entry-default-signed.hap` · **307,823,177 B（293.6 MiB）** · 2026-11-26 19:34:48 | `Get-Item '<路径>' \| Select Length,LastWriteTime` |
| 未签名 HAP | 同目录 `entry-default-unsigned.hap` · 307,466,280 B | 同上 |
| 包名 / Ability | `com.vitsstudio.ondvice` / `EntryAbility` | `hdc shell bm dump -n com.vitsstudio.ondvice` |
| 构建来源 | **必须** 从 ASCII 路径 `<BUILD_DIR>\app` 构建（hvigor 拒中文路径）；源码副本在 `<PROJECT_ROOT>\harmony-ondevice\app`，改动需双向同步 | `HANDOFF.md` §2/§3 |
| 运行库 | `libvitsms.so`（NAPI → `libmindspore_lite_ndk.so`）、`libortms.so` + `libs/{arm64-v8a,x86_64}/libonnxruntime.so` | HAP 内 `libs/` |
| 内置模型（rawfile） | `Tong.text2mel.ms` 30.0 MB、`Tong.dur.ms` 32.5 MB、`Tong.mel2wav{,.t128,.t256,.t512}.ms` 46.8–48.9 MB | `<PROJECT_ROOT>\harmony-ondevice\app\entry\src\main\resources\rawfile\models\` |
| 内置 G2P 表 | `rawfile\g2p\`：`zh_char` 0.75 MB、`zh_phrase` 1.89 MB、`zh_jieba` 6.91 MB、`ja_kana`、`ja_kanji` 12.25 MB、`ja_kanji_solo` 0.07 MB、`symbols`、`dur_zh/dur_ja` | 同上 `rawfile\g2p\` |

> 体积对照（说明增长成因，便于核对构建是否漏文件）：§18 246 MB → §22 278.9 MB（+`dur.ms` 32.5 MB）→ **§23 307.8 MB**（+ORT 两个 `.so` + `libortms.so`，HAP 内 0 个 `.onnx`）。

### 2.2 安装 / 启动 / 取证

```powershell
$hdc = 'C:\Program Files\Huawei\DevEco Studio\sdk\default\openharmony\toolchains\hdc.exe'
$hap = '<BUILD_DIR>\app\entry\build\default\outputs\default\entry-default-signed.hap'
$t   = '<DEVICE_SN>'      # 真机；模拟器用 127.0.0.1:5555

& $hdc list targets                                    # 期望看到 $t
& $hdc -t $t install -r $hap
& $hdc -t $t shell "aa force-stop com.vitsstudio.ondvice; aa start -a EntryAbility -b com.vitsstudio.ondvice"
& $hdc -t $t shell "hilog -x -T VitsOnDevice" | Select-String "SYNTH OK|G2P|LONG OK|import"
& $hdc -t $t file recv /data/app/el2/100/base/com.vitsstudio.ondvice/haps/entry/files/vits_native.wav .\out.wav
```

三条硬坑（照抄可避）：改过 `rawfile` 必须先删 `entry\build\default\intermediates\res`；真机锁屏时 `aa start` 报 `10106102`，先 `hdc shell power-shell wakeup`；`hdc shell`（uid 2000）写不了 App 沙箱与 `Download`，用 `hdc file send`（`HANDOFF.md` §3/§15.4/§18.9）。

### 2.3 支持 / 不支持的模型类型（这是端上的能力边界，不是遗漏）

| 类别 | 能否装 | 原因（原文口径） |
|---|---|---|
| 经典 VITS v1（22.05 kHz / hop 256 / `inter_channels` 192 / `G_*.pth` + config） | ✅ | 就是端上跑的结构；`xya`/`HK416`/`Tong` 三只旧原型实测通过（`HANDOFF.md` §15.5） |
| 经典 VITS 但 44.1/48 kHz | ⛔ | 端上 PCM/WAV 与 mel2wav 档位写死 22050/hop256，工具直接拒绝「端上只支持 22.05 kHz」 |
| 经典 VITS 但改了结构（`upsample_rates`/`gin_channels`/192 通道） | ⚠️ 视情况 | 导出可行，但 `NativeVits.ets` 里 192 通道与 4 档是常量，需同步改代码 |
| GPT-SoVITS v2/v2Pro/v2ProPlus（`models_out`/`VITS标准模型`/`community_models`） | ⛔ | 需 BERT(651 MB) + 自回归 GPT + s1 语义 token + s2 声码器，两阶段串行；32 kHz 声码器不在档位里 |
| GPT-SoVITS 的 s2 权重单独拿 | ⛔ | s2 只为「给定语义 token + 参考音」服务，没有 s1 就没有 token |
| 只带 T128/T256 档的包 | ✅ | 超过该档帧数会**报错而非静默截断**：`该模型最大只有 mel2wav T256…`（`HANDOFF.md` §15.2） |
| ONNX 包（`engine:"ort"`） | ✅ §23 真机导入 | 走 `OrtEngine`，任意长度、不分档（`HANDOFF.md` §20/§23） |

### 2.4 已验证功能（全部真机，设备 `<DEVICE_SN>`）

| 功能 | 关键数字 | 出处 |
|---|---|---|
| 原生推理（NAPI，绕开 Kit 死锁） | 真机+模拟器均出数 | `HANDOFF.md` §11 |
| 分档声码器 T128/256/512/1024 | mel2wav 8773 ms → 1643–1762 ms；T128 vs T256 重叠段 SNR 60.8 dB | §14.4 |
| `add_blank` + teacher 时长（日语读完整） | 40 id → 59 帧/0.685 s；81 token → 230 帧/2.670 s | §14.2/§14.3 |
| 端上 G2P：中文/日语假名/日语汉字（§16/§17 口径） | 与桌面音素不一致率 zh 0.45% / ja 假名 0.76% / ja 汉字 1.53% | §16/§17 |
| 通用 G2P（双前端 + 符号表解耦，52/68 符号都能念） | 30+30 句/模型：Tong zh 0.560% ja 0.531%；HK416/xya zh 0.562% ja 1.281% | §19、`G2P_MULTI.md` |
| 导入/切换/删除外部模型（文件选择器 + 三阶段进度 + 取消） | 197 MB 包：拷贝 0.4 s + 解压校验 1.5 s；删除自动切回内置 | §15/§18 |
| UI 对齐桌面端（深色令牌/卡片/播放卡/历史 8 条） | 真机+模拟器截图 40+ 张 | §18.3/§18.7 |
| 无限长度文本（分段推理 + 流式拼接） | 993 字 → 33 段 / 134.1 s WAV / 渲染 162.3 s；取消延迟 4.1 s；PSS 1.63× | §21 |
| 时长预测头 `dur.ms` 上端 | 中文 <10% 命中 2/9 → **9/9**、日语 8/9 → **9/9**；18/18 帧数与桌面相同 | §22 |
| 端上 ORT 引擎（直接吃 `.onnx`） | `m_p max\|Δ\|=5.484e-6`、SNR 57.1 dB、RTF 0.74；`tong_ort.zip` 导入后 Δ0 帧 | §20/§23 |
| 模拟器全流程（x86_64） | 可验 UI/流程/导入/删除；推理慢 6–9×，不作性能基准 | §18.6、`EMULATOR.md` §2 |

### 2.5 设备要求

| 项 | 要求 | 依据 |
|---|---|---|
| 系统 | **API 26**（HarmonyOS 7.0.0 / OpenHarmony 7.0.0.x） | SDK `HarmonyOS 26.0.0 / API 26`；真机 `HOP-AL10 7.0.0.111(SP12C00E111R4P4)` |
| CPU | arm64-v8a（`abiFilters: arm64-v8a, x86_64`） | 真机 HOP-AL10；x86_64 仅模拟器 |
| 内存 | 16 GB 真机实测；**App 峰值 PSS ≈500 MB（单段）～816 MB（1000 字长文）**，空载 234–237 MB | §17.7/§21.6 |
| 存储 | HAP 293.6 MiB + 每个导入模型 ≈210 MB（四档）解压后 ≈220 MB | §15.6 |
| 签名 | 华为设备不认 OpenHarmony 自带证书，必须 DevEco 自动签名（AGC）材料 | §3-7、`DEPLOY.md` §2 |

### 2.6 已知限制（发布时必须口头说明）

1. 只有 68 符号 `cjke_cleaners2` 模型或 cleaner 已知的包能念任意文本；cleaner 未知则回退包内示范句（§19.8）。
2. 无重音/文节模型：日语产出没有 `↑↓` 与文节空格（语调偏平）；中文 `→↑↓` 是声调，保留（§19.8-1）。
3. 取消只在段边界生效（单次 `vitsms.run()` 不可中断，T512 段 ≈4 s）（§21.7-1）。
4. 一次只能合成一份：`vits_native.wav` 固定路径，长文覆盖上一次音频（§21.7-6）。
5. 输入上限 5000 字（1000 字 ≈140 s 渲染，5000 字 ≈12 min）（§21.7-7）。
6. 历史不落盘（内存 8 条）；只持久化「上次选中的可用模型」（`ui_state.json` 17 B）（§18.8-1）。
7. 导入校验只到文件层，不验证 `.ms` 能否被 MS Lite 加载（§15.6-5）。

---

## 3. 模型资产

### 3.1 `models_out\`（桌面运行时模型，主维护）

路径 `<PROJECT_ROOT>\models_out\` · 55 文件 / **836.4 MiB**；机器可读总清单 `manifest.json`（`schema:1`，`engine: GPT-SoVITS v2Pro / 32 kHz`）。

| id | 版本 | 训练条数 | 权重（s2 / s1） | CER | timbre_self | RTF | 默认语言 |
|---|---|---|---|---|---|---|---|
| `HK416` | 1.2.0 | 54 | `sovits.pth` 134,946,483 B / `gpt.ckpt` 155,313,440 B | 0.120 | 0.128 | 0.69 | ja |
| `Tong` | 1.1.0 | 290 | 134,946,483 / 155,313,440 | 0.153（中文 0.178） | 0.118 | 0.54 | ja（唯一支持 zh） |
| `xya` | 1.0.1 | 177 | 134,946,483 / 155,313,139 | 0.109 | 0.184 | 0.36 | ja |

每个目录另有 `model.json`（`engine: GPT-SoVITS v2Pro` + 权重绝对路径 + `exp` + changelog）、`ref.wav`/`ref.txt`、`MODEL_CARD.md`、`metrics.json`、`TRAINING_REPORT.md`、`infer.ps1`、`eval/`、`sample/`。

**校验**：`python -m json.tool <PROJECT_ROOT>\models_out\manifest.json`；`Get-FileHash ...\HK416\sovits.pth -Algorithm SHA256`（前 16 位应为 `9085b66ed49d5d6f`）。

### 3.2 `VITS标准模型\`（对外分发）

路径 `<PROJECT_ROOT>\VITS标准模型\` · 31 文件 / **831.5 MiB**；索引 `模型包索引.md`。

| 目录 | s2 权重 | s1 权重 | 附带 |
|---|---|---|---|
| `HK416_VITS模型\` | `HK416_e80_s1600.pth`（134,946,483 B） | `HK416-e10.ckpt`（155,313,440 B） | `ref.wav/ref.txt`、`model.json`、`README.md`、`MODEL_CARD.md`、`metrics.json`、`SHA256SUMS.txt`、`试听.bat` |
| `Tong_VITS模型\` | `Tong_e12_s672.pth` | `Tong-e10.ckpt` | 同上 |
| `xya_VITS模型\` | `xya_e12_s300.pth` | `xya-e10.ckpt` | 同上 |

**校验**：`cd ...\HK416_VITS模型; Get-Content .\SHA256SUMS.txt`（或 `certutil -hashfile <file> SHA256` 对照）。
**再生成**：`<VITS_ENV>\venv-modern\Scripts\python.exe <PROJECT_ROOT>\trainer\make_standard_packs.py`。

### 3.3 `community_models\`（回归样本，非交付重点）

路径 `<PROJECT_ROOT>\community_models\` · 19 文件 / **819.6 MiB**。

| 目录 | 版本 | 权重 | 备注 |
|---|---|---|---|
| `shikokumetan\` | v2Pro | `metan_e8_s200.pth` 134,946,355 / `metan-e10.ckpt` 155,313,011 | 含 `config.json`、`t2s_config.yaml` |
| `theresa\` | **v1**（`PK` 头） | `Theresa_e100_s2700.pth` 84,931,549 / `Theresa-e10.ckpt` 155,087,350 | 验证 v1 分支 |
| `yangyang\` | v2ProPlus | `秧秧pro_e8_s3480.pth` 172,765,363 / `秧秧pro-e10.ckpt` 155,313,312 | 上采样/gin 与 v2Pro 不同 |

**校验**：`GET /api/models` 里应出现 3 个「来源=社区」的卡，`engine_version` tag 分别为 v2Pro / v1 / v2ProPlus（`ADD_MODEL.md` §10.8）。

### 3.4 端上模型包（手机可导入的 zip）

**发布包**（打包器 `--model` 路径产出，含 `dur.ms`，§22 定稿）：

| 文件 | 字节 | MiB | 内容 |
|---|---|---|---|
| `<BUILD_DIR>\out\packs\xya.zip` | 222,412,242 | 212.1 | `xya/{text2mel.ms, mel2wav.t128/256/512/1024.ms, dur.ms, model.json, g2p_dur_zh/ja.json, dur_zh/ja.json, README.txt}` |
| `<BUILD_DIR>\out\packs\hk416.zip` | 222,428,776 | 212.1 | 同上（`sid`=HK416） |
| `<BUILD_DIR>\out\packs\tong.zip` | 135,948,417 | 129.6 | 只带 T128/T256 两档；也是内置时长表来源（`install_builtin_dur.py`） |
| `<BUILD_DIR>\out\packs\tong_ort.zip` | 110,183,672 | 105.1 | ONNX 包（`engine:"ort"`，`tiers:[]`，动态 T），§20 |

**降级/守门测试包**（验收用，不随产品发）：`tongromaji.zip` 110,328,175、`hk416ipa.zip` 196,862,395、`unknowncleaner.zip` 110,326,709、`noprompt.zip` 854、`broken_nojson.zip` 168、`broken_missing_ms.zip` 322。

**桌面「导出到手机」示例产物**（可由 UI 重新生成）：`<PROJECT_ROOT>\app\ondevice_out\xya.zip` 196,838,255（187.7 MiB，§19 前口径）、`...\hk416.zip` 110,296,472；`...\app\dist\VITS Studio\ondevice_out\hk416.zip` 196,862,032。

**校验（不需要设备）**：

```powershell
$py = '<PROJECT_ROOT>\vits-upgrade\.venv\Scripts\python.exe'
& $py <PROJECT_ROOT>\harmony-ondevice\tools\make_ondevice_model.py inspect <BUILD_DIR>\out\packs\xya.zip
# 期望：engine=mslite / tiers=[128,256,512,1024] / 必需文件缺失：无 / dur_model=dur.ms
```

### 3.5 中间产物（可选归档，不是交付物）

| 路径 | 内容 |
|---|---|
| `<PROJECT_ROOT>\vits-upgrade\onnx\` | 经典 VITS 的 ONNX 源（`{HK416,Tong,xya}.{text2mel,mel2wav}[.int8].onnx`，Tong 侧 28.4/92.7 MB） |
| `<BUILD_DIR>\models\` | `Tong.text2mel.fixed.onnx` 25.6 MB、`Tong.dur_lut*.npy/json`、`Tong.dur_{ja,zh}.npy/json` |
| `<BUILD_DIR>\out\ms\` | 各档 `.ms`（含 fp16 备选与旧版备份） |
| `<PROJECT_ROOT>\harmony-ondevice\web\models\` | 端上同款前端用的 ONNX（ArkWeb 方案已弃用，留作算法参考） |

---

## 4. 工具清单（一句话用途 + 怎么用）

### 4.1 端上工具链 `<PROJECT_ROOT>\harmony-ondevice\tools\`

| 工具 | 一句话用途 | 典型命令 | 出处 |
|---|---|---|---|
| `make_ondevice_model.py` | **把任意经典 VITS 模型打成手机可导入的 `<id>.zip`**（导出静态 text2mel + dur、mel2wav 分档、Pow→Mul、转 `.ms`、写 `model.json`、打包；`--onnx-pack` 出 ONNX 包；`inspect` 自检） | `... inspect <BUILD_DIR>\out\packs\xya.zip` | §15.2/§19.6/§20.4 |
| `export_text2mel_static.py` | 重导出 **无 NonZero/GatherND** 的静态 text2mel（`lut`/`export`/`verify`/`audit` 子命令；`--dur fixed\|head\|lut`） | `python tools\export_text2mel_static.py audit models\Tong.text2mel.fixed.onnx` | §12.1 |
| `export_dur_model.py` | 导出**时长预测头** `dur.onnx`（`enc_p` + dp reverse@z=0、静态化样条/Where），带 `export/verify/probe/audit` | `python tools\export_dur_model.py verify --model Tong --onnx models\Tong.dur.onnx` | §22.2/§22.3 |
| `rewrite_pow_to_mul.py` | 把图里 `Pow(x,2)` 换成 `Mul`（MS Lite 2.5 `PowFusion` 无 CPU 内核） | `python tools\rewrite_pow_to_mul.py in.onnx out.onnx` | §12.1/`EMULATOR.md` §5.2 |
| `sign_hap.py` | 用 **SDK 自带 OpenHarmony 调试证书**本地签 HAP（导出证书链→造 profile→`sign-profile`→`sign-app`）——⚠️ 华为设备会被 `fail to verify pkcs7` 拒，正式包用 DevEco/AGC 签名 | `python tools\sign_hap.py` | `HANDOFF.md` §3-7 |
| `verify_device.py` | 真机验收：确认已安装 → 启动 → 抓 30 s hilog → 汇总关键行 | `python tools\verify_device.py --seconds 30` | 文件头 |
| `build.ps1` | 一键构建（ASCII 路径 + `DEVECO_SDK_HOME`/`NODE_HOME` 已写死；只产未签名 HAP） | `powershell -File tools\build.ps1` | 文件头 |
| `prepare_rawfile.py` | 把 `web/` 的资源拷进 `app\...\rawfile\`（`--model Tong` 只带一个角色） | `python tools\prepare_rawfile.py --model Tong` | `DEPLOY.md` §1 |
| `serve.py` | 桌面本地验证服务（带 COOP/COEP，跑 WASM 前端） | `python tools\serve.py 8765` | `README.md` |
| `g2p_export.py` | 导出端上 G2P 的 5 张基础表（`zh_char/zh_phrase/zh_jieba/ja_kana/symbols`，无 BOM，symbols 与 config 逐字符校验） | `python tools\g2p_export.py` | §16.2 |
| `g2p_ref.py` | 端上 G2P 算法的 **Python 镜像**（逐行可对照 ArkTS，一致性比较的参考实现） | 被 `g2p_*` 调用 | §16.2 |
| `g2p_consistency.py` | 生成 50+50 语料并算「桌面 vs 参考实现」差异 → `docs/evidence/g2p_consistency.{json,md}` | `python tools\g2p_consistency.py` | §16.6 |
| `g2p_node.mjs` / `g2p_eval.mjs` / `g2p_pack_node.mjs` | Node 24 直接运行**同一份 `G2pCore.ets`**（复制成 `.ts`，不改一行）做离线回归 | `node tools\g2p_node.mjs <corpus> <g2pdir> <out>` | §16.9 |
| `g2p_kanji_build.py` | 从 pyopenjtalk 的 naist-jdic `sys.dic`（103 MB）解析出 `ja_kanji.json`(382,407 词条) + `ja_kanji_solo.json`(4,419 单字)；`--check` 只统计不落盘 | `python tools\g2p_kanji_build.py` | §17.3 |
| `g2p_joyo.txt` | 常用汉字 2136 字表（kanjidic2 grade 1–8），构建时校验覆盖率 | 数据文件 | §17.2 |
| `g2p_kanji_eval.py` / `g2p_kanji_node.mjs` | 汉字 G2P 验收（50 句 + 200 字抽样）→ `docs/evidence/g2p_kanji_report.{json,md}` | `python tools\g2p_kanji_eval.py report` | §17.6 |
| `g2p_gen_corpus2.py` / `g2p_report2.py` / `g2p_frames2.py` / `g2p_dur_eval.py` | §19 跨模型一致性、帧数对比、60 句留出集时长评估 | `python tools\g2p_report2.py` | §19.9 |
| `g2p_dur_study.py` / `g2p_dur_exp.py` / `g2p_dur_tune.py` | 时长模型选型实验（结论：线性 count 特征已到天花板，±7% 均值） | — | §19.2 |
| `dur_build.py` | 用 teacher `dp(noise_scale=0)` 在**端上 G2P 实际产出的 id 序列**上拟合「逐音素 LUT + 句级 ridge」时长表 | `python tools\dur_build.py` | §16.5 |
| `install_builtin_dur.py` | 把 tong 包里的符号索引时长表安装到两份 app 的 rawfile（内置模型用） | `python tools\install_builtin_dur.py <tong/_work/tong>` | §19.9 |
| `make_dur_fixed.py` | 算内置 Tong 的 teacher 逐 token 时长（81/137 token） | `python tools\make_dur_fixed.py` | §14.8 |
| `dur_onnx_eval.py` / `dur22_report.py` | §22 三方对比（LUT / `dur.onnx` / 桌面 dp）与真机报告汇总 | `python tools\dur_onnx_eval.py` | §22.2 |
| `compare_durations.py` / `compare_frames.py` | 同一文本：端上时长/帧数 vs 桌面 ONNX（`noise_scale_w=0`） | `python tools\compare_frames.py` | §14.2/§16.2 |
| `text_splitter_test.mjs` / `text_splitter_plan.mjs` | 分段器 54 项断言 + 规模校验（Node 直跑 `TextSplitter.ets`） | `node .\text_splitter_test.mjs <g2pdir> out.json` | §21.2/§21.8 |
| `long_text_patch.py` | 给 §21 长文本功能打补丁（对已打/被改锚点的树**直接报错退出**，刻意设计） | `python tools\long_text_patch.py apply <BUILD_DIR>\app` | §21.8 |
| `make_degraded_pack.py` | 造降级/守卫测试包（只改 `model.json` 的 cleaner） | `python tools\make_degraded_pack.py <src> <out.zip> --id x --cleaner y` | §19.9 |
| `wav_check.py` / `make_evidence.py` | WAV 统计（samples/秒/peak/RMS/静音块）+ 声谱对照图 | `python tools\wav_check.py <wav>` | §21.5/§16.2 |
| `dev.ps1` / `dev22.ps1` / `run22.ps1` | 真机自动化助手（`Tap/Shot/LogDump/WavRecv`；坐标用 `uitest dumpLayout` 现算） | `. <BUILD_DIR>\tools\dev.ps1` | §19.9/§22.9 |
| `bake_scalars.py` / `fill_optional_inputs.py` / `rewrite_int64_inputs.py` / `make_dur_fixed.py` | 转换期图修补（标量烘常量 / 补空可选输入 / int64→int32 / 内置时长） | 按需 | §14.7.3、`EMULATOR.md` §7.3 |
| `pe_exports.py` / `pe_imports.py` | PE 依赖探查（排查转换器/库的 NEEDED 与缺失 DLL） | `python tools\pe_imports.py <exe>` | 历史研究 |
| `train_dur_head.py` / `build_lut_lang.py` | 语言 LUT / 小型上下文时长头蒸馏（**保留但不用于当前链路**，只到 177–186 帧） | — | §14.3 |

### 4.2 桌面工具 `<PROJECT_ROOT>\app\tools\`

| 工具 | 用途 |
|---|---|
| `install_community_model.py` | 从 HuggingFace 自动挑最大 s2/s1 下载并写 `model.json`（含 `engine_version`） |
| `ondevice_ui_smoke.mjs` | 「导出到手机」弹层的 UI 冒烟（Node 侧） |

### 4.3 训练/评估工具

| 工具 | 用途 |
|---|---|
| `<PROJECT_ROOT>\trainer\train.py` | 编排器：`data / train / package / card / all`（自动挑对解释器） |
| `trainer\make_standard_packs.py` | 生成 `VITS标准模型\` 三个标准包（含 SHA256/试听） |
| `trainer\model_card.py` | 重建 `models_out\manifest.json` + 每个 `MODEL_CARD.md` |
| `trainer\evaluate.py` + `eval\sentences.json` | 固定 6 句评测集（ja 4 + zh 2）算 CER / F0 / RTF / timbre |
| `vits-upgrade\tools\`（25 个） | `eval_models.py`（CER）、`dataset_report.py`（静音比/时长体检）、`transcribe_vosk.py`、`separate_vocals.py`（demucs）、`prepare_dataset.py`、`export_onnx.py`、`gsv_train.py` 等 |

### 4.4 外部工具（不是我方交付，但缺了跑不通）

| 工具 | 路径 | 用途 |
|---|---|---|
| `converter_lite` 2.5.0 | `<BUILD_DIR>\tools\mslite\converter-2.5.0\converter\converter_lite.exe`（+ `lib\` 进 PATH） | ONNX → MindSpore Lite `.ms` |
| hdc / hvigor / ohpm / node | `C:\Program Files\Huawei\DevEco Studio\...` | 装机 / 构建 / 依赖安装 / Node 离线回归 |
| DevEco 模拟器 | `...\tools\emulator\Emulator.exe`（实例 `Pura X Max`，`127.0.0.1:5555`） | x86_64 流程验证 |

---

## 5. 文档与证据

### 5.1 必读文档（按读者）

| 读者 | 先读 | 再读 |
|---|---|---|
| 端上接手者 | `<PROJECT_ROOT>\harmony-ondevice\docs\HANDOFF.md`（§0–§23） | `ARCHITECTURE.md`、`G2P_MULTI.md`、`NPU_PROBE.md`、`EMULATOR.md` |
| 桌面接手者 | `<PROJECT_ROOT>\app\README.md` | `app\CONTEXT.md`、`app\docs\API.md`、`app\docs\ADD_MODEL.md` |
| 训练/评估 | `<PROJECT_ROOT>\trainer\README.md` | `trainer\docs\PIPELINE.md`、`trainer\DATASETS.md`、`trainer\ENVIRONMENT.md`、`trainer\docs\CONSUMER.md` |
| 消费模型 | `<PROJECT_ROOT>\models_out\manifest.json` | `models_out\<id>\MODEL_CARD.md`、`trainer\docs\HANDOFF.md` |
| 旧 VITS（22.05k） | `<PROJECT_ROOT>\docs\旧VITS模型_APP开发指南.md` | `vits-upgrade\README.md`、`vits-upgrade\registry.json` |
| 跨项目复用 | `<PROJECT_ROOT>\docs\KNOWLEDGE.md` | `docs\DELIVERY.md`（本文）、`docs\PROJECT_MAP.md` |

### 5.2 证据目录（**验收看这里，不看截图备注**）

| 目录 | 内容 | 体量 |
|---|---|---|
| `<PROJECT_ROOT>\harmony-ondevice\docs\evidence\` | §11–§18 全部真机/模拟器证据（截 300+、WAV、hilog） | 483 文件 / 65.8 MiB |
| `...\evidence\g2p19\` | §19 跨模型 G2P（`REPORT.md`、43 WAV、hilog 逐句、`device_table.md`） | — |
| `...\evidence\dur22\` | §22 `dur.ms` 验收（`REPORT.md`、35 截 25 条 hilog 21 WAV） | — |
| `...\evidence\long\` | §21 长文本（`device_runs.jsonl`、`split_report.json`、`accept.ps1`、zh1000.wav 5.9 MB） | — |
| `...\evidence\ort\` | §20 ORT（`README.md`、`results.json`、hilog 1.2 MB、截图） | — |
| `...\evidence\ui2\` | §18 UI 对齐（40+ 截图、4 个真机 WAV、`hilog_ui2_quotes.txt`） | — |
| `<BUILD_DIR>\evidence\ort23\` | §23 ORT 并入主构建三验收（hilog + wav + 截图） | — |
| `<PROJECT_ROOT>\app\docs\evidence\` | 桌面「导出到手机」UI 冒烟 5 张 PNG | 1.0 MiB |
| `<BUILD_DIR>\out\packs\` | 全部 zip（发布包 + 降级/坏包） | — |
| `<BUILD_DIR>\pull\` | NPU 探测报告与音频（`npu_probe*_report.txt`、`npu3_*.wav`、hilog 日志） | — |

---

## 6. 环境依赖矩阵

### 6.1 硬依赖（缺了**不能跑**）

| 依赖 | 谁需要 | 绝对路径 | 缺失后的现象 |
|---|---|---|---|
| Python 3.12 + torch 2.8.0+cu129 | 桌面 | `<VITS_ENV>\venv-modern\Scripts\python.exe` | 启动失败 / 加载模型抛异常 |
| GPT-SoVITS v2Pro 仓库 + 底模 | 桌面 | `<VITS_ENV>\GPT-SoVITS` | `state_dict` / 底模缺失报错 |
| `models_out\` + `manifest.json` | 桌面 | `<PROJECT_ROOT>\models_out` | 模型列表为空 |
| ffmpeg（PATH） | 桌面/训练 | `<VITS_ENV>\bin` | GPT-SoVITS 子调用失败 |
| GPU ≥8 GB（12 GB 实测） | 桌面 | — | 退化 CPU 或 OOM |
| 数据环境（numpy/scipy/soundfile/onnxruntime） | 打包/评测 | `<PROJECT_ROOT>\vits-upgrade\.venv\Scripts\python.exe` | `make_ondevice_model.py` / `evaluate.py` 跑不起来 |
| DevEco Studio SDK（API 26）+ hvigor + ohpm | 端上构建 | `C:\Program Files\Huawei\DevEco Studio\sdk` / `...\tools\hvigor` | hvigor 找不到 SDK |
| **ASCII 构建路径** | 端上 | `<BUILD_DIR>\app` | hvigor 直接拒绝中文路径 |
| DevEco/AGC 自动签名材料 | 端上装机 | `<SIGNING_MATERIAL>*` | `fail to verify pkcs7` |
| `converter_lite` 2.5.0 | 端上模型 | `<BUILD_DIR>\tools\mslite\converter-2.5.0` | 无法产 `.ms` |
| `libmindspore_lite_ndk.so`（SDK 自带） | 端上运行 | `...\sdk\default\openharmony\native\sysroot\usr\lib\<abi>\` | `libvitsms.so` 加载失败 |
| `libonnxruntime.so` 1.16.3（OHOS 版） | ORT 分支 | `<BUILD_DIR>\app\entry\libs\{arm64-v8a,x86_64}\` | CMake 直接 `FATAL_ERROR` |
| 真机/模拟器 + hdc | 端上验收 | `...\toolchains\hdc.exe`；设备 `<DEVICE_SN>` | 无法装机取证 |

### 6.2 可替换（有等价物，代价不同）

| 依赖 | 可换成 | 代价 / 注意 |
|---|---|---|
| `models_out`（GPT-SoVITS） | `VITS标准模型`、`community_models`、任意目录 | 用 `--models "A;B"` 或 `config.json`；按 id 去重保留最高版本 |
| 经典 VITS 源 | `--model`（registry）/ `--dir`（经典目录）/ `--onnx`（已导出） | 三条路径都实测过；`--onnx` 未单独实跑（逻辑同 `--dir` 后半段） |
| MindSpore Lite 引擎 | **ONNX Runtime 1.16.3**（`engine:"ort"`） | 换来「PC 侧零转换 + 任意长度」，代价是载入慢（173 vs 36 ms）与体积 |
| 真机验收 | 模拟器（x86_64） | 功能/UI/导入/删除可验；推理慢 6–9×，**不可作性能基准** |
| Vosk ASR | 官方台词表 / 其它 ASR | Vosk 对小片段更稳（不会像 whisper 复读） |
| venv 路径 | `config.json` / `VITS_PYTHON` / `VITS_MODELS` | 优先级：环境变量 > config.json > 内置默认 |

### 6.3 禁止/易踩（写进交付说明，避免下一个人重犯）

| 禁止 | 原因 |
|---|---|
| 用 OpenHarmony 自带证书签正式包 | 华为设备 `fail to verify pkcs7` |
| 改 `<VITS_ENV>\GPT-SoVITS` 的 `os.chdir` 依赖 | 引擎 `_prepare_sys()` 会切工作目录，代码里一律用绝对路径 |
| 多个 agent 同时改 `<BUILD_DIR>\app` | 会互相覆盖；构建/装机只由一方负责（§19.9 已有一次污染事故） |
| 同时开 EXE + 手工后端 | 两份权重抢 12 GB 显存 |
| 拿 `D_*.pth`/`G_*.pth`/`logs/` 当 SoVITS 权重 | 训练中间产物，加载会报错 |
| 端上塞 44.1/48 kHz 或 GPT-SoVITS 模型 | 结构与采样率都不在能力边界内 |

---

## 7. 复现最短路径

### 7.1 桌面：从零到出声（本机已具备环境，约 3 分钟）

```powershell
# 1) 环境自检
<VITS_ENV>\venv-modern\Scripts\python.exe -c "import torch;print(torch.__version__, torch.cuda.is_available())"
Test-Path <VITS_ENV>\GPT-SoVITS\GPT_SoVITS\pretrained_models
Test-Path <PROJECT_ROOT>\models_out\manifest.json

# 2) 直接双击（推荐）或起后端
<PROJECT_ROOT>\app\dist\VITS Studio\VITS Studio.exe

# 3) 只验后端（可选）
<VITS_ENV>\venv-modern\Scripts\python.exe <PROJECT_ROOT>\app\backend\server.py --port 7788
curl.exe -s http://127.0.0.1:7788/api/models | ConvertFrom-Json | Select -Expand models | Select id,version,cer,ready

# 4) 从零重建 EXE（可选，注意先杀进程）
& '<VITS_ENV>\venv-modern\Scripts\python.exe' -m PyInstaller --noconfirm --clean --windowed `
  --name "VITS Studio" --distpath "<PROJECT_ROOT>\app\dist" `
  --workpath "<PROJECT_ROOT>\app\build\work" --specpath "<PROJECT_ROOT>\app\build" `
  --add-data "<PROJECT_ROOT>\app\backend;backend" --add-data "<PROJECT_ROOT>\app\web;web" `
  --hidden-import webview.platforms.edgechromium --hidden-import clr --collect-submodules webview `
  "<PROJECT_ROOT>\app\desktop.py"
```

验收线：`/api/models` 出现 3 个 `ready:true`；`/api/tts` 返回 `audio/wav`，`(bytes-44)/2/32000` ≈ `X-Audio-Seconds`。

### 7.2 端上：从零到出声（本机已具备，约 10 分钟）

```powershell
$hdc  = 'C:\Program Files\Huawei\DevEco Studio\sdk\default\openharmony\toolchains\hdc.exe'
$t    = '<DEVICE_SN>'
$app  = '<BUILD_DIR>\app'

# 0) 前置：设备在线 + 源码与构建副本同步
& $hdc list targets
#    若改过源工作区：把 <PROJECT_ROOT>\harmony-ondevice\app 的 ets/cpp/rawfile 同步到 $app

# 1) 构建（改过 rawfile 必删 intermediates\res）
Remove-Item -Recurse -Force "$app\entry\build\default\intermediates\res" -ErrorAction SilentlyContinue
$env:DEVECO_SDK_HOME='C:\Program Files\Huawei\DevEco Studio\sdk'
$env:PATH='C:\Program Files\Huawei\DevEco Studio\tools\node;'+$env:PATH
Set-Location $app
& 'C:\Program Files\Huawei\DevEco Studio\tools\hvigor\bin\hvigorw.bat' --mode module `
    -p product=default -p buildMode=debug assembleHap --no-daemon

# 2) 装机 + 冷启
& $hdc -t $t install -r "$app\entry\build\default\outputs\default\entry-default-signed.hap"
& $hdc -t $t shell "aa force-stop com.vitsstudio.ondvice; aa start -a EntryAbility -b com.vitsstudio.ondvice"

# 3) 出一句（坐标取自 1264×1848 屏、某次构建实测；布局变了请用
#    `hdc shell "uitest dumpLayout -p /data/local/tmp/l.json"` 现算，别写死）
& $hdc -t $t shell "uitest uiInput click 629 943"
& $hdc -t $t shell "uitest uiInput text '指挥官，我们需要立刻转移阵地。'"
& $hdc -t $t shell "uitest uiInput keyEvent Back"
& $hdc -t $t shell "uitest uiInput click 630 1398"

# 4) 取证
& $hdc -t $t shell "hilog -x -T VitsOnDevice" | Select-String "G2P|SYNTH OK"
& $hdc -t $t file recv /data/app/el2/100/base/com.vitsstudio.ondvice/haps/entry/files/vits_native.wav .\out.wav
```

验收线（与 §23 基线一致）：`SYNTH OK model=Tong tokens=137 mel=178 dur=model:178f/140ms`、45568 样本 / 2.067 s / `peak`≈0.22。

**导入一个外部模型（可选，+2 分钟）**：

```powershell
& $hdc -t $t file send <BUILD_DIR>\out\packs\xya.zip /storage/media/100/local/files/Docs/Download/xya.zip
# App：导入模型 → 浏览 → 下载 → 勾 xya.zip → 完成（自动选中、卡片显示「导入 / 52 符号 / 就绪」）
```

---

## 8. 发布前检查清单

### 8.1 桌面

- [ ] `VITS Studio.exe` 能双击启动，窗口出现（首次 5–15 s）
- [ ] `logs\` 无未捕获异常；`/api/health` 返回 `ok`
- [ ] `GET /api/models` 三个模型 `ready:true`，`version` 为 1.2.0 / 1.1.0 / 1.0.1
- [ ] 三个模型各合成一句：WAV 可播、`(bytes-44)/2/32000` ≈ `X-Audio-Seconds`、无爆音（peak < 1.0）
- [ ] 切换模型后第一句能出声（约 15 s 重载），无 OOM
- [ ] 关窗口后 `server.py` 进程确实退出（`Get-Process python`）
- [ ] 整目录拷贝到另一路径后仍可运行（或已放好 `config.json`）
- [ ] 未把 `torch`/`GPT-SoVITS` 打进包（`_internal` 应为 ~76 MiB，不是 GB 级）

### 8.2 鸿蒙端

- [ ] `hdc install -r` 成功，`bm dump` 能查到 `com.vitsstudio.ondvice`
- [ ] 冷启进入主界面，模型卡显示「内置 / 就绪 / 符号数 / 语言 / 档位」
- [ ] 中文、日语（含汉字）各合成一句：`SYNTH OK`、WAV 秒数 = `(bytes-44)/2/22050`
- [ ] 语速滑块 1.20 时帧数按 1/1.2 缩短（不是「平方」效果）
- [ ] 导入 `xya.zip` → 自动选中 → 52 符号模型回退「·包内句」并出 toast
- [ ] 导入 68 符号的 `tong.zip` → 走 G2P 念任意文本
- [ ] 删除当前选中模型 → 自动切回内置 → 立刻能合成
- [ ] 长文 300 字：进度「第 i/N 段」、可取消、WAV 静音块数 = 段数−1
- [ ] 连续 5 次生成 PID 不变、无 appfreeze
- [ ] 模拟器同 HAP 跑一遍 UI/导入/删除（**不评估耗时**）
- [ ] 冷启恢复上次选中模型；`ui_state.json` 存在
- [ ] 日语汉字三句回归：mel 148/188/179（±2%）

### 8.3 模型与资产

- [ ] `models_out\manifest.json` 的 `sha256` 与磁盘文件前 16 位一致
- [ ] `VITS标准模型\*_VITS模型\SHA256SUMS.txt` 逐行校验通过
- [ ] 三个端上 zip 的 `inspect` 输出：`tiers` 覆盖需要的档位、`dur_model=dur.ms`、必需文件缺失：无
- [ ] `model.json` 里 `symbols` 数量与模型一致（Tong 68 / HK416·xya 52），`cleaner` 正确
- [ ] 端上包与 `models_out` 权重同源（同一次实验的 s1+s2）

### 8.4 文档与合规

- [ ] `HANDOFF.md` 头部「最后更新」与实际最新节一致
- [ ] `PROJECT_MAP.md` §3 文档索引包含 `DELIVERY.md` / `KNOWLEDGE.md`
- [ ] 证据目录存在且可打开（抽 3 个截图 + 2 个 WAV）
- [ ] 明确告知「训练素材仅个人/研究，非商业；对外分发需另行授权」（`trainer\DATASETS.md` §8）
- [ ] 明确告知「端上只支持经典 VITS v1 22.05 kHz；GPT-SoVITS 只能在桌面」（§2.3）

---

## 9. 本次未交付 / 证据不足（诚实清单）

| 项 | 状态 | 依据 |
|---|---|---|
| NPU 加速 | ⛔ 证伪，**不交付** | 改写后能跑但 **0.74× CPU**（2.69 s vs 1.99 s）+ 2.0 s 冷启动编译 + T=8 静默算错（SNR −13.79 dB）；详见 `NPU_PROBE.md` §11 |
| 端上跑 GPT-SoVITS | ⛔ 能力边界外 | `ARCHITECTURE.md` §2 |
| 端上英语合成 | ⛔ 无模型/无 G2P，chip 恒灰 | `HANDOFF.md` §18.8-8 |
| 长文本失败降级（「第 N 段失败」） | 🟡 链路已实现，**未在真机人为造失败** | §21.7-4 |
| `符号缺失后仍占比过高（>30%）` 守卫分支 | 🟡 只在 Node 侧验证，真机构造不出该包 | §19.8-6 |
| x86_64 模拟器上的 ORT 引擎 | 🟡 `.so` 已打包，**未实测** | §20.8-4 |
| `--onnx <dir>` 单独实跑 | 🟡 逻辑与 `--dir` 同段，未独立跑通一轮 | §15.2 |
| 真实 v2 权重（非构造） | 🟡 本机无真实 v2 公开权重；用 v1 改造形状验证网络分支 | `ADD_MODEL.md` §10.1 注 |
| 5000 字上限 | 🟡 1000 字实测（33 段 / 162 s），5000 字为线性外推 | §21.7-7 |
| 旧 KNOWLEDGE 的两条量化（whisper 幻觉样本、Vosk 置信 0.79–0.86） | 🟡 无上游文档，仅历史记录 | 见 `KNOWLEDGE.md` 附录 B |
| converter 缺 MinGW DLL（`0xC0000135`） | 🟡 旧记录，本轮按「PATH 前置 `lib`」调用未复现 | 见 `KNOWLEDGE.md` 附录 B |
| `<BUILD_DIR>\...\entry-default-signed.hap`（393.5 MB） | 🔧 含临时 `OrtTestAbility`，**不是发布物** | `HANDOFF_ORT.md` §6 |

---

## 10. 维护约定

1. **谁是真相**：模型 → `models_out\manifest.json`；端上能力 → `HANDOFF.md`；复用结论 → `KNOWLEDGE.md`；交付面 → 本文。
2. 新增条目请同时补**绝对路径 + 校验命令 + 状态**三列，没有证据的写 🟡 并注明依据。
3. 端上任何「新增一档 / 换时长来源 / 换引擎」的改动，都要回来更新 §2.4 的数字（否则下一个人会用错基线）。
4. 本文数字全部来自 2026-11-26 实测；换机器（尤其 GPU 显存、SDK 版本）后，§1.4/§2.4 的耗时类数字**不可直接沿用**。
