# H3PromptOptimizer — 更新日志

> 独立 ComfyUI 环境，运行 Qwen3.8-27B-VL GGUF 提示词优化节点。

---

## docs — 2026-12-23（README 补徽章、补 LICENSE、About 去掉 `> ` 前缀）

- 徽章 5 个（ComfyUI 自定义节点 · Qwen3.8-27B-VL · modes 8 video + 2 image · Python · MIT）。
- 新增 MIT `LICENSE`（`Copyright (c) 2026 PigHoush`）——本仓此前没有 LICENSE 文件，README 也没有许可段。
- About 简介去掉多余的行首 `> ` 并重写；补 topics（comfyui / comfyui-node / prompt-optimizer / minimax-h3 / qwen / local-llm / video-generation）。
- 界面截图暂缺：clone 下来的仓不含 `python/` 与 `ComfyUI/main.py`，本机没有装本节点的 ComfyUI 环境，起不来就拍不了。代码与版本号不动。
## v2.2.1 — 2026-11-25（从 Director-Qwen-Prompt 回灌 27B-ABL 模型、环境对齐与引擎视频修复）

### 背景
- 本工程（Prompt-Optimizer）是 Director-Qwen-Prompt 的上游基线；Director 侧已完成 27B-Abliterated 整对落地、llama_cpp 0.4.6 适配与 mmproj 同目录优先修复。本轮把 Director 侧相对基线**新增的模型与环境更新**回灌到本工程，方向为 Director-Qwen-Prompt → Prompt-Optimizer。
- 图片出图节点（v2.2.0 的 `ComfyUI_H3ImageRenderer`）与 T2I/IMG_EDIT 图片规则属本工程既有功能，与本次回灌无关，保留原样未改动。

### 回灌内容
- **模型整对**：`Q38-27B-ABL/` 主模型 `Qwen3.8-27B-abliterated-Q3_K_XL.gguf`（12.41GB）+ 投影 `mmproj-model-bf16.gguf`（0.87GB）从 Director 工程复制到本工程 `ComfyUI/models/Q38-27B-ABL/`；UD Q2/Q3/mmproj 本工程原有，未重复拷贝。
- **环境对齐**：`llama_cpp` 0.3.40 → 0.4.6+cu130（复用 Director 同 ABI 的 ctypes 绑定与自包含 dll，先卸载旧版并备份到 `engine/备份/llama_cpp-0.3.40/`）；`numpy` 2.5.4 → 1.26.4。torch 2.9.1+cu130、gguf 0.17.1、diskcache 5.6.3、pillow 11.0.0、sageattention 2.2.0 两侧本就一致，未改动。
- **引擎修复**（`engine/h3_prompt_optimizer.py`）：
  - `_matching` 增加同目录优先：与主模型同一父目录存在 mmproj 时直接采用，避免通用名投影身份解析不出时被错配到其他档位。
  - `load_optimizer` 相对目录一律锚定 ROOT（engine 目录）并 `resolve()` 成绝对路径，不依赖子进程 cwd；扫描记录 path 为绝对路径，与 `scan_visual` 键一致。
- **vendor 适配**（`engine/vendor/Goohai-MiniMax-H3_Integration/prompt_optimizer.py`）：handler 构造参数 `clip_model_path` → `mmproj_path`，对齐 0.4.6 签名。
- **默认档**：`config.json` 的 `local_model`/`local_mmproj` 由 UD Q3 整对切到 27B-ABL 整对；UD 两档仍可在下拉手动选用。

### 校验
- **静态编译（通过）**：Python 3.12.10 `py_compile` 引擎与 vendor 脚本 `rc=0`；`config.json` JSON 解析正常，默认指向 ABL 整对，`model_dirs` 仍为 `../ComfyUI/models`。
- **模型完整性（通过）**：源侧两个 ABL gguf 字节数与 Director 一致；gguf 头部校验主模型 `arch=qwen35`、866 张量，投影 `arch=clip`、334 张量，拷贝未损坏。
- **CLI 扫描（通过）**：`--models` 列出 3 档——ABL 命中同目录 `mmproj-model-bf16.gguf`，UD Q2/Q3 命中 `mmproj-Qwen3.8-27B-F16.gguf`，未发生跨档错配。
- **CLI 出词闭环（通过）**：T2VA 纯文本，56.0s / 551 字符，三段式（integrated_multimodal_description / overall_soundscape / non_diegetic_music），简体中文正常，画面描述与输入一致；0.4.6 handler 以 `mmproj_path` 正常加载 mtmd，无 mtmd 失败、无 500。
- **HTTP 探活（通过）**：起本工程 ComfyUI 实例（端口 8199），`object_info` 1507 节点，`MiniMaxH3PromptOptimizer`、`MiniMaxH3ImageRenderer` 均已注册，启动 err 无 Traceback / ImportError；`POST /h3_optimize` 未传 model（走 config 默认 ABL），T2VA 返回 608 字符三段式，简体中文正常，无 500。

### 遗留与备注
- 后端节点代码本轮未改动；HTTP `/h3_optimize` 链路已随 8199 实例探活闭环。
- `opencv-python-headless 5.0.0.93` 要求 `numpy>=2`，与本次对齐的 numpy 1.26.4 存在版本告警（本工程既有依赖状态，优化器链路不依赖该 opencv）；如其他模块用到 opencv 需另行评估。
- 0.3.40 旧运行时已备份在 `engine/备份/llama_cpp-0.3.40/`，如需回滚可还原该目录与对应 dist-info。
- 加载时 `Qwen-VL models require at minimum 1024 image tokens` 等提示为 llama.cpp 既有告警，不影响出词。

### 改动文件
| 文件 | 改动 |
|------|------|
| `ComfyUI/models/Q38-27B-ABL/` | 新增 27B-ABL 整对（主模型 + bf16 投影） |
| `python/` | llama_cpp 0.3.40→0.4.6+cu130；numpy 2.5.4→1.26.4 |
| `engine/h3_prompt_optimizer.py` | `_matching` 同目录优先；`load_optimizer` ROOT 锚定 resolve |
| `engine/vendor/Goohai-MiniMax-H3_Integration/prompt_optimizer.py` | handler 参数名 `clip_model_path`→`mmproj_path` |
| `engine/config.json` | 默认档由 UD Q3 切到 27B-ABL 整对 |

---

## v1.0.0 — 2026-11-初

### 环境信息
- 根目录：`D:\H3PromptOptimizer\`
- 端口：8199
- Python：`D:\H3PromptOptimizer\python\python.exe`（3.12 / torch+cu130）
- 启动方式：双击 `启动.bat`（自动检测端口占用，已运行则直接打开浏览器）

### 目录结构
```
D:\H3PromptOptimizer\
├── ComfyUI\
│   ├── main.py
│   ├── models\
│   │   └── Q38-27B-G-UD\
│   │       ├── Qwen3.8-27B-UD-Q2_K_XL.gguf   (9.9G)
│   │       ├── Qwen3.8-27B-UD-Q3_K_XL.gguf   (12.5G)
│   │       └── mmproj-Qwen3.8-27B-F16.gguf   (0.9G)
│   └── custom_nodes\
│       └── ComfyUI_H3PromptOptimizer\       ← Qwen 提示词优化节点
│           └── nodes.py
├── engine\
│   ├── h3_prompt_optimizer.py               ← Qwen 引擎主脚本
│   └── config.json
├── python\
├── 工作流\
└── 启动.bat
```

### 功能
- ComfyUI 节点 `H3PromptOptimizer`：输入提示词文本 + 任务类型（T2VA/I2VA/FL2VA/L2VA/REF2VA）+ 可选参考图，调用本地 Qwen3.8-27B-VL GGUF 生成 H3 规范提示词
- HTTP 接口 `POST /h3_optimize`：body 为 `{text, task, output_language, images_b64, duration, max_tokens}`
- 子进程方式运行，不常驻显存，跑完自动释放

---

## v2.0.0 — 2026-11-09

### 为什么做这个更新

之前的版本（截图所示）需要拖一堆 LoadImage、LoadVideo、LoadAudio 节点，每个素材单独连线到 H3PromptOptimizer 的输入口。9 张参考图就要拖 9 个图片节点、拉 9 根线，再加 3 个视频节点、3 个音频节点，整个画布密密麻麻，管理素材极其麻烦。

这次把所有素材上传整合进节点自身的面板里——一个节点就是一个完整的工作台，不需要外接任何 LoadImage/LoadVideo/LoadAudio，点节点里的"+选图"直接从电脑选文件上传，图显示缩略图、视频能播放、音频能试听。

### 节点面板改造

- **自包含素材面板**：节点内嵌 HTML 面板（addDOMWidget），左边素材网格 + 右边提示词输入框，两栏并排
- **9 图 + 3 视频 + 3 音频上传格**：点"+选图"弹出系统文件选择器，上传到 ComfyUI input 目录后自动显示缩略图/播放器
- **不再外接 LoadImage/LoadVideo/LoadAudio**：素材路径存在节点内部的 `ref_data` JSON 字段里，不连线
- **隐藏了原生 text 和 ref_data 输入框**：用面板里的 textarea 和 JSON 字段替代
- **去掉了左侧所有输入连接点**：`node.inputs = []`，节点左边干干净净

### 按模式动态显示素材格

节点根据"模式"下拉选择，自动显示对应数量的素材上传格：

| 模式 | 图片 | 视频 | 音频 | 说明 |
|------|------|------|------|------|
| T2VA（文生视频） | 0 | 0 | 0 | 只要提示词 |
| I2VA（图生视频） | 1 | 0 | 0 | 1张参考图 |
| L2VA（尾帧视频） | 1 | 0 | 0 | 1张尾帧图 |
| FL2VA（首尾帧） | 2 | 0 | 0 | 首帧+尾帧，上下排列 |
| REF2VA（多主体参考） | 9 | 3 | 3 | 完整素材网格 |
| HYBRID（混合） | 9 | 3 | 3 | 同 REF2VA |
| V2VA（视频转视频） | 0 | 1 | 0 | 1段参考视频 |
| RV2VA（参考改视频） | 9 | 1 | 3 | 9图+1视频+3音频 |

切换模式时面板自动重新渲染，不需要重启。

### 直通输出口

节点右边新增素材输出口，上传的素材可以直接连下游生成节点：
- **优化后的提示词**（STRING）
- **保存路径**（STRING）
- **时长**（FLOAT）— 下游需要时长参数的节点直接连
- **参考图1~9**（IMAGE tensor）— 自动从文件加载为 ComfyUI 标准图像格式
- **参考视频1~3**（STRING 路径）
- **参考音频1~3**（STRING 路径）

### 界面中文化

所有参数标签改为中文显示：模式、时长(秒)、输出语言、最大输出字数、模型。

### 技术要点

- 素材数据存在单个 `ref_data` STRING 字段（JSON 格式 `{"images":[],"videos":[],"audios":[]}`），不用多个 widget
- 文件上传走 ComfyUI 原生 `/upload/image` 接口，预览走 `/view?filename=...&type=input`
- 图片直通用 PIL 加载转 torch tensor `[1,H,W,C]` float32/255
- 左侧输入口通过 JS `node.inputs = []` 清空
- Nodes 2.0 兼容：多次延迟重试隐藏原生 widget DOM

---

## v2.1.0 — 2026-11-13

### 新增：MiniMax-H3-Image 文生图 / 图片编辑

对齐 MiniMax 官方新开源的 H3-Image 提示词写作规则（`skills/h3-image-prompt-writing`），在同一个节点里新增两个图片模式：

| 模式 | 图片 | 视频 | 音频 | 说明 |
|------|------|------|------|------|
| **T2I**（文生图） | 0 | 0 | 0 | 只要提示词，无参考图 |
| **IMG_EDIT**（图片编辑） | 9 | 0 | 0 | 最多 9 张参考图，改图/合成/重风格 |

### 实现方式

- 新增 `engine/image_prompts.py`，把官方 `references/t2i-en.txt` 和 `references/edit-en.txt` 的写作规则浓缩成系统提示词
- 在 `h3_prompt_optimizer.load_optimizer()` 里 monkey-patch vendor 的 `_system_prompt`：task 是 `T2I`/`IMG_EDIT` 时走图片规则，其他任务原封不动走视频六段式
- 视频模式、素材面板、Qwen-VL 推理管线全部复用，不重复造轮子
- 面板 `MODE_CFG` 加两行，T2I 只显示提示词框，IMG_EDIT 显示 9 图槽位（无视频/音频）

### 写作规则差异（图片 vs 视频）

- **T2I**：单张凝固瞬间的成品描述，按"用途 → 布局 → 主体动作 → 可见风格细节 → 画面文字"顺序写；没要求字就显式声明 no text
- **IMG_EDIT**：单段连续文字，按"源定义 `<Subject N>` → 目标概述 → 每个 Subject 的保留/部分保留/属性迁移/弱参考关系 → 改动细节"顺序写
- 画面描述统一用英文（官方建议，H3-Image 在英文提示词上表现最好），画面里的文字保留原语言

### 不做的事

- 不内置出图 API（保留 Optimizer 定位：只优化提示词，渲染交给下游 ComfyUI H3-Image 节点或 `scripts/generate.py`）
- 不改视频模式任何行为

---

## v2.1.2 — 2026-11-14

### 修复：T2I/IMG_EDIT 选中文不写中文

之前 `_lang_instruction()` 即使选了中文也硬编码 "Write in English"，导致图片模式输出语言无视用户选择。现在改为尊重节点上的"输出语言"参数：选中文写中文，选英文写英文。

---

## v2.1.1 — 2026-11-14

### 路径可移植化

- `nodes.py` 不再硬编码 `D:\H3PromptOptimizer\`，改用 `__file__` 相对路径定位 engine 和 python，整个项目拷到任何盘都能跑
- `config.json` 的 `package_dir`、`model_dirs`、`out_dir` 全部改为相对路径
- 子进程调用加 `cwd=ENGINE_DIR`，确保相对路径在任何工作目录下都能正确解析

---

## v2.2.0 — 2026-11-13

### 新增：ComfyUI_H3ImageRenderer 出图节点

在 `ComfyUI/custom_nodes/` 下新建 `ComfyUI_H3ImageRenderer/`，直接调 MiniMax H3-Image API 出图，和优化器节点首尾相接。

| 参数 | 说明 |
|------|------|
| prompt | 接优化器"优化后的提示词"输出（STRING） |
| reference_images | 接优化器"参考图1~9"（IMAGE tensor）；不连就是文生图，连了自动走图片编辑 |
| aspect_ratio | 1:1 / 3:2 / 2:3 / 4:3 / 3:4 / 16:9 / 9:16 / 21:9 / 9:21 / 3:1 / 1:3，默认 3:4 |
| area | 4K / 2K / 1K，默认 4K |
| n | 一次出几张（1-10） |
| enhance | 文生图时是否让 API 扩展提示词（默认关，按优化器写的原文渲染） |
| api_base | 国内默认 `https://api.minimax.cn`，海外改 `https://api.minimax.io` |
| api_key | 填 MiniMax key，留空读环境变量 `MINIMAX_API_KEY` |

### 工作流

```
[MiniMax H3 提示词优化器]                    [MiniMax H3 出图]
  模式 = T2I   → 优化后的提示词 ──────────→ prompt
  模式 = IMG_EDIT → 优化后的提示词 ───────→ prompt
                    参考图1~9 ────────────→ reference_images
                                                  ↓
                                               图像输出 → 预览/保存
```

### 技术要点

- 纯 Python 标准库 + ComfyUI 自带的 torch/PIL，无额外依赖
- 参考图：ComfyUI IMAGE tensor `[B,H,W,C]` float32 → JPEG base64 → `data:image/jpeg;base64,...` 发给 API
- 返回的 URL 下载后用 PIL 转 tensor `[1,H,W,C]`，多张拼接成 batch
- 无参考图走 `/v1/images/generations`（默认 `disable_prompt_enhanced=true`），有参考图走 `/v1/images/edits`
- 超时 900 秒，错误信息直接抛到 ComfyUI 黑窗
- `IS_CHANGED` 返回 `nan`，每次都重新生成

### 目录结构（更新后）

```
ComfyUI/custom_nodes/
├── ComfyUI_MiniMaxH3PromptOptimizer/   ← 提示词优化节点（v2.1.0）
└── ComfyUI_H3ImageRenderer/            ← 出图渲染节点（v2.2.0 新增）
    ├── __init__.py
    └── nodes.py
```


