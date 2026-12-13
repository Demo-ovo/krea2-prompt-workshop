# Krea 2 提示词工坊

ComfyUI **Krea 2**（`KreaNoct_V4` + `Qwen3-VL`，`CFG 1.0`）多 LoRA 出图项目的**实测记忆库**。

不是教程，是**踩坑记录**：哪个词会翻车、哪个权重会洗掉异瞳、哪种姿势会多长一只手。

## 快速开始

**接手的 agent 请先读 [`HANDOFF.md`](HANDOFF.md)** —— 那里有必读顺序、10 条硬规则、当前参数套餐和翻车清单。

人类读者可以直接看：

- [`DSH_Krea2_提示词编写交接手册.md`](DSH_Krea2_提示词编写交接手册.md) —— 7 条铁律 + 词块库 + 参数速查
- [`lora_memory/00_全局总览与多LoRA叠挂矩阵.md`](lora_memory/00_全局总览与多LoRA叠挂矩阵.md) —— 套餐配方、全局红黑榜
- [`lora_memory/characters/starcatgirl_星夜猫娘.md`](lora_memory/characters/starcatgirl_星夜猫娘.md) —— 角色锚点、双层袜定案与 32 条实战正反例（含 `C-06`、`L-02`、`F-02`/`F-03` 完整流水线）

## 这套东西怎么长出来的

每一轮出图后按「归因 → 分流记账」写回文件：

- 单角色经验 → `lora_memory/characters/`
- 单张画风/光影卡 → `lora_memory/styles/`
- 多卡混搭与通用语法 → `lora_memory/00_全局总览与多LoRA叠挂矩阵.md`

编号规则：`CHAR-OK/BAD-xx`（角色）、`ST-OK/BAD-xx`（画风）、`GP-OK/BAD-xx`（全局）。

## 环境

- UNET：`KreaNoct_V4_int8_convrot`
- CLIP：`qwen3-vl-4b-heretic`（`type: krea2`）
- VAE：`qwen_image_vae`（配 `VAEDecodeTiled`）
- 采样：`10~14` 步 / `CFG 1.0` / `euler + simple` / **反向提示词留空**

## 说明

- 本仓库只含**文本资产**（提示词、参数、经验），不含模型文件与成图。
- 角色「星夜猫娘」为原创设定，LoRA 文件不随仓库分发。
- 快照时间：2026-12-13 深夜收官（已闭环 `C-06`/`AURORAL 1.0` 大场面 + `L-02` 修腿 + `F-02`/`F-03` 宝石眼与自发光眼局修全流水线）。
