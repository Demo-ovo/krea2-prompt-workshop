# Krea 2 多 LoRA 生图提示词编写交接手册（DSH 专用版）

> **交接说明**：本文档汇总了前期 **21 张精修解耦图集打标设定**、**ComfyUI `KreaNoct_V4` + `Qwen3-VL` 底模特性**、**多 LoRA 叠挂冲突矩阵**以及 **Round 01 实测踩坑结论**。在 DeepSeek Harness（DSH）中编写任何生图提示词或记录生图反馈时，请以本手册与同目录下的 `lora_memory/` 记忆库为准。

---

## 一、工作区核心文件地图

在当前项目目录（`D:\Program Files\Coworke`）下，所有提示词与调参记忆已模块化拆分为以下文件：

1. **全局叠挂总枢（每次写词前必扫）**：
   - `lora_memory/00_全局总览与多LoRA叠挂矩阵.md` —— 已注册的全部人物/画风 LoRA 清单、多卡权重冲突铁律、`C-01/C-02/C-03` 场景权重套餐、跨角色通用红黑榜（`GP-OK` / `GP-BAD`）。
2. **人物独立分支**：
   - `lora_memory/characters/starcatgirl_星夜猫娘.md` —— 主力原创角色「星夜猫娘」的触发词、各步数 Checkpoint 表现、专属勒肉/表情红黑榜（`CHAR-OK` / `CHAR-BAD`）与历次生图实测日志。
   - `Krea2_星夜猫娘LoRA_触发词与出图词典.md` —— 21 张训练原图的完整编号、景别、服装、姿势映射表（当用户说“参考训练集坐木地板伸腿那张”时查此表）。
   - `lora_memory/characters/_新人物LoRA分支模板.md` —— 后续新增人物 LoRA 时复制建档。
3. **画风 / 光影 / 画质独立分支（`lora_memory/styles/`）**：
   - `krea2_auroraNostalgia-AURORAL-1.1.md`（极光旧梦核心光影）
   - `light_krea2_loraholic.md`（轮廓与发丝辅助打光）
   - `NIJISIS_krea2_V_2.md`（插画/半写实画风 1）
   - `si_wooupp_000001000.md`（wooupp 美术厚涂画风 2）
   - `krea2-masterpieces-v51.md`（通用构图与画质）
   - `Detailer-KREA2.md`（微观纹理锐化）
   - `_新画风或功能LoRA分支模板.md`（后续新增画风卡时复制建档）

---

## 二、生图底座环境与 7 条提示词编写铁律（必守）

### 底座运行环境
- **UNET 底模**：`KreaNoct_V4_int8_convrot.safetensors`
- **文本编码器（CLIP）**：`qwen3-vl-4b-heretic_int8_dynamic_convrot.safetensors`（`type: krea2`，强自然语言与空间方位理解）
- **VAE**：`qwen_image_vae.safetensors`（配合 `VAEDecodeTiled` 防 2K 爆显存）
- **采样固定参数**：`Steps: 10 ~ 14` | **`CFG: 1.0`** | `Sampler: euler` | `Scheduler: simple` | **反向提示词（Negative Prompt）：全程留空**

### 🔴 7 条提示词铁律（含 Round 01 实测避雷修正）

1. **严禁使用括号权重语法**：
   - 在 `CFG = 1.0` + `Qwen3-VL` 下，**绝对禁止**写 `(heterochromia:1.4)`、`(barefoot:1.3)`、`((masterpiece))` 等旧版 SD 标签权重！括号数字不仅无法加权，还会破坏 Qwen3-VL 语义连贯性导致局部崩坏。想要强调某元素，直接用**更饱满的形容词 + 明确的空间位置句子**描写。
2. **紫发与左右异瞳必须显式强锚定（防偏浅、防同化）**：
   - 主触发词 `starcatgirl` 必须放在**整段英文最开头**。
   - **Round 01 教训**：挂载外部光影/画风 LoRA 时，仅写 `starcatgirl` 会导致**发色偏浅不够紫、异瞳被同化消失**。因此每次写词**必须显式重申深紫渐变发色与左右眼颜色**：
     - **发色猫耳星饰加固句**：`a petite anime catgirl with very deep rich violet-purple wavy long hair fading to pastel pink tips, an ahoge, fluffy dark-purple cat ears, a purple four-pointed star hairpin on her left ear, and a long fluffy cat tail`
     - **异瞳左右死锁句**（角色自身右眼=画面左侧为玫瑰粉；角色自身左眼=画面右侧为暖金琥珀）：`Striking vivid heterochromia clearly visible: her right eye glowing bright rose-pink and her left eye glowing bright warm golden-amber.`
3. **服装彻底解耦铁律（原皮 vs 自由换装）**：
   - 穿**星夜原皮**时：必须带子触发词 `star_outfit`（见下方标准词块）。
   - 穿**任何私服 / 泳装 / 新设计服装**时：**绝对禁止出现 `star_outfit` 或 `starry purple` 字样**！直接具体描写新衣服的领口、袖型、材质与颜色，否则胸口会串出四角星或袖子变成原皮离肩大喇叭袖。
4. **不对称单侧双环「互斥留空」铁律（防对称脑补）**：
   - 角色裸足模式的标准设定是：**右大腿环 + 左小腿/脚踝环**（一高一低、一右一左）。
   - **Round 01 教训**：只写 `on her right thigh ... on her left ankle`，扩散模型会因左右对称偏置自动在两条小腿上都画上环！
   - **强制写法**：必须同时声明**对侧完全光洁裸露无环**，且严禁把材质简写成 `purple lace garter`（会退化成廉价平面黑紫蕾丝）：
     ```text
     Asymmetric leg accessories strictly on opposite sides: a single light blue-violet semi-sheer pleated chiffon ruffle garter cinched with a thin dark blue-violet ribbon ONLY around her right mid-thigh (her left thigh completely bare with no garter), and a single matching light blue-violet sheer pleated chiffon ruffle ring cinched with a thin dark ribbon ONLY around her left lower ankle (her right ankle and calf completely bare with no ring).
     ```
5. **裸足「去骨感、保软糯二次元肉感」铁律**：
   - **Round 01 教训**：`KreaNoct_V4` 底模配合 `Detailer` / 写实画风卡时，默认会把裸足画得**骨感太强、脚背肌腱与骨骼棱角突出**。
   - **禁写词**：写脚时严禁使用 `slender feet`、`bony`、`sculpted`、`anatomically detailed tendons`。
   - **强制软糯足部锚点**：凡涉及露脚/裸足场景，固定拼入：
     ```text
     Soft, plump, smooth anime-like bare feet with delicate rounded toes, supple soft arches, and creamy pale skin without harsh bone or tendon lines.
     ```
6. **面部表情「具体肌肉动态化」铁律（打破千篇一律木脸）**：
   - **Round 01 教训**：泛泛写 `smiling` 或不写具体五官动态，极易出统一僵硬的平均脸。
   - 每次写词必须具体拆解到 **眉形（如挑眉/微蹙）+ 眼睑视线（如微眯/灵动斜睨）+ 嘴唇动态（如单侧坏笑露小虎牙/张嘴开怀笑/鼓腮嘟嘴）+ 脸颊红晕**。
   - *微嫌弃表情专属避雷*：绝不写 `upturned inner eyebrows`（会变哭丧八字眉）或重度 `grimacing`（会变咬牙狰狞脸）。
7. **背面猫尾防穿模 + 画布长宽比匹配铁律**：
   - 凡是**背面 / 3/4 背面回头 + 穿超短裙**视角，必加防穿模句：`her fluffy cat tail emerging cleanly from beneath the bottom hem of her miniskirt`（若穿 `star_outfit` 露背装，再加 `showing her bare upper back crossed by thin halter straps`）。
   - **画布尺寸建议**（给提示词时一并提醒用户）：
     - **全身站姿 / 坐姿伸腿 / 低机位裸足特写**：强烈建议用**竖屏 `1152×1728` 或 `1280×1920`**（给足脸部异瞳与脚趾单侧纱环像素）。
     - **`2560×1440` 超宽横屏**：仅推荐拍**腰上半身、趴桌托腮、飘窗横躺/斜倚**构图，不要在横屏里硬塞直立全身。

---

## 三、标准 Prompt 组装公式与速查词块库

### 1. 自然语言段落组装顺序
```text
starcatgirl, [体型发色猫耳星饰加固] + [鲜明粉金异瞳死锁]. [景别机位 + 身体姿势动作 + 具体眉眼唇微表情 + 猫尾动态]. [服装词块：star_outfit 原皮 或 全新私服描写]. [腿脚双形态词块 + 互斥留空声明 + 可选大腿勒肉感词块 + 软糯无骨感裸足词块]. [具体场景环境道具 + 主辅光源色调 + 景深与 2D-to-2.5D 动漫质感收尾].
```

### 2. 常用模块即插即用词块

- **【原皮 `star_outfit` 全套词块】**：
  ```text
  Wearing her star_outfit, a deep purple and white starry halter crop top with four-pointed star ornaments, detached off-shoulder wide ruffled bell sleeves, and a layered purple pleated miniskirt with white frills, gold chains, and dangling star pendants.
  ```
- **【腿脚模式 B：原设厚底鞋 + 泡泡袜 + 仅右大腿纱环】**（不露裸足时用）：
  ```text
  Wearing a single light blue-violet semi-sheer pleated chiffon ruffle thigh garter cinched with a thin dark blue-violet ribbon ONLY on her right thigh (her left thigh bare without a garter), white slouchy loose socks with dark purple inner cuffs and tiny star charms, and chunky dark purple-and-black platform shoes with iridescent glowing purple-blue soles.
  ```
- **【右大腿纱环勒肉感（Skindentation）三档可选】**：
  - *轻柔日常档*：`snug thigh garter resting gently against soft thighs with subtle skindentation`
  - *标准软糯档（推荐）*：`tight ruffled thigh garter pressing softly into supple plump thigh flesh, noticeable delicate skindentation with soft shadows along the band edges`
  - *近景特写强勒肉档*：`snug thigh garter digging gently into soft creamy thighs, pronounced skindentation, soft thigh flesh slightly bulging above and below the band, delicate skin shading`
- **【高辨识度灵动表情词块参考】**：
  - *狡黠猫系坏笑（破木脸首选）*：`looking at the viewer with a playful, mischievous cat-like smirk, slightly narrowed teasing eyes, raised eyebrows, a cute tiny fang peeking from her parted glossy lips, and a faint rosy blush`
  - *元气歪头开怀笑*：`tilting her head slightly and laughing cheerfully at the viewer with bright wide eyes, an open-mouthed joyful smile showing a tiny cute fang, and warm rosy blush across her cheeks`
  - *傲娇鼓腮微瞪*：`glancing at the viewer with low furrowed brows, cute puffed-out pouting cheeks, slightly narrowed heterochromatic eyes, and a grumpy flustered blush`
  - *慵懒托腮甜笑*：`leaning forward and resting her right cheek lazily in her right palm, gazing warmly at the viewer with half-lidded relaxed eyes and a soft gentle smile`
  - *生理性微嫌弃（2.5D 进阶）*：`low furrowed brows, asymmetrical squinting right eye, upper lip curled slightly upward on one side showing a tiny glimpse of upper teeth, soft glossy parted lips, mild disgusted "eww" expression`

---

## 四、给提示词时配套的参数建议（多 LoRA 权重速查）

当用户要生图提示词时，除了输出英文 Prompt，请根据场景顺带提醒 ComfyUI 里的推荐 LoRA 权重：

| 场景类型 | 人物 LoRA (`400`/`600`步) | `AURORAL 1.1` (极光) | `light_krea2` | `masterpieces` | `Detailer` | `NIJISIS` | `si_(wooupp)` | 推荐画布尺寸 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Round 02 保脸柔足夜景/黄昏（当前主力）** | `0.75 ~ 0.80` | `0.65 ~ 0.75` | `0.20 ~ 0.25` | `0.35` | **`0.10 ~ 0.12`** | `Bypass` | **`Bypass`** *(防洗色/骨感)* | 竖屏 `1152×1728` |
| **明亮白昼室内 / 阳光私服裸足** | `0.75 ~ 0.80` | **`0.35 ~ 0.50`** | `0.20 ~ 0.25` | `0.35` | **`0.10 ~ 0.12`** | `Bypass` | `Bypass` | 竖屏 `1152×1728` |
| **半身 / 飘窗斜倚 2K 氛围宽屏** | `0.80` | `0.75 ~ 0.90` | `0.25` | `0.35` | `0.15` | `Bypass` | `Bypass` 或 `<=0.15` | 横屏 `2560×1440` |

> **表情过拟合排查提醒**：若关掉 `si_(wooupp)` 且用了强表情词后，`_000000600` 表情依然偏僵，提醒用户固定同一个 Seed 切换为 **`_000000400`（权重 `0.85`）** 对比验证。

---

## 五、DSH 持续迭代记账规矩（每次用户反馈后必做）

本项目的核心价值在于**越用越准**。每当用户在 DSH 里发来生图结果或口头反馈（无论满意还是踩雷）：

1. **单人物特征/步数/专属词句经验**（例如某个表情词特别灵、某个姿势腿环最稳、`400` 步与 `600` 步对比结论）
   → 立即用 `edit` 工具更新 `lora_memory/characters/starcatgirl_星夜猫娘.md`（记入 `CHAR-OK-xx` / `CHAR-BAD-xx` 及底部实测日志）。
2. **单个画风/光影/细节 LoRA 的权重临界点经验**（例如 `AURORAL` 开 `0.70` 最保紫发、`si_(wooupp)` 开 `0.12` 刚好不抢异瞳）
   → 更新 `lora_memory/styles/` 下对应的独立 `.md` 分支。
3. **跨角色通用构图语法或多卡混搭套餐更新**
   → 更新 `lora_memory/00_全局总览与多LoRA叠挂矩阵.md`。
4. **新增任何人物或画风 LoRA**
   → 从 `lora_memory/characters/_新人物LoRA分支模板.md` 或 `lora_memory/styles/_新画风或功能LoRA分支模板.md` 复制创建新分支文件，并登记到 `00_全局总览与多LoRA叠挂矩阵.md` 注册总表。
