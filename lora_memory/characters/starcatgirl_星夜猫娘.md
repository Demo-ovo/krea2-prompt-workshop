# 【人物分支】星夜猫娘（`starcatgirl`）实战记忆与提示词档案

- **模型文件**：`my_character_krea2_v1.safetensors`（及 `_000000200` / `_000000400` / `_000000600` / `_000000800`）
- **训练底模**：`krea/Krea-2-Raw`（21 张精修解耦图集，`fast_768`，Rank 16，800 步）
- **完整 21 图训练词典关联**：[Krea2_星夜猫娘LoRA_触发词与出图词典.md](../../Krea2_星夜猫娘LoRA_触发词与出图词典.md)

---

## 一、专属触发词与模块槽位速查

1. **主触发词（必放句首）**：`starcatgirl`
   - *已绑定永久特征*：冷白皮娇小猫耳少女、蓝紫渐粉长波浪卷发（无双侧丸子头）+ 呆毛 `ahoge`、蓬松猫耳与长猫尾、**右眼玫瑰粉 `rose-pink` + 左眼暖金琥珀 `golden-amber` 异瞳**、角色左耳旁蓝紫四角星发饰 + 小星夹/耳坠。
2. **星夜原皮子触发词（`star_outfit`）**：
   - `wearing her star_outfit, a deep purple and white starry halter crop top with four-pointed star ornaments, detached off-shoulder wide ruffled bell sleeves, and a layered purple pleated miniskirt with white frills, gold chains, and dangling star pendants`
   - *背面露背补充*：`showing her bare upper back crossed by thin halter straps`
   - *自由换装铁律*：穿任何其他服装时**绝对不写 `star_outfit`**。
   - 🔴 *默认服装规则*：**用户没有明确要求换装时，一律写 `star_outfit` 原皮**，不要自行搭配私服。场景/姿势/光影/表情可自由设计，服装是默认锁定项。（`2026-12-12` 曾擅自换成针织毛衣+格纹裙，整张作废）
3. **腿脚双形态标准词块**：
   - **模式 A（裸足双环）**：`barefoot, wearing a light blue-violet semi-sheer pleated chiffon ruffle thigh garter cinched with a thin dark blue-violet ribbon on her right thigh and a matching light blue-violet sheer ruffled ankle ring cinched with a thin dark ribbon on her left ankle`
   - ⚠️ *裸足使用规范（`2026-12-12` 定）*：①**`barefoot` 是训练 caption 的正式触发词**，必须出现在腿脚段开头，**不能改写成 `her feet completely bare` / `bare toes`** 之类同义句，那样触发会变弱；②但原句中的 `a matching light blue-violet sheer ruffled ankle ring` 是**双环病灶来源**（`GP-BAD-03`），环句必须换成 `CHAR-OK-03` 的数量锚定写法。**一句话：保留触发词 `barefoot`，重写环句。**
   - **模式 B（原设鞋袜+右腿纱环｜`2026-12-12` 定案版）**：`wearing exactly one light blue-violet semi-sheer pleated chiffon ruffle garter cinched with a thin dark blue-violet ribbon only on her right mid-thigh, thick plain white ribbed cotton leg warmers bunched around her lower legs in matte yarn with dark purple cuffs at the top and tiny star charms, and chunky dark purple-and-black platform shoes with iridescent glowing purple-blue soles`
   - ⚠️ *袜型定案说明（`2026-12-12`）*：旧写法 `white slouchy loose socks` 会恒出**浅蓝紫半透褶纱袜**（训练先验，与纱环同材质，白昼暖光也不变暖）。改用 `leg warmers` + `ribbed cotton` + `matte yarn` 后白袜成功，用户确认「非常对」→ **模式 B 从此默认此句**，`socks`/`chiffon`/`ruffle` 三个词不再出现在袜子描述里。
4. **超短裙背面防穿模句**：
   - `her fluffy cat tail emerging cleanly from beneath the bottom hem of her miniskirt`

---

## 二、四个步数节点实测表现（`200 / 400 / 600 / 800` 步）

| Checkpoint 版本 | 推荐权重 | 五官/异瞳/发饰稳定性 | 原皮还原度 | 换装/换大场景自由度 | 实测结论与适用场景 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`_000000200`** | — | *待测* | *待测* | *待测* | 预计欠拟合，仅备查 |
| **`_000000400`** | `0.80 ~ 0.85` | *待 Round 02 对比* | *待测* | *待测* | **表情灵活性对照候选**（用于与 `600` 步同 Seed A/B 对比，排查表情统一是否微过拟合） |
| **`_000000600`** | `0.75 ~ 0.85` | Round 01 默认多卡下异瞳/紫发偏淡 | 良好 | *待测* | **当前主力实测版本**（Round 02 复验：紫发/异瞳/表情已全部回正 → Round 01 的木脸与浅发主因是画风卡叠挂，非 `600` 步过拟合；`400` 步同 Seed 对照降为次要排查） |
| **`_000000800`** | `0.80 ~ 0.85` | *待首测* | *待首测* | *待首测* | **重点首测候选 B**（特征最牢，排查是否带出纯白棚拍底倾向） |

---

## 三、与其他画风/光影 LoRA 的配对表现

| 搭配的 LoRA 分支 | 兼容度 | 实测安全权重上限 | 互动现象与调参笔记 |
| :--- | :---: | :---: | :--- |
| `AURORAL 1.1`（极光旧梦） | 🟢 极佳 | `1.00`（夜景）/ `0.50`（白昼室内） | 能把 2D 训练底图直接拉出通透的 2.5D 立体冷白肤质与发丝逆光 |
| `light_krea2`（辅助打光） | 🟢 极佳 | `0.25` | 增强波浪卷发与猫耳绒毛边缘高光 |
| `NIJISIS_krea2_V_2` | ⚠️ 需控权 | `<= 0.20`（或 `Bypass`） | 开 `0.45` 容易抢走二次元猫娘脸型并冲淡粉金异瞳饱和度 |
| `si_(wooupp)` | ⚠️ 需控权 | `<= 0.20`（或 `Bypass`） | 同上，与 `NIJISIS` 双开极易导致角色不像本人 |
| `krea2-masterpieces-v51` | 🟢 良好 | `0.35 ~ 0.40` | 改善全身与大场景构图层次 |
| `Detailer-KREA2` | 🟢 良好 | `0.15 ~ 0.20` | 观察过高时是否会让浅蓝紫荷叶褶纱环纹理过碎 |

---

## 四、角色专属提示词红黑榜（满意金句 vs 翻车黑名单）

### 🌟 实测满意的角色专属黄金句式（`CHAR-OK-xx`）
| 编号 | 部位/维度 | 中文意图 | 实测好使的英文表达 | 备注 |
| :-: | :--- | :--- | :--- | :--- |
| **CHAR-OK-01** | 勒肉感（标准档） | 右大腿纱环软糯微勒肉 | `tight ruffled thigh garter pressing softly into supple plump thigh flesh, noticeable delicate skindentation with soft shadows along the band edges` | **`2026-12-12` 站姿实测成立**（实际用的是简版 `... pressing softly into supple plump thigh flesh with gentle skindentation`）。**标准档在站姿下就够，无需升强档**；强档留给低机位腿部特写 |
| **CHAR-OK-02** | 勒肉感（特写强档） | 低机位特写明显勒肉感 | `snug thigh garter digging gently into soft creamy thighs, pronounced skindentation, soft thigh flesh slightly bulging above and below the band, delicate realistic skin shading` | 低机位腿部近景专用 |
| **CHAR-OK-03** | 不对称双环（**已验证·首选写法**） | 右大腿环 + 左踝环，且**绝不对称** | `exactly one pale blue-violet semi-sheer pleated chiffon ruffle garter, cinched with a thin dark blue-violet ribbon, wraps only her right mid-thigh and presses softly into supple plump thigh flesh with gentle skindentation, while her left thigh is smooth bare creamy skin. Low on her left ankle sits exactly one soft ruffle cuff in pale blue-violet sheer chiffon tied with a slim navy ribbon, while her right ankle and calf are smooth bare creamy skin all the way down. There is only one ankle cuff in this entire image.` | **`2026-12-12` 一次成功、零对称**（此前同场景必出双环）。四个生效点：①删 `matching`；②脚踝改叫 `ankle cuff`、全段无 `ring`；③`exactly one` / `only one ... in this entire image` 数量锚定；④对侧写「smooth bare creamy skin」而非 `no ring` |
| **CHAR-OK-04** | 嫌弃脸（**v3·嘴角上挑+同侧低眉压睑｜待复验**） | 皱鼻 + 单侧嘴角**上挑** + 同侧低眉压上睑 + 对侧挑眉睁眼 + 俯视 | `the bridge of her nose crinkled up in a clear "ew" grimace, her right mouth corner pulled up in a lopsided sneer with her upper lip lifted on that side baring a glimpse of her upper front teeth, her lips lightly parted, and on that same side her right eyebrow is pulled low while her right upper eyelid presses down slightly so that her right eye sits narrower; on the opposite side her left eyebrow arches high and her left eye stays wider and more open, both pupils aimed down at the lens as if looking down at something beneath her, a hot pink flush across her cheeks and the tip of her nose` | **v1/v2 均弃用**：`brows knitted low`+`narrowed` → 变发怒；`corners drawn down` → 变委屈。v3 铁律：**嘴角上挑那一侧＝低眉＋压上睑；另一侧＝挑眉＋睁大**，且左右对应必须写在**同一句**里。**必配胸像/低机位特写** |
| **CHAR-OK-05** | 白色护腿袜（**模式 B 标准袜型 · 已验证**） | 真白、棉质哑光、不透明，不掺浅蓝紫 | `thick plain white ribbed cotton leg warmers bunched around her lower legs in matte yarn with dark purple cuffs at the top and tiny star charms` | **`2026-12-12` 用户确认「非常对」，定为模式 B 默认**。三个生效点：①名词用 `leg warmers` 而非 `socks`；②`ribbed cotton` + `matte yarn` 锁材质与哑光；③整句避开 `socks`/`chiffon`/`ruffle` |
| **CHAR-OK-06** | 手部指派（**防第三只手 · 已验证**） | 背面 / 大动作 / 分离袖套构图里保证只有两只手 | `Exactly two arms: her left hand rests lightly on the metal guardrail beside her, her right hand holds the edge of her pleated skirt by her right hip, both hands clearly visible and empty, with no hand behind her back.` ＋ `detached bell sleeves that hang beside her upper arms` | **`2026-12-12` 一次成功，手部干净**。核心不是写「两只手」，而是**给每只手一个具体落点**＋`exactly two arms` 数量锚定 |
| **CHAR-OK-07** | 湿身 · 雨滴水珠（**已验证**） | 淋雨后皮肤上要有可见水珠，而不是一层油光 | `her long hair is damp and heavy, darkened by the water, strands clinging to her cheeks, neck and shoulders while still clearly reading as violet-purple fading to pastel pink ... Water droplets bead across all of her exposed skin — on her cheek, jawline, neck, collarbones, shoulders and bare thighs — with single drops sliding down her skin and catching the neon light, her skin glistening with a wet sheen` | `2026-12-12` 成立。两个要点：①**发色锚定句必须写在湿发描述之前**，否则头发变纯黑；②水滴要**点名部位**，抽象写 `wet` 只会出一层油光 |
| **CHAR-OK-08** | 2.5D 顺滑大波浪（**已验证·近景防油发首选**） | 16:9 电影近景头发顺滑成束、零油光零炸丝 | `styled in calm neat smooth large waves draped tidily over her shoulders and smoothly down her back, clean cohesive hair locks with tidy contours, minimal stray strands, and a soft matte-satin hair texture` + 逆光限定 `along only the smooth outer silhouette of her hair` | `2026-12-12` 《艾尔登法环 `00013_`》《星际穿越 `00027_`》《速 5 `00041_`》连测毕业；近景优先替代 `CHAR-BAD-17` 碎发词 |
| **CHAR-OK-09** | 2D 脸+2.5D 身体分区 & 防洗瞳（**已验证**） | 强光电影场景里保住 2D 精致脸与粉金异瞳 | `clean 2D anime facial features, crisp delicate anime linework, smooth soft anime skin` + `her right eye with a luminous ruby-pink iris and her left eye with a glowing golden-amber iris, crystal-clear jewel-like 2D anime eyes with crisp white catchlights` + `soft moody cool shadows fall cleanly across her face` + 身体环境用 `rich 2.5D painterly volumetric shading` | `2026-12-12` `C-06` 全系列验证有效（`starcatgirl 0.85` + `si_(wooupp) 0.10~0.12`） |

### ❌ 实测不满意的角色专属黑名单（`CHAR-BAD-xx`）
| 编号 | 部位/维度 | 想表达的意图 | ❌ 翻车/禁写词法 | 💥 实际画歪现象 | ✅ 修正替换写法 |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **CHAR-BAD-01** | 微嫌弃表情 | 生理性嫌弃皱眉露齿 | `upturned inner eyebrows`, `grimacing` | 变成委屈八字眉哭丧脸，或死咬牙关表情狰狞 | `low furrowed brows, asymmetrical squinting right eye, upper lip curled slightly upward on one side showing a tiny glimpse of upper teeth, soft glossy parted lips, mild disgusted "eww" expression` |
| **CHAR-BAD-02** | 腿脚纱环材质 | 浅蓝紫蓬松荷叶褶纱环 | `purple lace garter`, `lace ankle band` | 退化成贴皮廉价平面镂空黑/紫蕾丝，丢失双边立体褶纱感 | `light blue-violet semi-sheer pleated chiffon ruffle thigh garter cinched with a thin dark blue-violet ribbon` |
| **CHAR-BAD-03** | 换装解耦 | 穿私服/新装 | 句中残留 `star_outfit` 或 `starry purple` | 新衣服胸口串出四角星或袖子变成离肩喇叭袖 | 彻底去掉 `star_outfit`，明确写出新衣服领口、袖型与面料颜色 |
| **CHAR-BAD-04** | 画布构图 | 全身站姿/露脚特写 | 用 `2560×1440` 超宽横屏直出全身站立 | 猫耳顶破画框，或裸足五趾像素不足粘连 | 全身站立与腿脚近景优先切竖图（`1152×1728` / `1344×2016`）；横屏优先拍半身、坐姿或斜倚构图 |
| **CHAR-BAD-05** | 不对称腿环 | 右大腿环 + 左小腿环 | 仅写 `on her right thigh ... on her left ankle`（未声明另一侧裸露） | 出现对称小腿环，未拉开“右大腿 vs 左小腿”高低错位 | 写明互斥留空：`ONLY on her right thigh (left thigh completely bare), and ONLY on her left ankle (right ankle completely bare)` |
| **CHAR-BAD-06** | 发色与异瞳 | 深蓝紫发色与明显粉金异瞳 | 仅写 `starcatgirl` 不重申发色瞳色，或叠挂过高画风 LoRA | 发色偏浅灰不够紫，异瞳被同化不显现 | 句中显式锚定：`deep rich violet-purple hair fading to pastel pink tips` + `striking vivid heterochromia, her right eye bright rose-pink and her left eye bright golden-amber` |
| **CHAR-BAD-07** | 裸足肉感与表情 | 软嫩足部 + 灵动多变表情 | 只写 `barefoot` / 泛泛表情词，且叠加写实画风与高 `Detailer` | 脚部骨感太强、筋骨突出；面部表情统一偏木 | 裸足显式加 `soft plump smooth anime-like bare feet, rounded toes, no harsh bone or tendon lines`；表情用具体眉眼嘴肌肉动作词，并做 `400` vs `600` 步排查 |
| **CHAR-BAD-08** | 不对称脚踝环（负向留空失效） | 只让左脚踝戴纱环、右脚踝裸 | 已写明 `ONLY around her left lower ankle (her right ankle and calf completely bare with no ring)`，但同句同时出现 `a single matching ...`、两个配饰都叫 `ring`、捆带都叫 `thin dark ribbon` | **两脚踝各补出一圈对称纱环**（右大腿环单侧正确）；**本轮 `NIJISIS` 已 `Bypass`、`si_(wooupp)` 至多 `0.15` 轻档，画风卡可排除嫌疑——纯属训练集双环先验 + 词法问题** | ①**删掉 `matching`**，两个配饰绝不并列成一套；②换不同名词：大腿=`garter`、脚踝=`ankle cuff`，**全句禁用 `ring`**；③加**正向数量锚定** `exactly one ankle cuff in this entire image`；④对侧改写**正向裸肤** `smooth bare cream skin from the knee down`，不要写 `no ring`（否定词照样被当 token 读）；⑤仍不稳就彻底砍掉脚环，只留右大腿环做 A/B。**（`2026-12-12` 按①~④改写后一次成功，零对称，黄金句见 `CHAR-OK-03`；`⑤` 无需启用）** |
| **CHAR-BAD-09** | 尾巴×肢体接触（**不裸足/模式 B 专属陷阱**） | 让尾巴显得紧张，缠住小腿 | `her long fluffy cat tail curling nervously around her right calf` | **角色左踝凭空长出一圈蓬松尾毛**（**位置没画错**：仍落在「左踝」这个先验位置上，只是材质被尾巴顶替），尾巴本体仍在身后 → 多出一条尾巴 + 违规踝饰；同期袜子偏透、脚趾可见，接近裸足观感 | ①模式 B 下尾巴**只写静止位置**：`her long fluffy cat tail resting on the bedsheet behind her hip with only its tip flicking slightly`；②**禁写** `curling around her calf / leg / ankle` 等尾巴缠绕肢体描述；③不裸足时全段**不出现 `ankle` 一词**（出现即召唤环）；④袜子加 `thick, fully opaque white knitted` 防透 |
| **CHAR-BAD-10** | 二郎腿 × 右大腿纱环 | 翘腿姿势顺便展示右大腿环 | 右腿压在左腿上（**右腿在上**） | 环被挤在交叉处，看着像长在另一条腿上，或被裙摆遮掉一半 | **改朝向（首选）**：身体转约 45°，让**右大腿朝向镜头**，交叉点退到侧面，环完整露出。~~换腿在上~~ 方案已否（`2026-12-12`：换腿后交叉点仍压着环，换了还是错）；次选双脚平放坐姿 |
| **CHAR-BAD-11** | 模式 B 袜子颜色 | 要**纯白**泡泡袜 | `white slouchy loose socks with dark purple inner cuffs`（Round 05 / 08 两次失效，含 Daytime 暖光下） | 出图恒为**浅蓝紫半透褶纱袜**，与右大腿纱环完全同材质同色 | **写 `white` 无效**：训练集里模式 B 的袜子本就是浅蓝紫褶纱，属 LoRA 固有设定。只能二选一：①接受原设（浅蓝紫）②换训练集没学过的袜型打断关联：`thick plain white ribbed cotton leg warmers bunched around her lower legs with dark purple cuffs`（避开 `socks` / `chiffon` / `ruffle` 三个词）——**`2026-12-12` 验证成功、已定为模式 B 标准袜型（`CHAR-OK-05`）** |
| **CHAR-BAD-12** | 嫌弃脸写成发怒 | 表达生理性嫌恶 | `brows knitted low` + `eyes narrowed` + `heavy lowered upper eyelid` + `lips pulled down`（Round 09 实测） | 出来是**瞪眼咬牙的恼火脸**，双眉一起下压、眼睛发狠，完全没有「被恶心到」的松散感 | 弃用一切「压眉/眯眼」词组；改用 **皱鼻（`nose crinkled up`）** 作主信号 + **高低眉**（一边扬起、一边平放）+ **上唇上提露上齿** + **上眼睑放松、目光向下俯视**，见 `CHAR-OK-04` v2 |
| **CHAR-BAD-13** | 嫌弃脸写成「露齿」→ 变笑 | 用露上齿表现“恶心” | `baring a glimpse of her upper front teeth` / `her lips lightly parted`（Round 10 实测） | **出图直接变成咧嘴笑**，牙齿全露、嘴张开，像在边笑边生气 | **牙齿一个都不能露**：写 `her lips pressed together into a thin line` / `her mouth closed and held flat`；只留 `one corner hitched up`。**禁写** `baring teeth` / `parted lips` / `gritted` |
| **CHAR-BAD-14** | 背后多出一只手（第三条手臂） | 3/4 背面回头 + 原皮分离式袖套 | 只写姿势与服装，**从不交代双手动作**；且带 `detached off-shoulder wide ruffled bell sleeves`（Round 11 实测） | **腰侧/背后凭空多出一只无归属的手**，像长在背上；分离袖套在背面视角容易被当成独立肢体 | **给每只手指派动作**：`her left hand rests lightly on the metal guardrail, her right hand holds the edge of her skirt beside her hip, both of her arms clearly visible`；补数量锚定 `exactly two arms`；袖套另写 `the detached bell sleeves hang beside her arms` |
| **CHAR-BAD-15** | 配饰被肢体遮挡（蹲姿缺踝环） | 蹲姿里同时展示右大腿环 + 左踝环 | 两腿分开的蹲姿，只靠 `exactly one ankle cuff` 数量锚定（Round 13 实测） | **左踝环直接消失**，只剩大腿一圈，双环设定塌成单环；分开的腿把左踝挡在身后 | ①姿势改为**双腿并拢蹲**，两脚并排 → 左右踝同时可见；②踝环句追加**可见性说明** `clearly visible on her left ankle right beside her bare right ankle`；③机位稍微偏向她的右侧，让右大腿外侧环也进画 |
| **CHAR-BAD-16** | 行走 / 站立时前脚发力姿势别扭 | 走姿里的支撑脚 | `her bare right foot planted forward` + `her soles landing flat`（Round 14 实测，两句互相矛盾） | 前脚被画成**踮脚 + 脚趾折起**，脚背接近垂直、脚掌不落地，像崴脚 | 支撑脚只写**全脚掌落地**：`her bare right foot planted flat with the whole sole, heel and toes all resting on the wet pavement, her toes relaxed and spread naturally`；另一只脚写 `toes trailing just above the puddle`。**凡出现 `planted` 就不要再跟 `soles landing`**，两套重心描述会打架。③**脚背朝向必须显式写**：`the top of her foot angled upward so her instep faces the sky`——只说“落地”模型会画成竖着用脚尖点地、脚背朝前，像崴脚。④最省事的替代：前脚干脆**悬空未落地**（`her front foot still in the air, only her back foot bearing her weight`），彻底绕开发力问题 |
| **CHAR-BAD-17** | 大眼特写时头发黏连成块 | 特写里的发丝质感 | 只写发色与 `fine stray strands`，不描述发丝结构；同时人物权重 `0.90` + `Detailer 0.15` + 强边缘光（Round 17 实测） | 头发变成**整块塑料/融化的光泽块**，发丝互相黏连，像刚洗过没吹干 | ①显式写发丝结构：`fine airy locks, soft silky strands falling individually with clear separation between layers, delicate wispy ends that break apart instead of clumping`；②压高光：`a soft satin sheen rather than glossy plastic highlights`；③参数回撤：人物 `0.85`、`Detailer 0.12`、`light_krea2` 降到 `0.25`。**第二档（仍黏时）**：①`matte hair with almost no specular highlight` + `completely dry, no wetness or grease`；②**用线稿分缕**（2D 的关键）：`each lock outlined with fine dark ink lines so the strands read separately`；③逆向采光：`hair lit from behind so each strand separates and glows, with visible gaps of background between the outer locks`；④参数再降 `light 0.20 / Detailer 0.10 / 人物 0.82`；⑤**最稳的是构图回避**：裁得更紧（眉毛到上唇），头发只留在画面边缘 |
| **CHAR-BAD-18** | 裁切时把大腿环一起删掉 | 为避开脚部问题裁到膝盖，同时精简腿脚段 | 为绕开脚部风险，整段腿脚描述全部删除（Round 18 实测） | **大腿环直接消失**，腿上空空如也；`framed to just above her knees` 明明能看到大腿 | **只删脚、不删环**：裁到膝盖时仍保留 `exactly one ... garter ... only her right mid-thigh on the outer front of her thigh where it is clearly visible, pressing softly into supple plump thigh flesh, while her left thigh is smooth bare creamy skin`，只把鞋袜与脚部描写去掉 |
| **CHAR-BAD-19** | 侧坐裸足双环同侧 & 细腿勒肉弱 | 16:9 侧坐超跑引擎盖露全裸足与深勒肉 | `petite` 默认细腿 + 侧坐双腿前后交错时死磕抽异侧双环（《速 5》`00037/00038/00041` 实测） | 连测 3 张双环均落到前景右腿同侧，且细腿不易出明显深勒肉凹陷 | 句首补 `soft plump fleshy thighs` + 深勒凹陷描写（`pressing deeply inward ... deep visible concave skindentation groove`）；若车/景/脸/脚已达 98 分，直接对双脚踝与右大腿环做一次**局部 Inpaint**收口，不死磕重抽 |

### 🟡 已知残余缺陷（**不列为验收失败项 · 不为此重跑**）
- **腿环偶发对称 / 错位**（`2026-12-12` 定案）：属训练集「裸足双环 ＋ 15 号镜像图」造成的结构性偏置，`GP-OK-01` / `CHAR-OK-03` 只能**降低概率、无法根除**。出图后不重跑；确需规避就换侧面/背面构图，让环退居画面边缘。
- **湿发轻微偏色**、**单帧手指细节**同理。<br>**验收原则：脸 / 发色 / 异瞳 / 姿势 / 光感成立即通过。**

---

## 五、星夜猫娘历次生图实测日志
- **2026-12-11 · Round 01（`my_character_krea2_Gemini_000000600` · 默认作者多 LoRA 叠挂初测）**：
  - **不满意现象**：① 异瞳不显现；② 发色偏浅不够紫；③ 脚骨感太强；④ 表情太统一（疑似 LoRA 过拟合或受强画风锁脸）；⑤ 小腿环对称而非“右大腿环 + 左小腿环”。
  - **下轮验证方案（Round 02）**：先在 ComfyUI 里 `Bypass` 掉 `si_(wooupp)`、`Detailer` 降到 `0.12`、`AURORAL` 压到 `0.65~0.80`；固定 Seed 用大表情+强化异瞳紫发软足互斥双环的新 Prompt 做 A/B 对比（`000000600` 权重 `0.75~0.85` vs `000000400` 权重 `0.85`），确认表情统一是过拟合还是画风/提示词所致。
- **2026-12-12 · Round 02（`000000600` @ `0.75` · `AURORAL 0.65` / `light 0.25` / `masterpieces 0.35` / `Detailer 0.10` / `si_(wooupp) 0.15` / **`NIJISIS` `Bypass`** / 竖屏 `1440×2560` · 卧室夜景床上裸足坐姿）**：
  - **已修复 ✅**：① 深紫发色饱和到位、发尾粉渐变清楚，不再偏浅灰；② 右粉左金异瞳清晰可辨；③ 表情灵动（微眯坏笑 + 脸颊红晕），不再木脸；④ 猫尾自然垂在身侧，无穿模；⑤ 脚趾分节清晰。
  - **仍翻车 ❌**：① **两脚踝各戴一圈对称纱环**（互斥留空句已写入仍失效）；② 右脚背肌腱／血管线偏明显，软糯足感只恢复了七成。
  - **归因**：
    - 发色/异瞳/表情回正 ← `si_(wooupp) 0.40→0.15` + `AURORAL 1.00→0.65` 的直接结果，**证明 Round 01 的木脸与洗色是画风卡叠挂所致，不是 `600` 步过拟合**。
    - 脚环对称 ← 训练集 07/10/11/12/15 号图本为「裸足双环」，且 **15 号原画是「左腿环+右踝环」镜像版**，LoRA 对左右侧绑定混乱；本轮 `NIJISIS` 已 `Bypass`、`si_(wooupp)` 仅 `0.15`，**画风卡已排除嫌疑，纯属训练先验 + 词法问题**。
    - 脚背骨感 ← `Detailer 0.10` 仍偏高 + 训练原图本身带脚背高光，需靠软糯足句加码或 `Detailer` 降到 `0.06~0.08`。
  - **下轮方案（Round 03）**：画风卡已排除，无需再验；脚踝环改写为「不同名词 + 正向数量锚定 + 对侧正向裸肤」；若仍对称，直接删脚踝环只留右大腿环做 A/B；`Detailer` 下探 `0.08 → 0.06`。
  - **待验证假设**：训练集里脚环只出现在裸足图，故 `barefoot` 这个词本身可能就是「召唤脚环」的开关。Round 03 可加一组对照：**不写 `barefoot`**，改写成 `her bare toes resting on the bedsheet` / `her soft soles against the quilt` 这类具体描写，看双环是否消失。
- **2026-12-12 · Round 03（`000000600` @ `0.75` · `AURORAL 0.65` / `light 0.25` / `masterpieces 0.35` / `Detailer 0.10` / `si_(wooupp) 0.15` / `NIJISIS` `Bypass` · 同场景床上裸足坐姿）**：
  - **结果 ✅ 全项通过**：右大腿单环 + 左脚踝单环，**对侧彻底无环**（`exactly one` 数量锚定生效）；深紫渐粉发、粉金异瞳、微眯坏笑、猫尾、软糯脚趾全部保留。
  - **判定**：`CHAR-BAD-08` 的 ①~④ 修正全部有效，已提炼为 **`CHAR-OK-03`**（角色级）与 **`GP-OK-01`**（全局级）。
  - **副产品结论**：压对称补全**不需要动 LoRA 权重**，`0.75` 保持不动即可；主要靠词法。
  - **`barefoot` 开关假设**：Round 03 仍写了 `barefoot`，但双环消失 → **该假设被削弱**（不是 `barefoot` 一词在召唤脚环，而是 `matching`/同名 `ring`/否定句三者在放大）。留作低优先级待验。
- **2026-12-12 · Round 04（模式 B 鞋袜 · 害羞 + M 腿大开 · 横屏 `2560×1440`）**：
  - **通过 ✅**：① M 腿几何生效，膝盖远宽于肩、两脚掌朝镜头；② 害羞表情成立（脸红到耳尖、咬下唇、躲闪又偷看）；③ 模式 B 鞋袜切换成功（泡泡袜 + 厚底发光鞋）；④ 右大腿单环，左侧无环。
  - **翻车 ❌**：① **角色左踝冒出一圈蓬松尾毛**，视觉上就是违规「小腿环」——由 `tail curling nervously around her right calf` 实体化而来；**位置并没有画反**（模型沿用了「左踝有环」的位置先验，只是把材质换成了尾毛），错在「模式 B 根本不该有踝饰」+ 材质被顶替；② 袜子偏透、脚趾可见，接近裸足观感；③ 裙子被掀起、双手落到胯间（提示词写的是「攥外侧裙摆」，模型自行上移）。
  - **归因**：切换模式时**没把「尾巴×肢体接触」这类跨物件描述删掉**；模式 B 里 `ankle` 语义应全面禁用。
  - **下轮（Round 05）**：尾巴改静止句、全段删 `ankle`、袜子加不透明、双手改攥大腿外侧裙摆。已固化为 `CHAR-BAD-09` / `GP-BAD-04`。
- **2026-12-12 · Round 05（模式 B 鞋袜 · 害羞 + M 腿大开 · `2560×1440` · 尾巴静止句 + 全段无 `ankle`）**：
  - **结果 ✅ 结构性全清**：**脚踝干净、无尾毛环、无小腿环**；袜子 `fully opaque` 生效、脚趾不再透出；右大腿单环、左侧无环；M 腿与害羞表情保持。
  - **唯一残留 ❌**：**外层白袜偏淡丁香紫**（内层深紫袜口正常）。判定为夜景紫环境光染色，非角色/LoRA 问题，已记入 `styles/krea2_auroraNostalgia-AURORAL-1.1.md` 的 `ST-OK/ST-BAD`。
  - **结论**：`CHAR-BAD-09` 的「尾巴零接触肢体 + 模式 B 删尽 `ankle`」两条修正完全有效，可作模式 B 标准写法。
- **2026-12-12 · Round 06（白昼逆光·大理石窗厅 · `AURORAL 0.50` / `light_krea2 0.25`）**：
  - **通过 ✅**：光影结构漂亮（窗棂光带、地板叶影、发丝与猫耳逆光透亮、背景金斑）；猫尾质感、异瞳、紫发均在线。
  - **翻车 ❌**：① **擅自换私服**（针织毛衣＋格纹裙），违反「默认原皮」规则，整张作废；② 表情偏冷淡放空，需求是「微微低头微笑」。
  - **下轮**：改回 `star_outfit` 原皮 + 模式 B 鞋袜；表情换「低头微笑」句（待实测）：`her head bowed slightly downward with her chin dipped, a soft gentle closed-mouth smile curving warmly at the corners, her eyes glancing up at the viewer from under her lashes, relaxed brows, a faint rosy blush`。
- **2026-12-12 · Round 07（二郎腿 · 正面平视 · 嫌弃脸 · `2560×1440`）**：
  - **通过 ✅**：原皮完整还原（吊带/喇叭袖/星坠链条/泡泡袜/厚底鞋）；猫尾、紫发、粉金异瞳在线；二郎腿骨架成立；窗厅光影延续 `C-04`。
  - **翻车 ❌**：① **右大腿环被交叉腿挤压错位**，看着像落在下层腿根部；② **嫌弃脸没出来**——只有撇嘴+微皱眉，缺高低眉/大小眼/露上齿的层次。
  - **归因**：① 右腿在上会遮挡并挤压右大腿环，属「姿势 × 配饰」冲突；② `GP-BAD-05` 画幅问题：全身图脸约 150px，五段式表情细节无从落地。
  - **下轮**：**改朝向**——身体转约 45° 让右大腿朝向镜头（换腿方案已否）；机位略抬高；嫌弃脸改**胸像特写**单独验，不混在全身图里。
- **2026-12-12 · Round 08（3/4 朝向 · 二郎腿 · `2560×1440`）**：
  - **通过 ✅**：改朝向有效——右大腿环位置正确、完整可见；原皮、紫发、粉金异瞳、猫耳猫尾全部在线。
  - **翻车 ❌**：① **腿的摆放不自然**：右脚被画到髋部以上悬在半空，交叉关系读不出来，整个人像半躺；② **外层袜子又是浅蓝紫**（白昼暖光下依然偏冷）。
  - **归因**：① `her right foot hanging in the air` 缺**高度参照**，模型把「悬空」理解成「抬高」；转身 + 高机位又放大了失衡感。② 袜色属训练先验（`CHAR-BAD-11`），与光照无关。
  - **下轮**：脚位改**相对参照**——`her right ankle resting just below her left knee` + `both of her feet stay below the level of her hips` + `her torso upright`；袜子改 `plain white ribbed cotton leg warmers`。
  - **后续确认（同日）**：袜型改用 `leg warmers` 方案后用户确认「非常对」→ **白袜问题结案**，模式 B 默认词块已替换（见一节 + `CHAR-OK-05`）；腿位与表情仍待复验。
- **2026-12-12 · Round 09（胸像特写 · 嫌弃脸 v1）**：
  - **通过 ✅**：胸像画幅彻底解决面部像素不足，五官细节、异瞳、猫耳绒毛、发丝高光全部清楚。
  - **翻车 ❌**：**嫌弃被画成发怒**——双眉下压、瞪眼、咬牙，是恼火脸，没有被恶心到的松散感。
  - **归因**：`brows knitted low` / `narrowed` / `heavy lowered upper eyelid` 三个词构成本质是「怒」；而嫌弃的主信号是**皱鼻**，我只写了 `slightly wrinkled`，力道被压眉盖掉。
  - **下轮**：`CHAR-OK-04` v2（皱鼻 + 高低眉 + 上唇上提 + 上眼睑放松 + 俯视）；机位改 **45° 低角度仰拍（腹部高度）+ 微微低头**，用「从上往下看」强化轻蔑。
- **2026-12-12 · Round 10（胸像 · 嫌弃脸 v3 · 嘴角上挑 + 同侧低眉压睑）**：
  - **通过 ✅**：**高低眉与大小眼的左右对应成立**（上挑侧低眉压睑、对侧挑眉睁眼），`GP-OK-02` 绑定句式有效；紫发、粉金异瞳、猫耳绒毛细节到位。
  - **翻车 ❌**：① **嘴角变成咧嘴笑**——牙齿全露、嘴张开，像边笑边生气；② **机位压迫感全无**——画面裁到肩部以上、回到平视，胸部与仰角都没进画框。
  - **归因**：① `baring a glimpse of her upper front teeth` + `lips lightly parted` 直接给出咧嘴动作，牙齿一露就读成笑（`CHAR-BAD-13`）；② `tight bust close-up` 是需求不是描述，景别必须写「腰以上入画」（`GP-BAD-06`）。
  - **下轮**：嘴改**闭合平直、只抬一角、零露齿**；机位三条件写死——腰以上入画 / 镜头与胸齐 / 明显向上仰。
- **2026-12-12 · Round 11（3/4 背面回头 · 站姿全身 · 天台黄昏 · `1152×1728`）**：
  - **通过 ✅**：**站姿全身比例成立**（腿部长度、重心、鞋子完整入画）；3/4 回头角度准确、粉金异瞳可读；**猫尾从裙摆下方干净探出、无穿模**；模式 B 白袜（`leg warmers`）颜色与质感正确；黄昏层次（地平线橙红 + 上层靛紫 + 城市灯火）漂亮。
  - **翻车 ❌**：**背后多出一条手臂、腰侧多出一只无归属的手**。
  - **归因**：原皮 `detached off-shoulder wide ruffled bell sleeves` 在背面视角被当成独立肢体；且全段**从未交代双手动作**，模型有空位可填。
  - **修正**：给两只手各自指派动作 + `exactly two arms` 数量锚定，已记 `CHAR-BAD-14` / `GP-BAD-07`。其余不动，这张稍改手部即可重出。
- **2026-12-12 · Round 11 复跑（同构图 + 手部指派）**：
  - **结果 ✅ 全项通过**：多余手臂消失、两只手各归其位、分离袖套正常；站姿比例、3/4 回头角度、猫尾出裙、白袜、黄昏冷暖层次全部成立。
  - **结论**：「**3/4 背面回头 + 站姿全身 + 户外黄昏**」类型确立，可作固定模式复用；`CHAR-BAD-14` 结案 → `CHAR-OK-06`。
- **2026-12-12 · Round 12（雨夜霓虹巷 · 蹲姿 · 透明伞 → 淋雨托腮 · 湿身）**：
  - **结果 ✅ 通过**：蹲姿重心稳定、裙摆自然盖住膝间；霓虹青品双色光 + 湿地反射成立；**湿身质感达标**（发丝贴颊、皮肤水珠、衣服贴身暗沉）；手部零多余肢体。
  - **结论**：`CHAR-OK-07`（湿身雨滴句）确立；「**蹲姿 + 道具/动作手锚**」序列可复用，道具既是叙事也顺手解决手部数量问题。
- **2026-12-12 · Round 13（雨夜 · 裸足触发词归位 · 分腿蹲姿）**：
  - **通过 ✅**：`barefoot` 触发词归位后确实生效——双脚干净裸足、无鞋袜；湿身质感、托腮歪头、霓虹光全部保持。
  - **翻车 ❌**：① **姿势别扭**（两腿分开蹲、重心别扭）；② **左踝环消失**，双环塌成单环。
  - **归因**：分腿蹲把左脚踝挡在身后，配饰"存在"但"不可见"→ 数量锚定只管有无、不管能不能看见（`CHAR-BAD-15`）。
  - **下轮**：**双腿并拢蹲**，两脚并排，踝环句补可见性说明；机位略偏她右侧。
- **2026-12-12 · Round 14（C-05 雨中漫步 · 裸足）**：
  - **通过 ✅**：`C-05` 套餐一次成型——霓虹湿地反射、雨丝、湿身、猫尾、双环全部到位；走姿方向感成立。
  - **翻车 ❌**：**前脚（支撑脚）发力姿势别扭**——踮脚、脚趾折起、脚掌离地，像崴脚。
  - **归因**：同段里同时写了 `planted forward` 与 `soles landing flat`，两套重心描述冲突，模型各取一半（`CHAR-BAD-16`）。
  - **下轮**：支撑脚统一成「全脚掌落地 + 脚趾放松」，删除 `soles landing` 类重复描述。
- **2026-12-12 · Round 15（同场景复跑 · 支撑脚改全脚掌）**：
  - **通过 ✅**：整体构图、湿身、霓虹、双环、走姿方向均保持；前后脚关系比上一张清楚。
  - **翻车 ❌**：**前脚脚背朝向不对**——脚接近竖直地用脚尖点地、脚背朝前，像崴脚。
  - **归因**：只写了「落地 / 承重」，**没有规定脚背朝向**；模型默认把前脚做成踢直状。现实触地是五趾摊平、脚背朝上、脚踝自然屈曲。
  - **下轮**：显式加 `the top of her foot angled upward so her instep faces the sky`；或改用**前脚悬空、后脚单独承重**，彻底回避该问题。
- **2026-12-12 · Round 16（雨夜街道 · 站立打伞 · 原设定鞋袜）**：
  - **结果 ✅ 全项通过（用户评为「非常完美」）**：双脚平放站立、透明伞通光、雨丝与霓虹反射、湿身水滴、白袜厚底鞋、单侧大腿环全部成立。
  - **额外收获**：站姿下**大腿勒肉感自然出现**——`pressing softly into supple plump thigh flesh with gentle skindentation` 简版就够（`CHAR-OK-01` 转已验证）。
  - **结论**：`C-05` 姿势池补齐 **蹲 / 走 / 站打伞** 三种；站立构图同时规避了前脚承重问题（双足平均受力）。
- **2026-12-12 · Round 17（大眼特写 · 异瞳精修）**：
  - **通过 ✅**：**异瞳精修成功**——右粉左金分明、虹膜有层次与亮斑、上下睫毛分写、泪膜高光到位；「大眼特写」这个方向验证可行。
  - **翻车 ❌**：**头发黏连成块**，塑料光泽、发丝互相融在一起，像没吹干的湿发。
  - **归因**：特写里头发占画面约三分之一，prompt 只描述了发色与几缕碎发、**没写发丝结构**；再叠人物 `0.90` + `Detailer 0.15` + 强边缘光，高光连成片（`CHAR-BAD-17`）。
  - **下轮**：补 `fine airy locks ... clear separation between layers ... wispy ends`；压光泽为 `soft satin sheen`；人物降 `0.85`、`Detailer 0.12`、`light_krea2` 降 `0.25`。
- **2026-12-12 · Round 18（转身裙摆旋开 · 逆光光斑 · 裁到膝上）**：
  - **通过 ✅**：**动态感成立**——裙摆撑开、头发甩成弧、猫尾带方向；张嘴笑的活泼表情到位；逆光光晕与镜面光斑漂亮；手脚没崩。
  - **翻车 ❌**：**大腿环消失**——因为我在裁切时把整段腿脚描述删了（`CHAR-BAD-18`）。
  - **规则**：裁到膝上时**只删鞋袜与脚，不删大腿环**；配饰清单必须和裁切范围一起核对。
- **2026-12-12 晚 · C-06 2.5D 电影 CG 系列实测（`1920×1080` · `starcatgirl 0.85` / `AURORAL 0.55~0.65` / `si_(wooupp) 0.10~0.12` / `light 0.22` / `masterpieces 0.35` / `Detailer 0.08` / `NIJISIS Bypass`）**：
  - **《银翼杀手 2049》霓虹雨夜近景**：`si_(wooupp) 0.20` + 瞳孔霓虹反光 + 粉红光直照脸导致异瞳不分明 → 修正为 `starcatgirl 0.85`、`si_(wooupp) 0.12`、脸部中性柔光、删瞳孔霓虹反光（`GP-OK-04`）。
  - **《艾尔登法环》悬崖侧坐膝上（`00010_` → `00013_`）**：`00010_` 因 `fine airy locks/wispy ends` 叠 `windswept` 炸毛；`00013_` 改顺滑大发束后**构图/人设毕业级**，仅树受 `AURORAL` 冷调偏银白，已定稿浓金熔金树修正版（`AURORAL` 降 `0.50~0.55`）。
  - **《星际穿越》太空站圆窗黑洞（`00021_`~`00027_`）**：去 `molten-gold/fiery` 治愈油腻火云（`GP-OK-06`）；3 Seed 证伪前景玻璃倒影；放弃强露双异瞳改**水平机位纯侧脸贴窗**后 `00027_` 成片可用（眼部可 `FaceDetailer denoise 0.25` 精修）。
  - **《速 3：东京漂移》霓虹车库（`00030_`）**：暴露杂车分裂、日文霓虹乱码、车灯喷白烟 3 坑 → 沉淀 `GP-OK-07` / `GP-BAD-11`。
  - **《速 5》里约日落珍珠白敞篷 SVJ 裸足（`00037_`/`00038_`/`00041_`）**：**车/景/脸/发/足 98 分**；侧坐姿连测 3 张双环同侧且 `petite` 细腿勒肉偏弱 → 沉淀 `CHAR-BAD-19`，待新 Seed 验收或对 `00041_` 局部 Inpaint 收口。
