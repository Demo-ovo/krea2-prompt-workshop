# Krea 2 多 LoRA 全局记忆总枢 & 叠挂协同矩阵

> **架构说明**：本目录采用**「总枢 + 单 LoRA 独立分支」**架构管理所有人物、画风、光影与画质 LoRA 的实战调参与提示词经验。
> - **写提示词 / 配参数前**：先扫本总表确认【叠挂组合配方与冲突矩阵】，再按本次启用的具体人物与画风，对应读取 `characters/` 和 `styles/` 下的独立分支文件。
> - **生图反馈后**：属于某个具体 LoRA 的脾气、权重临界点或专属词法，写入该 LoRA 的独立分支；属于多个 LoRA 混搭产生的化学反应或全局 `Qwen3-VL` 语法经验，写入本总表。
>
> **🔁 左右口径（全库统一，勿混）**：一律以**角色自身视角**为准——`her right` ＝角色右侧＝画面左侧，`her left` ＝角色左侧＝画面右侧。prompt 里的 right/left、红黑榜里的「左/右脚踝」、验收时的位置核对，全部按此口径；**不要用画面左右来描述**。

---

## 一、全库 LoRA 分支注册总表（Active Registry）

### 1. 人物 LoRA 分支（`characters/`）
| 角色代号 | 模型文件名 | 核心触发词 / 子触发词 | 独立分支档案 | 当前推荐权重区间 |
| :--- | :--- | :--- | :--- | :---: |
| **星夜猫娘** | `my_character_krea2_v1` (`200/400/600/800` 步) | `starcatgirl` / `star_outfit` | [starcatgirl_星夜猫娘.md](./characters/starcatgirl_星夜猫娘.md) | `0.75 ~ 0.85` |
| *(新增角色模板)* | *(练新角色时复制此模板)* | — | [_新人物LoRA分支模板.md](./characters/_新人物LoRA分支模板.md) | — |

### 2. 光影 / 画风 / 画质 LoRA 分支（`styles/`）
| 槽位定位 | 模型文件名 | 作者默认权重 | 二次元人物叠挂推荐初值 | 独立分支档案 |
| :--- | :--- | :---: | :---: | :--- |
| **核心氛围光影** | `krea2_auroraNostalgia-AURORAL-1.1.safetensors` | `1.00` | `0.60 ~ 1.00` *(视昼夜氛围)* | [krea2_auroraNostalgia-AURORAL-1.1.md](./styles/krea2_auroraNostalgia-AURORAL-1.1.md) |
| **辅助轮廓打光** | `light_krea2_loraholic.safetensors` | `0.25` | `0.20 ~ 0.25` | [light_krea2_loraholic.md](./styles/light_krea2_loraholic.md) |
| **画风 1（插画/半写实）** | `NIJISIS_krea2_V_2.safetensors` | `0.45` | `0.00 (Bypass) ~ 0.25` ⚠️ | [NIJISIS_krea2_V_2.md](./styles/NIJISIS_krea2_V_2.md) |
| **画风 2（美术质感）** | `si_(wooupp)_000001000.safetensors` | `0.40` | `0.00 (Bypass) ~ 0.25` ⚠️ | [si_wooupp_000001000.md](./styles/si_wooupp_000001000.md) |
| **通用构图与画质** | `krea2-masterpieces-v51.safetensors` | `0.40` | `0.30 ~ 0.40` | [krea2-masterpieces-v51.md](./styles/krea2-masterpieces-v51.md) |
| **纹理与细节锐化** | `Detailer-KREA2.safetensors` | `0.20` | `0.10 ~ 0.15` | [Detailer-KREA2.md](./styles/Detailer-KREA2.md) |
| **2.5D 写实光影体积 1** | `Famegrid-Standard-Krea-2.safetensors` | `0.70` | `0.00 (Bypass) ~ 0.35` *(2.5D 试权)* | [Famegrid-Standard-Krea-2.md](./styles/Famegrid-Standard-Krea-2.md) |
| **2.5D 美颜肤质写实 2** | `nicegirls_krea2.safetensors` | `0.60` | `0.00 (Bypass) ~ 0.35` *(2.5D 试权)* | [nicegirls_krea2.md](./styles/nicegirls_krea2.md) |
| *(新增画风模板)* | *(下新画风/光影卡时复制此模板)* | — | — | [_新画风或功能LoRA分支模板.md](./styles/_新画风或功能LoRA分支模板.md) |

---

## 二、多 LoRA 叠挂协同与冲突矩阵（Multi-LoRA Stacking Rules）

### 🔴 全局叠挂避雷铁律
1. **总权重过载预警（脏画面 / 油腻过曝）**：
   - 当同时挂载 5~7 个 LoRA 时，若所有辅助画风/画质 LoRA 权重总和超过 **`2.30`**，且人物 LoRA 又高于 `0.90`，画面高光与暗部极易结块过曝。加某一个新画风 LoRA 时，必须相应调低或 `Bypass` 同生态位的旧画风 LoRA。
2. **「人物五官」vs「画风 LoRA」抢夺权重规则**：
   - `NIJISIS` 与 `si_(wooupp)` 属于强画风干预卡。挂**二次元角色 LoRA**（如 `starcatgirl`）时，若这两张卡按作者默认 `0.45 + 0.40` 全开，会把二次元五官、呆毛和异瞳往写实/厚涂脸拉偏；测新二次元人物时，优先 **`Bypass` 双画风卡** 或将其单卡压在 `0.15 ~ 0.25` 以内，只靠 `AURORAL 1.1` + `light_krea2` 提拉 2.5D 光影。
3. **「极光夜景光影」vs「明亮白昼室内」冲突**：
   - `AURORAL 1.1` 开 `1.00` 自带强烈的黄昏/夜空极光青紫撞色与逆光氛围；若想画**清爽阳光客厅、明亮教室或干净白棚图**，需将 `AURORAL 1.1` 降至 `0.35 ~ 0.55`（或临时 `Bypass`），否则晴天室内也会泛出浓重夜色青紫雾气。
4. **`KreaNoct_V4_int8_convrot` 底模全局采样铁律**：
   - 保持 `CFG = 1.0`、反向提示词留空、`euler + simple`、`10 ~ 14` 步；**严禁使用 `(word:1.4)` 括号加权语法**，一律靠精准自然语言调整元素占比。
5. **默认沿用原设定（未要求换装就不换）** 🔴：
   - 用户没有明确说「换私服 / 换衣服 / 泳装 / 新设计」时，一律按角色**原设定服装**写词；`starcatgirl` 即 `star_outfit` 星夜原皮。
   - **禁止自作主张配一套「更协调的私服」**。`2026-12-12` 曾因擅自换成针织毛衣＋格纹裙导致整张图作废——服装不在需求内时，改动就是纯损失。
   - 场景、姿势、光影、表情可以自由设计；**服装属默认锁定项**。
6. **已知残余缺陷的容忍线（别反复重跑）** 🟡：
   - 腿环**偶发对称 / 错位**来自训练集「裸足双环 ＋ 15 号镜像图」的结构性偏置，`GP-OK-01` 只能降低概率、**无法根除**。
   - `2026-12-12` 定：**不列为验收失败项**，出图后不为此重跑；确需保证时改用**侧面 / 背面构图**，让环退居画面边缘、不成为视觉焦点。
   - 同类容忍项：湿发偶有偏色、单帧手指细节。<br>**原则：主体验（脸 / 发色 / 异瞳 / 姿势 / 光感）成立即通过。**

### 🟢 已验证/待验证的多 LoRA 场景套餐配方

| 套餐代号 | 适用场景 | 人物 LoRA | `AURORAL` | `light` | `masterpieces` | `Detailer` | `NIJISIS` | `si_wooupp` | 实战状态与备注 |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **C-01** | **2.5D 极光夜空/黄昏大片（Round 02 保紫发异瞳柔足版）** | `0.75 ~ 0.80` | `0.65 ~ 0.75` | `0.20 ~ 0.25` | `0.35` | `0.10 ~ 0.12` | `Bypass` | `Bypass` | Round 01 后修正主力基线（`AURORAL=1.00`+`si_wooupp=0.40`+`Detailer=0.20` 易洗浅紫发、冲淡异瞳并加重脚部骨感，现降权保脸柔足） |
| **C-02** | **明亮室内私服 / 裸足日常光影版** | `0.75 ~ 0.80` | `0.35 ~ 0.50` | `0.20 ~ 0.25` | `0.35` | `0.10 ~ 0.12` | `Bypass` | `Bypass` | 降低极光夜色干扰，保持肤色冷白清透与自然日光 |
| **C-03** | **作者原版全开厚涂风（偏写实/半厚涂实验）** | `0.90` | `1.00` | `0.25` | `0.40` | `0.20` | `0.45` | `0.40` | 仅在想刻意测试画风强转写实/韩系厚涂时使用 |
| **C-05** | **雨夜街头 / 户外裸足湿身（2D 主攻期主力）** | `0.80` | `0.70` | `0.30` | `0.35` | `0.12` | `Bypass` | `Bypass` | `2026-12-12` 蹲姿 / 站姿回眸 / 雨中漫步三张连测通过。**固定词块**：`barefoot` ×2（腿脚段开头 + 环句前）＋ `CHAR-OK-03` 环句 ＋ `CHAR-OK-07` 湿身水滴句 ＋ 手部指派。画布 `1152×1728`，脚背出筋骨线时 `Detailer` 降 `0.10`。**姿势池已验**：蹲（并腿/托腮）／走（雨中漫步，前脚建议悬空）／站（双手各有着落＋透明伞） |
| **C-06** | **16:9 2.5D 电影 CG 近景防油发档（当前新主力）** | **`0.85`** | `0.55 ~ 0.65` *(暖金/白车降 `0.50~0.55`)* | **`0.22`** | `0.35` | **`0.08`** | `Bypass` | **`0.10 ~ 0.12`** *(油发/骨足即 `Bypass`)* | `2026-12-12` 电影 CG 路线定案（`1920×1080`，测 Seed 可 `1600×900`）：人物提 `0.85` 锁 2D 脸与粉金异瞳，`light` 撤 `0.22` + `Detailer` 压 `0.08` 治油发与骨感裸足，`si_(wooupp)` 严格 `<=0.12`（`>=0.20` 洗异瞳） |

### 🔧 多肢体排查权重优先级（`2026-12-12` 定案）
单张偶发直接换 Seed；若连续多个 Seed 出现多手多腿，按以下顺序降权排查：
1. 优先下调辅助氛围/画质卡降总权重冲突：**`AURORAL 1.1`（`0.55~0.60`）**、**`masterpieces`（`0.20~0.25`）**；
2. 其次微降人物卡：**`starcatgirl`（`0.70~0.75`）**，减少原皮分离大袖套附近多长手；
3. 保持 **`Detailer` 在 `0.08~0.10`**；若开启了 `NIJISIS` / `si_(wooupp)` 则最优先降权或 `Bypass`；
4. 若同一位置反复多肢体，优先按 `CHAR-OK-06` 在提示词中把每只手与每条腿落点写死。

---

## 三、全局通用提示词红黑榜（跨人物通用 · `Qwen3-VL` + `KreaNoct_V4`）

### 🌟 全局实测满意的通用句式（构图 / 镜头 / 通用光影）
| 编号 | 类别 | 中文意图 | 实测好使的英文表达 | 备注 |
| :-: | :--- | :--- | :--- | :--- |
| **GP-OK-01** | 不对称配饰·**正向数量锚定** | 让单侧配饰绝不长出对侧 | `exactly one pale blue-violet [...] ruffle garter [...] wraps only her right mid-thigh [...], while her left thigh is smooth bare creamy skin. [...] exactly one soft ruffle cuff [...] on her left ankle, while her right ankle and calf are smooth bare creamy skin all the way down. There is only one ankle cuff in this entire image.` | **`2026-12-12` 实测命中**：在最易对称的 `starcatgirl`「裸足双环」先验上一次成功；`matching` / 同名 `ring` / 否定句 `no ring` 三坑全避（详见 `GP-BAD-03`）。与人物、画风无关，跨角色通用 |
| **GP-OK-02** | 非对称表情·**左右绑定句** | 让高低眉/大小眼与嘴角朝向**互相对应**，而不是各画各的 | `her right mouth corner pulled up in a lopsided sneer [...] and on that same side her right eyebrow is pulled low while her right upper eyelid presses down slightly [...] on the opposite side her left eyebrow arches high and her left eye stays wider` | *待实测*。核心句式 `on that same side ... ; on the opposite side ...`——**左右对应必须在同一句里绑定**，分句写会被模型随机分配。适用于嫌弃、坏笑、单侧挑眉等所有非对称表情 |
| **GP-OK-03** | **2D 脸 + 2.5D 身体/环境分区法** | 兼顾二次元精致脸与 3A 电影 CG 体积质感 | 面部写 `clean 2D anime facial features, crisp delicate anime linework, smooth soft anime skin`（禁 `subsurface skin shading`/`lifelike`）；身体服装环境写 `rich 2.5D painterly volumetric shading` | `2026-12-12` `C-06` 实测成立；极致分离可在底图后接 `FaceDetailer`（关 `si_(wooupp)`、留人物 `0.85`、`denoise 0.25~0.35`） |
| **GP-OK-04** | **强环境光防洗瞳法则** | 霓虹/日落/黄金树强光下保住异瞳高对比 | 强彩色光**只打背景与外轮廓逆光（`rim lighting`）**；脸部写 `clean soft neutral light` 或 `soft moody cool shadows`；瞳孔只留纯净底色 + `crisp white catchlights` | `2026-12-12` 《银翼杀手 2049》《艾尔登法环》《速 5》多轮实测成立 |
| **GP-OK-05** | **2.5D 顺滑防油发词块** | 近景彻底防打油结块与杂乱炸丝 | `styled in calm neat smooth large waves draped tidily over her shoulders and smoothly down her back, clean cohesive hair locks with tidy contours, minimal stray strands, and a soft matte-satin hair texture`，逆光限定 `along only the smooth outer silhouette of her hair` | `2026-12-12` `00013_`/`00027_`/`00041_` 毕业级实测，近景优先替代 `CHAR-BAD-17` 碎发词 |
| **GP-OK-06** | **丝滑黑洞吸积盘** | 太空巨物去油腻火云感 | `razor-clean pure pitch-black spherical void encircled by silky, smooth, ethereal laminar bands of luminous pale-gold and warm amber-cream light, with thin razor-sharp concentric gravitational lensing photon arcs` | `2026-12-12` 《星际穿越》`00022_`/`00027_` 实测治愈油腻火云 |
| **GP-OK-07** | **单车极简车库净化** | 防杂车、主角车分裂与乱码灯牌 | `There is only one single sports car/supercar in this entire image` + 删除文字霓虹招牌改用纯建筑灯带与湿地面倒影 | `2026-12-12` 《速 3》《速 5》实测有效 |
| **GP-OK-08** | **16:9 横屏全裸足大脸 & 贴窗看巨物几何** | 横屏兼顾大脸+裸足 / 贴窗巨物不穿帮 | 横屏全裸足用**横向斜倚/侧坐引擎盖**替代直立全身；贴窗看巨物用**水平机位纯侧脸贴窗**（要双异瞳则改自然回眸，不强求二者兼得） | `2026-12-12` 《星际穿越 `00027_`》与《速 5 `00041_`》定案 |

### ❌ 全局实测翻车的通用黑名单（跨人物禁写）
| 编号 | 类别 | 想表达的意图 | ❌ 翻车写法 | 💥 翻车现象 | ✅ 正确替代写法 |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **GP-BAD-01** | 权重语法 | 强调某个元素 | `(heterochromia:1.4)`, `(barefoot:1.3)` | `CFG=1.0` 下括号不仅不加权，反而干扰 Qwen3-VL 句子连贯性导致局部崩坏 | 去掉所有括号数字，直接用更具体的形容词与空间位置描写该元素 |
| **GP-BAD-02** | 不对称配饰 | 仅单侧佩戴腿环/脚环 | 只写 `on her right thigh ... on her left ankle` 而不写对侧留空 | 扩散模型受左右对称偏置影响，极易自动在两侧小腿或大腿对称补出双环 | 必须加**对侧互斥留空声明**：`ONLY on her right thigh (her left thigh completely bare with no garter), and ONLY on her left ankle (her right ankle completely bare)` |
| **GP-BAD-03** | 不对称配饰（**加了互斥留空仍失效**） | 以为写了 `(her right ankle ... with no ring)` 就万事大吉 | 互斥留空句里同时出现 `a single matching ...`、两个配饰同名 `ring`、同一句并列描述 | **照样两脚踝各一圈**：`CFG=1.0` 下否定词仍被当 token 读取；`matching`/同名名词把两件配饰绑成「一套」，模型顺手补全成对称对 | ①互斥句不要附带 `matching` / `same` / 「配套」语义；②两件配饰用**不同名词**（`garter` vs `ankle cuff`）与不同捆带色；③改用**正向数量锚定**：`exactly one ankle cuff in this entire image`；④对侧写成 `smooth bare cream skin from the knee down`（正向裸肤 > 否定）；⑤若训练集本身就是「裸足双环」，直接把脚环从 prompt 里删掉做 A/B，别硬压 |
| **GP-BAD-04** | 尾巴 / 长发「缠绕肢体」 | 表达紧张、亲昵或造型感 | `her fluffy cat tail curling nervously around her right calf` | 尾巴被**实体化成脚踝/小腿上的一圈毛环**，本体仍留在身后 → 凭空多出一条尾巴，并在不需要踝饰的模式里生成「小腿环」 | 尾巴只写**静止位置 + 轻微动作**：`tail resting on the bedsheet behind her hip, only its tip flicking slightly`；绝不写尾巴缠绕腿/手臂；不要踝饰的构图里，`ankle` 一词整段不要出现 |
| **GP-BAD-05** | 画幅 × 微表情密度 | 在全身横构图里要「精确的嫌弃脸」 | 在 `2560×1440` 全身图里写五段式面部肌肉描写 | 脸只占画面 **6~8%（约 150px）**，高低眉/大小眼/上齿全糊，出来是一张平脸 | 微表情必须配**胸像/近景**（`1152×1152`、`1024×1280` 或半身构图）；全身图只用来验姿势/服装/光影/腿脚。**一图只验一个变量** |
| **GP-BAD-06** | 机位词写空 | 想要低机位仰拍的压迫感 | 只写 `tight bust close-up` + `camera at the height of her belly` | 模型把**景别裁成肩部以上、机位拉回平视**，压迫感全无；`low angle` 单独出现几乎无效 | 三个条件必须同时写死：①**入画范围**（`framing her from the waist up`）②**镜头高度**（`the camera sits level with her chest`）③**仰角方向**（`tilted upward so she looms over the lens`）。景别词不能只给 `close-up` |
| **GP-BAD-07** | 手/臂数量失控（第三只手） | 背面、大动作、或穿分离式袖套的构图 | 只描述服装与姿势，**从不交代双手在做什么** | 画面里多出一只无归属的手或半条手臂，常出现在背后/腰侧；分离袖套会被当成独立肢体 | **给每只手指派具体动作** + 数量锚定：`her left hand rests on the rail, her right hand holds her skirt beside her hip, both of her arms clearly visible, exactly two arms`；分离袖套另写 `the detached sleeves hang beside her arms` |
| **GP-BAD-08** | 2.5D 近景碎发叠加风吹 | 想要灵动飘逸发丝 | 将 `fine airy locks / wispy ends` 与 `windswept / windblown` 叠用 | 必炸成杂乱碎毛，并诱发头发打油结块 | 改用 `GP-OK-05` 顺滑大波浪 + `clean cohesive hair locks with tidy contours, minimal stray strands` |
| **GP-BAD-09** | 强彩色主光直照面部 / 瞳孔彩色反光 | 霓虹或日落氛围里强调瞳孔反光 | 瞳孔写彩色霓虹反光，或让粉红/橙红强光直照面部 | 把暖金左瞳或玫瑰粉右瞳染偏同化，异瞳不分明 | 强色光仅作背景与 `rim lighting`，面部用 `clean soft neutral light` 或 `soft moody cool shadows`，瞳孔只留 `crisp white catchlights`（`GP-OK-04`） |
| **GP-BAD-10** | 太空黑洞吸积盘油腻化 | 写黑洞金色吸积盘 | 使用 `molten-gold` / `fiery` 形容吸积盘 | 渲染成油腻粘稠的熔岩火云，失真且塑料感重 | 改用 `GP-OK-06`（`silky, smooth, ethereal laminar bands of luminous pale-gold and warm amber-cream light`） |
| **GP-BAD-11** | 车库/街头乱码与车灯喷白烟 | 营造东京漂移霓虹车库与烟雾 | 写 `Japanese neon signs` 或 `headlights cutting beams through tire smoke` | 招牌必出 AI 鬼画符乱码；车灯像排气管一样喷出生硬白烟 | 删文字霓虹招牌改纯建筑灯带与湿地面倒影；不写车灯穿烟雾；锁单车 `There is only one single supercar in this entire image` |

---

## 四、跨 LoRA 联合调试总日志
*(每次涉及「人物 + 多个画风/光影 LoRA」配比联动调整的记录，汇总于此；单一 LoRA 的细节同步记入各自子分支)*
- **2026-12-11 · Round 01（`starcatgirl` `600`步 + 作者默认多LoRA槽位初测）**：
  - **反馈问题**：异瞳不显现、发色偏浅不够紫、脚部骨感太强、表情偏统一、单侧腿环/脚环出现对称。
  - **归因与下轮调整**：作者默认工作流中 `si_(wooupp)=0.40` + `AURORAL=1.00` + `Detailer=0.20` 对二次元发色/瞳色饱和度与柔和肉感干预过强；下轮（Round 02）切至 **`C-01/C-02` 保脸基线**：`Bypass` 掉 `si_(wooupp)`、`Detailer` 降至 `0.10~0.15`、显式加强深紫发色+左右异瞳+软嫩脚部+互斥单侧腿环描述，并对比 `000000400` vs `000000600` 排查表情是否过拟合。
- **2026-12-12 · Round 02（`starcatgirl` `600` @ `0.75` + `AURORAL 0.65` / `light 0.25` / `masterpieces 0.35` / `Detailer 0.10` / `si_(wooupp) 0.15` / **`NIJISIS` `Bypass`**）**：
  - **结果**：发色、异瞳、表情、猫尾全部回正（`C-01` 的降权方向验证成功）；**唯一残留是两脚踝对称纱环**，右脚背肌腱仍偏重。
  - **关键结论 1**：`si_(wooupp)` 从 `0.40` 降到 `0.15` 就足以救回紫发与异瞳 —— 不必完全 `Bypass`，可作为「轻肤质档」保留；`NIJISIS` 保持 `Bypass` 时五官还原度最好。
  - **关键结论 2（重要）**：在**画风卡完全退场**（`NIJISIS` Bypass、`si_wooupp` 最多 0.15）的干净条件下，双环照样出现 → 说明这是 `KreaNoct_V4` + 角色 LoRA 的**结构性训练先验**（07/10/11/12/15 号原图本就是「裸足双环」，15 号还是「左腿环+右踝环」镜像版，左右绑定自相矛盾），**否定句压不住**，只能靠数量锚定 / 换名词 / 删件解决。
  - **Round 03 必做**：脚环改用「不同名词 + 正向数量锚定 + 对侧正向裸肤」（见 `GP-BAD-03`）；仍对称则直接删脚环只留右大腿环做 A/B。`Detailer` 试 `0.08 → 0.06` 压脚背肌腱。
- **2026-12-12 · Round 03（`starcatgirl` `600` @ `0.75` · 同套 C-01 参数 · `NIJISIS` Bypass · `Detailer 0.10`）**：
  - **结果：不对称配饰一次修复，零对称**。右大腿单环 + 左脚踝单环，右脚踝与左大腿均为光洁裸肤；发色/异瞳/表情/软糯裸足同步保持良好。
  - **可复用结论**：`CFG=1.0` 下压制「对称补全」的正确手段不是否定句，而是 **①拆名词 ②正向数量锚定 ③对侧写成裸肤描述**，已固化进 `GP-OK-01` / `GP-BAD-03`。
  - **副产品**：训练集双环先验虽然极强，但**不需要动 LoRA 权重**（全程 `0.75` 未改）即可压住。
- **2026-12-12 · Round 04（模式 B 鞋袜 · 害羞 + M 腿大开 · `2560×1440` 横屏）**：
  - **结论**：M 腿几何句与害羞表情句均一次生效；**但鞋袜模式下出现「左脚踝毛环」**——由尾巴缠绕句实体化，属跨物件描述串味，非配饰问题。
  - **规则沉淀**：`GP-BAD-04`。凡「尾巴/长发缠绕肢体」的写法都会生成额外环状物；且模式切换时必须同步清理上一模式的 `ankle` 语义。
- **2026-12-12 · Round 05（模式 B · 害羞 + M 腿大开 · `AURORAL 0.65`）**：
  - **结果**：`CHAR-BAD-09` / `GP-BAD-04` 的修正**完全生效**——脚踝零配饰、无尾毛环、袜子不透。整组只剩色彩问题。
  - **新结论**：**白色织物在夜景紫光下会被染色**（白袜变淡丁香紫，深紫袜口正常）。这是环境光的物理行为，不是 LoRA 抢色相。解法顺序：①词法写死 `pure white` + 暖灯照到白布；②`AURORAL` `0.65 → 0.55`；③换深色衣物绕开。已记入 AURORAL 分支。
- **2026-12-12 · Round 06（白昼逆光光斑场景 · 大理石窗厅 · `AURORAL 0.50` + `light_krea2 0.25`）**：
  - **光影展示成功 ✅**：窗棂斜切光带、地板大片叶影、暖金逆光、背景铜灯化成金斑、空气微尘全部到位 —— 白昼档 `0.50/0.25` 的分工（AURORAL 管冷暖与空气感、light 管轮廓与发丝）验证成立，可作 **`C-04` 白昼逆光光斑套餐** 的候选基线。
  - **翻车 ❌**：**服装被我方擅自换成针织毛衣＋格纹裙**（用户并未要求换装），属无效产出，整张作废重出。
  - **规则沉淀**：新增铁律 5「默认沿用原设定，未要求换装就不换」，已同步写入角色分支。

---

## 五、阶段路线（Roadmap）

- **当前阶段（`2026-12-12` 晚起）：已由 2D 主攻期（`C-05`）切入「2.5D 沉浸式电影 / 3A 游戏 CG · 16:9 特写与近景路线（`C-06`）」**。
  - 现行主力基线为 **`C-06`**（`starcatgirl 0.85` / `AURORAL 0.55~0.65` / `si_(wooupp) 0.10~0.12` / `light 0.22` / `masterpieces 0.35` / `Detailer 0.08` / `NIJISIS Bypass` / `1920×1080`），实现「2D 精致通透脸 + 2.5D 电影 CG 身体/服装/环境」分区渲染。
  - 若需进一步测试新接入的 `Famegrid-Standard-Krea-2`（槽位 `#17`）与 `nicegirls_krea2`（槽位 `#18`），继续保持 `NIJISIS`/`si_(wooupp)` `Bypass`，按 `0.20 → 0.35 → 0.50` 固定同 Seed 阶梯对比。
- **为什么之前 `C-05` 偏 2D（保留作 2D 参考）**：
  - `si_(wooupp)` 与 `NIJISIS` 全程 `Bypass`；
  - `AURORAL` 白昼只给 `0.50`；
  - 没有任何厚涂/半写实画风卡介入 → 画面干净通透，但皮肤缺笔触层次、体积感偏平。
- **等新 LoRA 到位后主攻 2.5D**：
  - 基线先用 `AURORAL 0.65 ~ 0.80` 把光影拉出立体；
  - 新卡按 `0.20 → 0.35 → 0.50` 阶梯试权，**每档固定同 Seed** 对比三件事：脸型是否被拉偏、粉金异瞳是否被洗、深紫发是否偏浅；
  - `si_(wooupp)` 若回场，单卡 `0.15 ~ 0.25` 起步，与 `NIJISIS` 二选一。
- **2D 阶段不要做的事**：不要为了「看着立体」把 `Detailer` 拉到 `0.15+` —— 它先出的是脚背骨感与油腻高光，不是体积感；2.5D 的活儿留给新卡。
- **`2026-12-12` · Round 07（二郎腿 / 正面平视 / 嫌弃脸）**：姿势与服装通过，但**右大腿环被交叉腿挤压错位**（→ `CHAR-BAD-10`：**改朝向**让右大腿朝镜头，换腿方案已否），且**嫌弃脸在全身画幅下完全糊掉**（→ `GP-BAD-05`：微表情必须单独出胸像）。

### 🕓 挂起待办（不占日常出图时间，专门攻时再碰）
| 编号 | 项 | 现状 | 触发条件 |
| :-: | :--- | :--- | :--- |
| **T-01** | **嫌弃脸五要素**（皱鼻＋高低眉＋同侧低眉压睑＋嘴角上挑＋俯视） | `CHAR-OK-04` v3 已写好，两轮未成立（先后跑成发怒 / 咧嘴笑） | 换 3D 或半写实底模、或新 LoRA 到位后再试；也适合单独做表情 A/B |
| **T-02** | **行走时前脚承重姿势**（脚背朝向 / 踮脚 / 折趾） | `CHAR-BAD-16` 已定位到「缺脚背朝向描述」，替代方案是**前脚悬空、后脚单承重** | 下次拍动态走姿时直接用悬空方案；真要攻承重脚再单独测 |

---

## 六、戏剧性大场景构图铁律（`2026-12-12` 用户定调）

> 适用于所有「大场景 / 电影感 / 风暴 / 废墟 / 巨物」类构图，**三条缺一条就掉档**。

1. **绝不正面站桩看镜头** —— 角色必须与环境**产生互动**：坐在天台边缘护栏上俯瞰暴雨城市、侧身或背影回眸、抬手拢住被风吹乱的碎发、迎风按住裙摆。故事感来自「她正在做什么」，而不是「她长得怎么样」。
2. **扔掉平视广角，切极端机位** —— `extreme low-angle shot`：镜头**贴地、贴着积水反光面往上仰拍**，让身影直接顶在滚滚乌云与紫白闪电之前。**把杂乱的天台地面、碎石、杂物彻底踢出取景框**，画面只剩「人物剪影 + 天空」。压迫感与神性全靠仰角。
3. **把人压进暗部吃逆光** —— 正面光线**狠压**，只靠背后闪电与远处城市霓虹打出**高对比度的紫蓝 / 亮白轮廓光**（`dramatic rim lighting`）。人与雷暴融为一体，不靠打亮脸来塑造。
