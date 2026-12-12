# Krea 2 星夜猫娘角色 LoRA — 触发词、图像映射与出图提示词词典

> **用途说明**：本词典与训练集 `D:\Gemini Lora 训练集\lora 训练` 中的 **21 组 `.jpg` + `.txt`** 严格同步，用于保证后续任何场景的 **ComfyUI (`KreaNoct_V4_int8_convrot` · `Qwen3-VL` · `CFG 1.0`)** 出图提示词与训练打标语法 **100% 对齐**。

---

## 一、核心触发词与模块化子触发词（出图必看）

| 模块槽位 | 触发词 / 标准英文词块 | 绑定的视觉特征（无需每次重复啰嗦） |
| :--- | :--- | :--- |
| **1. 主角色触发词（必填，放句首）** | `starcatgirl` | 娇小冷白皮二次元猫耳少女；浓郁**蓝紫渐粉**长波浪卷发（无双侧丸子头）+ 头顶呆毛（`ahoge`）；蓬松蓝紫渐粉猫耳与长猫尾；**右眼玫瑰粉（`rose-pink`）+ 左眼暖金琥珀（`golden-amber`）异瞳**；角色左耳旁**蓝紫四角星发饰** + 小星夹/星星耳坠。 |
| **2A. 星夜原皮（整套或半身）** | `wearing her star_outfit, a deep purple and white starry halter crop top with four-pointed star ornaments, detached off-shoulder wide ruffled bell sleeves, and a layered purple pleated miniskirt with white frills, gold chains, and dangling star pendants` | 深紫配白金边星空挂脖露脐上衣、胸口与腰部四角星饰品、离肩大喇叭荷叶袖、多层荷叶边超短裙配金链与四角星吊坠。（若拍**背面/回头**，可加 `showing her bare upper back crossed by thin halter straps`） |
| **2B. 日常/自由换装** | **不写 `star_outfit`**，直接用自然语言描述任意新服装 | 训练集中已用黑/白短袖 T 恤、浅灰短针织衫、米灰毛衣、淡藕粉开衫、深灰黑连帽卫衣、黑白百褶超短裙完成彻底解耦，可自由换任何服装。 |
| **3A. 腿脚模式 A：裸足双环** | `barefoot, wearing a light blue-violet semi-sheer pleated chiffon ruffle thigh garter cinched with a thin dark blue-violet ribbon on her right thigh and a matching light blue-violet sheer ruffled ankle ring cinched with a thin dark ribbon on her left ankle` | 冷白皮裸足五趾清晰 + **右大腿**浅蓝紫半透明双边荷叶褶纱大腿环（夹深蓝紫细缎带）+ **左脚踝**同材质荷叶褶纱脚踝环。 |
| **3B. 腿脚模式 B：原设鞋袜 + 右腿纱环** | `wearing a light blue-violet semi-sheer pleated chiffon ruffle thigh garter cinched with a thin dark blue-violet ribbon on her right thigh, white slouchy loose socks with dark purple inner cuffs and star charms, and chunky dark purple-and-black platform shoes with iridescent glowing purple-blue soles` | **右大腿**浅蓝紫荷叶褶纱大腿环 + 微露深紫内袜口并带星星吊坠的白色泡泡袜 + 黑紫厚底玛丽珍鞋（发光蓝紫渐变鞋底）。 |
| **4. 背面/回头猫尾防穿模锚点** | `her fluffy cat tail emerging cleanly from beneath the bottom hem of her miniskirt` | 确保背面或半回头超短裙视角下，猫尾自然从**裙摆下沿探出**，不从裙腰穿模。 |

### 防漂移加固补丁（仅在超大远景、极端光影或叠加强画风 LoRA 导致细节变淡时按需追加）
- **异瞳左右加固**：`heterochromia eyes with a rose-pink right eye and a golden-amber left eye`
- **发型与左耳星饰加固**：`long wavy vibrant blue-violet to lavender-pink hair with an ahoge and a four-pointed purple star hairpin on the left side of her hair`

---

## 二、ComfyUI 出图组装公式与进阶词块（`KreaNoct_V4` · `CFG 1.0`）

### 1. 标准自然语言提示词结构（与训练打标顺序完全一致）
```text
starcatgirl, [景别与镜头视角], [姿势动作与表情神态 + 猫尾动态], [服装描述 (star_outfit 或自定义服装)], [腿脚与饰品模式 (上半身特写可省略) + 可选勒肉感词块], [具体场景环境、构图与光影氛围].
```

> **工作流叠加提示（针对 `Krea2_作者同款光影+人物LoRA_工作流.json`）**：
> - 人物 LoRA 权重建议 **`0.80 ~ 0.90`**（可对比 `600` 步与 `800` 步版本）；`CFG = 1.0` 时反向提示词留空。
> - 工作流自带的 `NIJISIS_krea2_V_2 (0.45)` 与 `si_(wooupp) (0.40)` 偏写实/特定插画风；若发现压制了猫娘二次元五官或异瞳，将这两个画风 LoRA 调低至 **`0.15 ~ 0.25`** 或右键 `Bypass`，保留 `AURORAL 1.1` + `light_krea2` + `Detailer-KREA2` 即可获得极佳的 **2.5D 极光立体肤质与光影**。

### 2. 勒肉感（Skindentation）三档可选词块（拼接在右大腿纱环描述后）
- **轻微贴合（日常自然）**：
  `snug thigh garter resting gently against soft thighs, very subtle skindentation`
- **标准软糯（最百搭推荐）**：
  `tight ruffled thigh garter pressing softly into supple plump thigh flesh, noticeable delicate skindentation with soft shadows along the band edges`
- **近景强勒肉（低机位腿部特写）**：
  `snug thigh garter digging gently into soft creamy thighs, pronounced skindentation, soft thigh flesh slightly bulging above and below the band, delicate realistic skin shading`

### 3. 表情神态速查词块（全部对齐训练集已学表情 + 进阶微表情）
| 表情类型 | 对应训练参考图 | 推荐英文描述 |
| :--- | :--- | :--- |
| **温柔甜笑（闭嘴微抿）** | `577016c2` / `e23561c5` | `looking warmly at the viewer with a calm gentle closed-mouth smile and soft rosy blush on her cheeks` |
| **元气开怀笑（露口亮眼）** | `de506d1f` / `f4f1753f` | `laughing cheerfully with a bright open-mouthed smile and warm blush across her cheeks` |
| **托腮慵懒甜笑** | `8279bc3f` | `leaning forward and resting her right cheek and chin lazily in her right palm, smiling warmly and gently at the viewer` |
| **气鼓鼓鼓腮（傲娇生气）** | `194e2272` / `520fea6e` | `looking at the viewer with furrowed brows, puffed-out pouting cheeks, and a cute grumpy blush` |
| **不爽微瞪（冷脸嫌烦）** | `d48b95c2` | `furrowed brows and narrowed eyes with a mild annoyed displeased frown` |
| **生理性微嫌弃（进阶 2.5D）** | `ef9d101a`（基础锚点） | `low furrowed brows, asymmetrical squinting right eye, upper lip curled slightly upward on one side showing a tiny glimpse of upper teeth, soft glossy parted lips, mild disgusted "eww" expression` *(避雷：勿写 `upturned inner eyebrows` 或重度 `grimacing`)* |

---

## 三、21 张训练集图片与特征完整索引表

> 当你后续描述“用她坐在木地板伸腿那张的视角”、“参考白方块抬脚露脚底那张”或“穿粉色开衫那套衣服”时，直接按此表精准还原：

| # | 文件名 | 景别/视角 | 服装 | 腿脚与环饰 | 动作/表情/背景亮点 |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 01 | `Anime_character_glaring_at_viewer_d48b95c2.jpg` | 胸上近景微侧 | 深炭黑连帽抽绳卫衣 | *(画面外)* | 皱眉不爽微瞪；纯米白棚拍底 |
| 02 | `Character_design_with_flowing_hair_12e4c53f.jpg` | 全身正面站姿 | `star_outfit` 星夜原皮 | 原设鞋袜 + 右腿荷叶纱环 | 双手交叠在裙前略害羞甜笑；纯米白底 |
| 03 | `Character_design_with_flowing_hair_3aba0731.jpg` | 全身正面站姿 | `star_outfit` 星夜原皮 | 原设鞋袜 + 右腿荷叶纱环 | 双臂自然微张完整露出腰腹细节；纯米白底 |
| 04 | `Character_laughing_in_white_sweater_de506d1f.jpg` | 腰上半身正面 | 燕麦浅灰圆领罗纹毛衣 + 深色百褶裙 | *(画面外)* | 微前倾开怀大笑脸红；室内白墙木地板 |
| 05 | `Character_portrait_smiling_in_studio_6a56d3c8.jpg` | 腰上半身特写 | `star_outfit` 上半身细节 | *(画面外)* | 微歪头元气张嘴笑；纯白底 *(与 #21 极近似)* |
| 06 | `Character_sitting_in_studio_setting_ec07c118.jpg` | 全身正面坐姿 | `star_outfit` 星夜原皮 | 原设鞋袜 + 右腿荷叶纱环 | 坐白色方台上，双手垂放两膝之间；米白底 |
| 07 | `Character_sitting_on_beige_sofa_e23561c5.jpg` | 全身正面坐姿 | `star_outfit` 星夜原皮 | **裸足双环**（右腿纱环带小星坠+左踝纱环） | 坐米色布艺沙发双手扶垫；阳光客厅窗帘绿植地毯 |
| 08 | `Character_sitting_on_white_step_70e25d16.jpg` | 全身正面坐姿 | `star_outfit` 星夜原皮 | 原设鞋袜 + 右腿荷叶纱环 | 坐白色双层台阶双手扶身体两侧露腰腹；米白底 |
| 09 | `Character_sitting_on_wooden_bench_dd07c04e.jpg` | 全身正面坐姿 | 黑色修身短袖 T 恤 + 白色高腰百褶短裙 | 原设鞋袜 + 右腿荷叶纱环(带小星坠) | 坐浅色木条长椅双手扶椅面；米白墙 |
| 10 | `Character_sitting_on_wooden_floor_a2a1ce7b.jpg` | 全身低机位近景 | 浅灰短款针织毛衣(微露腰) + 深藏青百褶短裙 | **裸足双环**（右腿纱环+左踝纱环） | 坐木地板屈膝抱腿双手搭膝头，尾平铺地面 |
| 11 | `Character_sitting_on_wooden_floor_f13ba20f.jpg` | 全身低机位伸腿 | 浅灰短款针织毛衣 + 深藏青百褶短裙 | **裸足双环**（右腿纱环+左踝纱环清晰展示） | 坐木地板双腿向前伸展双手搭膝，猫尾在左肩后翘起 |
| 12 | `Character_standing_in_white_shirt_520fea6e.jpg` | 全身正面站姿 | 白色修身短袖 T 恤 + 黑色高腰超短百褶裙 | **裸足双环**（右腿纱环+左踝纱环） | 正面站立微嘟嘴傲娇神态，猫尾在身后翘起；纯白底 |
| 13 | `Character_wearing_black_top_and_ba9efade.jpg` | 全身微侧动态站姿 | 黑色修身短袖 T 恤 + 白色高腰百褶短裙 | 原设鞋袜 + 右腿荷叶纱环(带四角星坠) | 单腿站立、右腿屈膝抬起双手轻搭右膝甜笑；纯白底 |
| 14 | `Editing_character_face_and_blush_ef9d101a.jpg` | 胸上正面特写 | 深炭黑连帽抽绳卫衣 | *(画面外)* | 右眼微眯、低皱眉、露齿尴尬/微嫌弃表情；米白底 |
| 15 | `Fixing_cat_tail_placement_166621ae.jpg` | 全身 3/4 背面回头 | 白色短袖 T 恤 + 黑色高腰百褶短裙 | 裸足双环 *(注：此图原画为左腿环+右踝环，已如实标注防空间混淆)* | 背对站立从左肩回头甜笑，**猫尾从裙摆下沿探出**；阳光木地板 |
| 16 | `Fixing_cat_tail_placement_b7399ca8.jpg` | 全身 3/4 背面回头 | `star_outfit` 露背细挂脖系带背面 | 原设鞋袜(后跟紫蝴蝶结) + **右腿**荷叶纱环 | 背对站立回头甜笑，展示原皮露背与**裙底出猫尾**；米白底 |
| 17 | `Grumpy_cat-eared_girl_glancing_back_194e2272.jpg` | 腰上半身 3/4 侧 | 白色圆领短袖 T 恤 | *(画面外)* | 皱眉鼓腮气鼓鼓脸红看镜头，身后露猫尾尖；米白底 |
| 18 | `Modify_character_accessories_in_studio_3c2660fa.jpg` | 全身低机位脚部特写 | `star_outfit` 星夜原皮 | **裸足双环**（双脚微抬朝向镜头露脚底与脚趾） | 坐白色立方体方台双手扶台面抬双脚；纯白底 |
| 19 | `Woman_resting_chin_on_hand_8279bc3f.jpg` | 腰上半身正面特写 | `star_outfit` 上半身细节 | *(画面外)* | 趴白桌面右手托右腮慵懒温柔微笑；米白底 |
| 20 | `Woman_smiling_in_pink_cardigan_577016c2.jpg` | 胸上 3/4 近景 | 淡藕粉罗纹针织开衫 + 白色圆领内搭 T 恤 | *(画面外)* | 温柔平静闭嘴微笑微脸红；暖米白底 |
| 21 | `Woman_smiling_in_studio_setting_f4f1753f.jpg` | 腰上半身特写 | `star_outfit` 上半身(带星座暗纹与腰间金链头) | *(画面外)* | 微歪头元气张嘴笑；浅米白底 |

---

## 四、Colab (`Krea2_LoRA_Train_Colab.ipynb`) 开练前必对的 2 个开关

1. **第 2 格 `TRIGGER_WORD`**：务必从默认的 `ohwx woman` 改为 **`starcatgirl`**（否则 `ai-toolkit` 会在标签前额外拼上 `ohwx woman`）。
2. **第 4 格 `CAPTION_MODE`**：务必在下拉框选择 **`keep_existing`**（保留我们写好的 21 份精修解耦 `.txt` 标签，不要用 `simple_trigger_only` 覆盖）。
