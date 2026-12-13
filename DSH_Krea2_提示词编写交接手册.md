# Krea 2 多 LoRA 生图提示词编写交接手册（DSH 专用版）

> **交接说明**：本文档汇总了前期 **21 张精修解耦图集打标设定**、**ComfyUI `KreaNoct_V4` + `Qwen3-VL` 底模特性**、**多 LoRA 叠挂冲突矩阵**以及 **Round 01 ~ Round 18 实测踩坑与定案结论**。在编写任何生图提示词或记录生图反馈时，请以本手册与同目录下的 `lora_memory/` 记忆库为准（左右口径全库统一按**角色自身视角**：`her right` = 角色右侧 = 画面左侧）。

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
   - `Famegrid-Standard-Krea-2.md`（新接入 2.5D 写实皮肤体积与真实光影卡 · 槽位 `#17`）
   - `nicegirls_krea2.md`（新接入 2.5D 柔和人像美颜肤质写实卡 · 槽位 `#18`）
   - `_新画风或功能LoRA分支模板.md`（后续新增画风卡时复制建档）

---

## 二、生图底座环境与 7 条提示词编写铁律（必守）

### 底座运行环境
- **UNET 底模**：`KreaNoct_V4_int8_convrot.safetensors`
- **文本编码器（CLIP）**：`qwen3-vl-4b-heretic_int8_dynamic_convrot.safetensors`（`type: krea2`，强自然语言与空间方位理解）
- **VAE**：`qwen_image_vae.safetensors`（配合 `VAEDecodeTiled` 防 2K 爆显存）
- **采样固定参数**：`Steps: 10 ~ 14` | **`CFG: 1.0`** | `Sampler: euler` | `Scheduler: simple` | **反向提示词（Negative Prompt）：全程留空**

### 🔴 核心提示词铁律（含 Round 01 ~ 18 实测避雷修正）

1. **严禁使用括号权重语法**：
   - 在 `CFG = 1.0` + `Qwen3-VL` 下，**绝对禁止**写 `(heterochromia:1.4)`、`(barefoot:1.3)`、`((masterpiece))` 等旧版 SD 标签权重！括号数字不仅无法加权，还会破坏 Qwen3-VL 语义连贯性导致局部崩坏。想要强调某元素，直接用**更饱满的形容词 + 明确的空间位置与正向数量锚定**描写。
2. **紫发与左右异瞳必须显式强锚定（防偏浅、防同化、防特写黏连）**：
   - 主触发词 `starcatgirl` 必须放在**整段英文最开头**。
   - **显式重申深紫渐变发色与左右眼颜色**（湿身场景里发色锚定必须写在湿发描述**之前**，否则变纯黑）：
     - **发色猫耳星饰加固句**：`a petite anime catgirl with very deep rich violet-purple wavy long hair fading to pastel pink tips, an ahoge, fluffy dark-purple cat ears, a purple four-pointed star hairpin on her left ear, and a long fluffy cat tail`
     - **异瞳左右死锁句**（角色自身右眼=玫瑰粉；左眼=暖金琥珀）：`Striking vivid heterochromia clearly visible: her right eye glowing bright rose-pink and her left eye glowing bright warm golden-amber.`
     - *大眼/面部特写防头发塑料黏连（`CHAR-BAD-17`）*：特写镜头必补发丝分缕句 `fine airy locks, soft silky strands falling individually with clear separation between layers, delicate wispy ends that break apart instead of clumping, a soft satin sheen rather than glossy plastic highlights`。
3. **默认锁定原皮 & 换装彻底解耦铁律**：
   - 🔴 **默认原皮锁定（`Round 06` 铁律）**：**用户未明确要求换私服/泳装/新衣服时，一律写 `star_outfit` 星夜原皮**，严禁自作主张搭配毛衣/格纹裙等私服！
   - **自由换装解耦**：仅当用户明确要求换装时，**彻底删掉 `star_outfit` 与 `starry purple`**，直接具体描写新衣服的领口、袖型、材质与颜色。
4. **不对称单侧双环「拆名词 + 正向数量锚定」铁律（`CHAR-OK-03` / `GP-OK-01` 已验证零对称）**：
   - 角色裸足模式（模式 A）为：**右大腿环 + 左脚踝环**。
   - **Round 02/03 关键定案**：① 腿脚段开头**必须保留正式触发词 `barefoot`**；② 严禁写 `matching`、严禁两处都叫 `ring`、严禁写 `no ring`（`CFG=1.0` 下否定词与 `matching` 反而会触发双脚踝对称补全！）；③ 改用 **`garter` vs `ankle cuff` 拆名词 + `exactly one` 正向数量锚定 + 对侧正向光洁裸肤**（蹲姿需双腿并拢蹲防遮挡；偶发残余对称属训练集结构偏置，不列为重跑失败项）：
     ```text
     barefoot, wearing asymmetric leg accessories: exactly one pale blue-violet semi-sheer pleated chiffon ruffle garter, cinched with a thin dark blue-violet ribbon, wraps only her right mid-thigh and presses softly into supple plump thigh flesh with gentle skindentation, while her left thigh is smooth bare creamy skin. Low on her left ankle sits exactly one soft ruffle cuff in pale blue-violet sheer chiffon tied with a slim navy ribbon, while her right ankle and calf are smooth bare creamy skin all the way down. There is only one ankle cuff in this entire image.
     ```
   - *裁切至膝上注意（`CHAR-BAD-18`）*：构图裁到膝盖上方时，**只删鞋袜与脚，保留右大腿环描述**，避免大腿空无一物。
5. **裸足「去骨感、保软糯」& 走姿防崴脚铁律**：
   - **禁写词**：严禁使用 `slender feet`、`bony`、`sculpted`、`anatomically detailed tendons`。
   - **强制软糯足部锚点**：露裸足场景固定拼入：
     ```text
     Soft, plump, smooth anime-like bare feet with delicate rounded toes, supple soft arches, and creamy pale skin without harsh bone or tendon lines.
     ```
   - *走姿防前脚崴脚（`CHAR-BAD-16`）*：动态行走优先写**前脚悬空未落地、后脚单承重**（`her front foot still in the air, only her back foot bearing her weight`）；若写支撑脚落地，禁止 `planted` 与 `soles landing` 混写，且必加脚背朝上 `the top of her foot angled upward so her instep faces the sky`。
6. **面部表情「画幅匹配 + 左右同句绑定」铁律**：
   - **画幅匹配（`GP-BAD-05`）**：全身图脸部仅约 150px，只给简洁清晰表情；精细五官微表情**必须配胸像/近景特写**（一图只验一个变量）。
   - **非对称表情同句绑定（`GP-OK-02`）**：高低眉/大小眼与单侧挑唇必须在同一句内用 `on that same side ... ; on the opposite side ...` 绑定；*嫌弃脸禁露齿（`CHAR-BAD-13`：一写 `baring teeth` / `parted lips` 秒变咧嘴笑，目前列为 `T-01` 挂起项）*。
7. **双手落点指派、尾巴禁缠肢体、机位三要素 & 大场景铁律**：
   - **防第三只手（`CHAR-OK-06` / `GP-BAD-07`）**：背面、大动作或穿原皮分离式喇叭袖时，**必须给左右手各指派具体落点 + `exactly two arms`**，并声明 `detached bell sleeves hang beside her upper arms`。
   - **尾巴禁缠绕肢体（`GP-BAD-04` / `CHAR-BAD-09`）**：严禁写 `tail curling around her calf/leg/ankle`（会被实体化成脚踝毛环！），尾巴只写静止位置与尾尖微动；**模式 B（穿鞋袜）全段严禁出现 `ankle` 一词**。
   - **背面猫尾防穿模**：背面/回头超短裙必加 `her fluffy cat tail emerging cleanly from beneath the bottom hem of her miniskirt`。
   - **低机位仰拍三要素死锁（`GP-BAD-06`）**：必须同时写死 ①入画范围（如 `framing her from the waist up`）②镜头高度（`the camera sits level with her chest`）③仰角方向（`tilted upward so she looms over the lens`）。
   - **戏剧性大场景三条定调**：① 绝不正面站桩（必做扶栏俯瞰、拢碎发、迎风按裙等环境互动）；② 贴地极端仰拍（`extreme low-angle shot` 踢除杂乱地面，只留人物剪影+天空）；③ 狠压正面光吃背后闪电/霓虹高对比逆光轮廓光（`dramatic rim lighting`）。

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
- **【腿脚模式 B：原设厚底鞋 + 双层袜（内深紫 + 外纯白棉质护腿袜）+ 仅右大腿纱环（`CHAR-OK-05` 双层袜定案版）】**（穿鞋袜时用，严禁对白袜使用 `chiffon`/`ruffle`，且全段严禁出现 `ankle`）：
  ```text
  Wearing exactly one light blue-violet semi-sheer pleated chiffon ruffle garter cinched with a thin dark blue-violet ribbon only on her right mid-thigh (while her left thigh is smooth bare creamy skin), layered double-layer socks on both lower legs consisting of snug dark purple inner crew socks peeking cleanly above thick bunched pure neutral white ribbed cotton outer leg warmers in matte yarn with tiny star charms, and chunky dark purple-and-black platform shoes with iridescent glowing purple-blue soles.
  ```
- **【防第三只手双臂指派词块（`CHAR-OK-06`）】**（按实际动作替换落点）：
  ```text
  Exactly two arms: her left hand rests lightly on [具体支撑物], her right hand holds [裙摆边缘/透明伞柄/自身动作], both hands clearly visible, with detached bell sleeves hanging beside her upper arms.
  ```
- **【淋雨湿身水珠词块（`CHAR-OK-07`，须放在紫发色锚定之后）】**：
  ```text
  Her long hair is damp and heavy, darkened by the water with strands clinging to her cheeks, neck and shoulders while still clearly reading as violet-purple fading to pastel pink. Water droplets bead across all of her exposed skin — on her cheek, jawline, neck, collarbones, shoulders and bare thighs — with single drops sliding down her skin and catching the neon light, her skin glistening with a wet sheen.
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

| 套餐 / 场景类型 | 人物 (`600`步) | `AURORAL 1.1` | `light_krea2` | `masterpieces` | `Detailer` | `NIJISIS` / `si_wooupp` | `Famegrid` / `nicegirls` (新 2.5D) | 推荐画布尺寸 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`C-01` 极光夜空/黄昏保脸柔足** | `0.75 ~ 0.80` | `0.65 ~ 0.75` | `0.20 ~ 0.25` | `0.35` | `0.10 ~ 0.12` | `Bypass` (或 `wooupp 0.15`) | 2D期 `Bypass` | 竖屏 `1152×1728` |
| **`C-02` / `C-04` 白昼室内逆光光斑** | `0.75 ~ 0.80` | **`0.35 ~ 0.50`** | `0.20 ~ 0.25` | `0.35` | `0.10 ~ 0.12` | `Bypass` | 2D期 `Bypass` | 竖屏 `1152×1728` |
| **`C-05` 雨夜街头 / 裸足或打伞湿身** | `0.80` | `0.70` | **`0.30`** | `0.35` | `0.10 ~ 0.12` | `Bypass` | 2D期 `Bypass` | 竖屏 `1152×1728` |
| **`C-06` 16:9 2.5D 电影 CG 近景防油发（当前全图主力）** | **`0.85`** | `0.55 ~ 0.65` *(暖金/白车 `0.50~0.55`)* | **`0.22`** | `0.35` | **`0.08`** | `NIJISIS Bypass` / `wooupp 0.10~0.12` | 待试权时 `Ctrl+B` | **横屏 `1920×1080`** *(测 Seed `1600×900`)* |
| **`L-02` 局部修腿/修脚终定案主力（用户拍板 ✅）** | **`Bypass`** | **`1.00`** | **`0.40`** | **`Bypass`** | **`0.08`** | `NIJISIS` / `wooupp` 全 `Bypass` | **`Famegrid 0.83` + `nicegirls 0.30`** | `expand=12/blend=8` + **`DifferentialDiffusion 0.35`** + 干爽光泽肉感词（无雨禁加水） |
| **`F-02` 局部修脸终定案主力（大场景微写实+宝石瞳 ✅）** | **`0.68`** | **`0.65 ~ 0.75`** *(白昼 `0.50`)* | **`0.35`** | **`0.25`** | **`0.14`** | `NIJISIS` / `wooupp` 全 `Bypass` | **`Famegrid 0.30` + `nicegirls 0.18`** | 小脸 `expand=6/blend=6` + **`DifferentialDiffusion 0.35`** + **`Steps 18 / Denoise 0.42~0.44`** |
| **`F-03` 局部修脸·暗黑/赛博自发光宝石眼（新突破 ✅）** | **`0.72`** | **`0.90 ~ 0.95`** | **`0.75 ~ 1.00`** *(实测 `1.00` 极妙)* | **`0.25`** | **`0.14`** | `NIJISIS` / `wooupp` 全 `Bypass` | **`Famegrid 0.22` + `nicegirls 0.15`** | 小脸 `expand=6/blend=6` + **`DifferentialDiffusion 0.35`** + **`Steps 18 / Denoise 0.54~0.56`** + `GP-OK-11` |
| **新卡 2.5D 阶梯试权（全图待测）** | `0.75 ~ 0.80` | `0.65 ~ 0.80` | `0.25` | `0.35` | `0.08 ~ 0.10` | **`Bypass`** | 单卡 `0.20 → 0.35 → 0.50` 同 Seed 对比 | 按构图选竖/横 |

> **注**：Round 02 已证实 `000000600` 步并未过拟合（Round 01 的木脸与洗色系 `si_(wooupp)=0.40` + `AURORAL=1.00` 所致），当前日常主力稳定使用 `_000000600`（`0.75 ~ 0.85`）。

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
