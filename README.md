# Krea 2 提示词工坊

ComfyUI **Krea 2**（`KreaNoct_V4` + `Qwen3-VL`，`CFG 1.0`）多 LoRA 出图项目的**实测记忆库与开箱工作流**。

不是空泛教程，是**实测踩坑记录**：哪个词会翻车、哪个权重会洗掉异瞳、哪种姿势会多长一只手、怎么局部精修裸足不带水珠不花影。

> [!TIP]
> **✨ 欢迎返图交流**：如果有做出好的作品，可以 **@一下作者（@Demo-ovo）** 或带上相关标签，让作者去欣赏一下 😉

---

## 📦 模型与工作流下载（Releases）

请前往本仓库 **[Releases (`v1.0-starcatgirl-lora`)](https://github.com/Demo-ovo/krea2-prompt-workshop/releases/tag/v1.0-starcatgirl-lora)** 下载：

| 附件文件名 | 说明 | 放置目录 |
| :--- | :--- | :--- |
| **`my_character_krea2_Gemini.safetensors`** ⭐ | **最终版（800 步，日常主力推荐）**，角色触发词 `starcatgirl` / 原皮 `star_outfit` | `ComfyUI/models/loras/` |
| `my_character_krea2_Gemini_000000600.safetensors` | 600 步检查点（泛化略松，适合换装对照） | `ComfyUI/models/loras/` |
| `my_character_krea2_Gemini_000000400.safetensors` | 400 步检查点（轻量对照） | `ComfyUI/models/loras/` |
| `my_character_krea2_Gemini_000000200.safetensors` | 200 步检查点（早期阶段备查） | `ComfyUI/models/loras/` |
| **`Krea2_Local_Run.json`** | ComfyUI 本地/Colab 一键主生图工作流（默认已对接 `my_character_krea2_Gemini.safetensors`） | 直接拖入 ComfyUI 界面 |

---

## 🚀 快速开始

### 1. 直接复现「星夜猫娘 (`starcatgirl`)」同款出图
1. 在 ComfyUI 中备齐基础模型三件套：
   - **UNET**：`KreaNoct_V4_int8_convrot.safetensors`
   - **CLIP**：`qwen3-vl-4b-heretic_int8_dynamic_convrot.safetensors`（`type: krea2`）
   - **VAE**：`qwen_image_vae.safetensors`（配 `VAEDecodeTiled`）
2. 按需下载通用光影/画质/2.5D LoRA（详见 [`lora_memory/00_全局总览与多LoRA叠挂矩阵.md`](lora_memory/00_全局总览与多LoRA叠挂矩阵.md)）：
   - 核心光影：`krea2_auroraNostalgia-AURORAL-1.1.safetensors`、`light_krea2_loraholic.safetensors`
   - 构图细节：`krea2-masterpieces-v51.safetensors`、`Detailer-KREA2.safetensors`
   - 可选画风/2.5D 精修：`NIJISIS_krea2_V_2.safetensors`、`si_(wooupp)_000001000.safetensors`、`Famegrid-Standard-Krea-2.safetensors`、`nicegirls_krea2.safetensors`
3. 从 Releases 下载 **`my_character_krea2_Gemini.safetensors`** 放进 `ComfyUI/models/loras/`，把 **`Krea2_Local_Run.json`** 拖入 ComfyUI 即可开跑（`10~14` 步 / `CFG 1.0` / `euler + simple` / **反向提示词留空**）。

### 2. 用 AI Agent 接手写提示词与自动记账
直接 `git clone` 本仓库并用支持 `AGENTS.md` / Skills 的 AI Agent（Antigravity / DSH / Claude Code / Cursor 等）打开为工作区：
- **接手的 agent 请先读 [`HANDOFF.md`](HANDOFF.md)** —— 那里有必读顺序、12 条硬规则、当前参数套餐和翻车清单。
- 人类读者可直接查阅：
  - [`DSH_Krea2_提示词编写交接手册.md`](DSH_Krea2_提示词编写交接手册.md) —— 7 条铁律 + 词块库 + 参数速查
  - [`lora_memory/00_全局总览与多LoRA叠挂矩阵.md`](lora_memory/00_全局总览与多LoRA叠挂矩阵.md) —— 套餐配方（`C-01~C-06`、`L-02`/`L-02b`、`F-02`/`F-03`）与全局红黑榜
  - [`lora_memory/characters/starcatgirl_星夜猫娘.md`](lora_memory/characters/starcatgirl_星夜猫娘.md) —— 角色锚点、双层袜定案与全部正反例

### 3. 复用本框架换用你自己的其他人物 LoRA
本仓库采用解耦设计，通用 Krea 2 / `Qwen3-VL` 语法铁律和全部光影/局修套餐可直接复用，换新角色只需 4 步：
1. 复制 `lora_memory/characters/_新人物LoRA分支模板.md`，写上自己角色的触发词与外貌/服装锚点；
2. 在 [`lora_memory/00_全局总览与多LoRA叠挂矩阵.md`](lora_memory/00_全局总览与多LoRA叠挂矩阵.md) 第一节的人物表中登记；
3. 将 [`AGENTS.md`](AGENTS.md) 与 [`.agents/skills/krea2-multi-lora-memory/SKILL.md`](.agents/skills/krea2-multi-lora-memory/SKILL.md) 中默认点名的 `starcatgirl` 角色提醒替换成你的角色锚点；
4. 在 `Krea2_Local_Run.json` 槽位 `#0` 换成你自己的 `.safetensors` 即可。

---

## 这套记忆库怎么迭代

每一轮出图后按「归因 → 分流记账」写回文件：
- 单角色经验 → `lora_memory/characters/`（编号 `CHAR-OK/BAD-xx`）
- 单张画风/光影卡 → `lora_memory/styles/`（编号 `ST-OK/BAD-xx`）
- 多卡混搭与通用语法 → `lora_memory/00_全局总览与多LoRA叠挂矩阵.md`（编号 `GP-OK/BAD-xx`）

## 说明

- Git 仓库本体仅保存轻量的**文本记忆库与文档**，大体积 LoRA 权重与工作流统一通过 **[GitHub Releases](https://github.com/Demo-ovo/krea2-prompt-workshop/releases)** 分发。
- 最近同步：2026-12-18（已发布 `v1.0-starcatgirl-lora` Releases，同步 `L-02b` 正面亮腿柔光防油版与 `GP-BAD-19`/`GP-BAD-20` 三步单点换环法）。

---

## 📄 开源协议（License）

- 本仓库的提示词记忆库文档、Agent 规则与 ComfyUI 工作流基于 **[MIT License](LICENSE)** 开源，欢迎自由学习、修改、二次分发与适配你自己的角色 LoRA。
- Releases 中附带的原创角色 **星夜猫娘（`starcatgirl`）LoRA** 权重欢迎免费用于个人学习、非商业创作与作品展示（请勿直接倒卖模型文件本身）；做出好作品记得 **@作者（@Demo-ovo）** 一起欣赏 😉

