---
name: krea2-multi-lora-memory
description: >-
  Multi-LoRA prompt generator and empirical parameter/wording memory system for ComfyUI Krea 2
  (KreaNoct_V4 / Qwen3-VL CFG 1.0), covering all character LoRAs (including starcatgirl and future
  characters) and all style/lighting/quality LoRAs (AURORAL 1.1, light_krea2, NIJISIS, si_wooupp,
  masterpieces, Detailer, etc.). Activate this skill whenever the user asks for image generation
  prompts, stacks or swaps character/style LoRAs, adds a new LoRA, shares generated test images,
  or gives feedback (satisfactory or unsatisfactory) on parameters or prompts.
---

# Krea 2 多 LoRA 分支记忆与提示词生成规范

本工作区采用 **`lora_memory/` 模块化多分支记忆库** 管理所有人物 LoRA 与画风/光影 LoRA 的触发词、权重配比与提示词红黑榜。

## 一、写提示词 & 给参数前的强制扫本路由（Read Before Prompting）

每次用户描绘场景要提示词或询问 LoRA 配比前，按以下顺序按需读取分支（不漏读、不错配）：

1. **必读全局总枢**：[00_全局总览与多LoRA叠挂矩阵.md](../../../lora_memory/00_全局总览与多LoRA叠挂矩阵.md)
   - 检查全库已注册的人物与画风列表、总权重预算、叠挂套餐（如夜景 `C-01` vs 日常白昼 `C-02`）以及跨角色通用提示词红黑榜（`GP-OK` / `GP-BAD`）。
2. **读取本次出图对应的「人物分支」**：
   - 例如星夜猫娘读取 [starcatgirl_星夜猫娘.md](../../../lora_memory/characters/starcatgirl_星夜猫娘.md)（若需核对 21 张训练原图细节或原句，进一步读取 [Krea2_星夜猫娘LoRA_触发词与出图词典.md](../../../Krea2_星夜猫娘LoRA_触发词与出图词典.md)）。
   - 以后新增角色时，读取 `lora_memory/characters/` 下对应角色的独立分支文件。
3. **读取本次拟挂载的「画风 / 光影分支」**：
   - 在 `lora_memory/styles/` 下读取本次场景涉及的分支（`krea2_auroraNostalgia-AURORAL-1.1.md`、`light_krea2_loraholic.md`、`NIJISIS_krea2_V_2.md`、`si_wooupp_000001000.md`、`krea2-masterpieces-v51.md`、`Detailer-KREA2.md` 或新增画风分支），套用各卡的实测权重甜点与放大优势词句，避开冲突写法。

## 二、生图反馈后的精准分流记账（Write After Feedback）

无论用户对生图结果**满意**还是**不满意**，都必须先做归因，再写入对应的独立分支（绝不混记一锅粥）：

1. **归属到单个人物 LoRA 的经验**（如某个 Checkpoint 步数好坏、角色五官/服饰/配饰触发词表现、角色专属表情或勒肉词句满意 `CHAR-OK` / 翻车 `CHAR-BAD`）
   → 写入 `lora_memory/characters/<对应角色>.md`。
2. **归属到单个画风 / 光影 / 细节 LoRA 的经验**（如某张画风卡超过 `0.3` 抢脸、`AURORAL` 在白昼室内的最佳降权值、`Detailer` 锐化临界点、配合该画风特别出彩或冲突的词句 `ST-OK` / `ST-BAD`）
   → 写入 `lora_memory/styles/<对应LoRA>.md`。
3. **归属到多 LoRA 混搭组合或全局底模的经验**（如 A 人物 + B 画风 + C 光影的最佳黄金权重配比、全局 `Qwen3-VL` 镜头构图通用神句/禁词）
   → 写入 [00_全局总览与多LoRA叠挂矩阵.md](../../../lora_memory/00_全局总览与多LoRA叠挂矩阵.md)。
4. **新增任何人物或画风 LoRA 时**：
   → 复制 `characters/_新人物LoRA分支模板.md` 或 `styles/_新画风或功能LoRA分支模板.md` 新建独立分支，并同步登记到 `00_全局总览与多LoRA叠挂矩阵.md` 的注册总表中。
