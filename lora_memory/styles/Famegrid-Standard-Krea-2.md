# 【画风/写实质感分支】`Famegrid-Standard-Krea-2`

- **文件名**：`Famegrid-Standard-Krea-2.safetensors`
- **来源**：`Kutches/Kr3a` / Civitai `Famegrid (Krea 2 Standard v1)`（`ai-toolkit` Rank 32，BF16，12040 steps）
- **生态位分类**：`2.5D / 写实皮肤体积与真实光影质感（Realism LoRA）`
- **专属触发词**：**无**（`Krea 2 Standard v1` 免触发词，挂载即生效；仅 `Spice` 分支才有触发词）
- **作者建议权重**：纯真人写实 `0.60 ~ 1.00`
- **搭二次元人物（2.5D 主攻）推荐初值**：**`0.20 ~ 0.35`**（阶梯试权：`0.20 → 0.30 → 0.45`，固定同 Seed 观察五官与异瞳保留度）

---

## 一、核心视觉作用与权重阶梯表现
- **低权重（`0.15 ~ 0.25`）**：在不破坏二次元五官比例的前提下，给偏平的 2D 赛璐璐皮肤注入柔和的 2.5D 立体体积过渡与真实环境反光。
- **中权重（`0.30 ~ 0.45`）**：明显向半写实 / 2.5D Cosplay 质感靠拢；需重点核查是否冲淡深紫渐变发色与粉金异瞳。
- **高权重 / 过载临界点（`>= 0.55`）**：Rank 32 干预力较强，高权重极易将二次元角色脸型拉向三次元真人网红脸，并加重手脚骨骼写实纹理。

---

## 二、与各人物及其他画风 LoRA 的混搭反应
- **搭二次元人物（如 `starcatgirl`）**：
  - 启用本卡冲击 2.5D 时，建议继续 **`Bypass` 掉 `NIJISIS` 与 `si_(wooupp)`**，避免多张强画风卡同时抢脸；
  - 露裸足场景搭配本卡时，`Detailer-KREA2` 务必压在 **`0.08 ~ 0.10`**（或 `Bypass`），防止写实卡叠加锐化卡导致脚背肌腱骨感回潮。
- **与 `nicegirls_krea2` 双开时**：
  - **全图直出（含脸）**：两张同属写实人像生态位，双开总和建议控制在 **`<= 0.40`**（如 `Famegrid 0.20` + `nicegirls 0.15`），防拉偏 2D 脸型与异瞳；
  - **局部只修腿（不碰脸 · `L-02` 已验证 ✅）**：可彻底打破护脸上限——**`Famegrid 0.75~0.80` + `nicegirls 0.25~0.30` + `light_krea2 0.35` + `starcatgirl 0.15/Bypass` + `Detailer Bypass/0.05` + `Steps 18 / Denoise 0.60`**，既拉满立体真实体积又保持水润丝滑光泽，零脚背骨感。

---

## 三、联动提示词红黑榜
### 🌟 放大优势的黄金词句（`ST-OK-xx`）
- **`ST-OK-01`（局部修腿·高写实水润光泽）**：`Hyper-refined photorealistic 3A cinematic skin rendering with zero 2D outlines and rich true-to-life volumetric anatomy: supple, plump, silky-smooth hydrated creamy pale skin with a luminous glossy dewy sheen and crisp bright specular highlights gliding smoothly along the upper curves of her thighs, rounded knees, and shins like radiant hydrated satin, rich translucent subsurface scattering with warm rosy undertones at her knees, ankle joints, heels, and rounded toes, remaining plump and softly cushioned without harsh bony tendons, dry roughness, or enlarged pores`（`2026-12-13` `L-02` 实测通过）。

### ❌ 冲突翻车黑名单（`ST-BAD-xx`）
- *待首轮实测记录*

---

## 四、实测调参日志
- **2026-12-12**：建档接入工作流（9-LoRA 槽位 #17），待 `starcatgirl` 2.5D 阶梯首测。
- **2026-12-13 · 局部修腿首测（《速 5》白敞篷 SVJ 裸足 · `InpaintCropAndStitch` + `DifferentialDiffusion 1.00` · `starcatgirl 800步 0.75` + `Famegrid 0.24` + `AURORAL 0.50` + `light 0.25` + `masterpieces 0.35` + `Detailer 0.07` · `Steps 12` / `Denoise 0.32`）**：
  - **现象**：整体结构、双环与接缝极其干净无穿帮，但**2.5D 质感变化微弱（不足 5%），基本仍停留在原图 2D 平涂腿感**。
  - **归因（3 点）**：① Flow-Matching 少步模型在 `Steps 12 × Denoise 0.32` 下有效去噪仅 3 步，再叠 `DifferentialDiffusion` 羽化衰减，细长腿部遮罩实际重绘深度过浅；② 局部只修腿（不碰脸）却仍把 2D 人物卡 `starcatgirl` 开在 `0.75`，强行把肤质拉回 2D 赛璐璐，而 `Famegrid 0.24` 推不动；③ 局部词中仍带 `anime-stylized`，拉低 2.5D 体积转化率。
  - **下轮修正方向（局部修腿专用）**：`Steps 16` + `Denoise 0.48 ~ 0.52`、`starcatgirl` 大幅降至 `0.30 ~ 0.35`（解除 2D 刹车）、`Famegrid` 提至 **`0.45 ~ 0.55`**（不碰脸可安全释放写实体积区间），提示词去掉 `anime-stylized` 改为明确去除 2D 硬黑线、强调 2.5D 次表面暖透与车漆立体漫反射。
- **2026-12-13 · 局部修腿第二轮（`starcatgirl 0.30` + `Famegrid 0.50` + `Steps 16` + `Denoise 0.50` · 同套 `AURORAL 0.50 / light 0.25 / masterpieces 0.35 / Detailer 0.05~0.07`）**：
  - **结果 ✅ 跨越式成功（标准 2.5D 柔润平衡档确立）**：大腿/膝盖/小腿立体体积感、暖金高光带、右大腿深勒肉凹陷、双脚圆润微红肉感全面成立；**零脚背骨感、零接缝、不对称双环 100% 精准保留**。
  - **用户反馈**：「这个已经差不多了，想继续探顶测试**更真实一点、光泽质感更强**」。
  - **下轮探顶方案（第三轮 · 高写实水润光泽档）**：局部只修腿可进一步将 `starcatgirl` 降至 `0.15` 或 `Bypass`，`Famegrid` 推至 **`0.75 ~ 0.80`**，并首次搭 **`nicegirls_krea2` `0.25 ~ 0.30`** 补水润光泽、`light_krea2` 提至 **`0.35`** 拉亮迎光高光带、`Steps 18 / Denoise 0.60`。
- **2026-12-13 · 局部修腿第三轮（`L-02` 定案 ✅ · `starcatgirl 0.15/Bypass` + `Famegrid 0.75~0.80` + `nicegirls 0.25~0.30` + `light 0.35` + `AURORAL 0.45~0.50` + `masterpieces 0.30` + `Detailer Bypass/0.05` · `Steps 18 / Denoise 0.60`）**：
  - **结果 ✅ 用户确认定案**：「效果不错，下次精修腿部就按这个来」。确立为 **`L-02` 局部修腿默认主力参数**，真实立体感与丝滑光泽度同时拉满，且关掉/压低 `Detailer` 成功避开脚背硬骨感与毛孔。
- **2026-12-13 · 局部修脸 A/B 对照（测试 B：本卡 `0.55` + `starcatgirl 0.40` + `light 0.30` + `Steps 18 / Denoise 0.55`，对比测试 A `nicegirls 0.65`）**：
  - **结论**：**本卡拉脸部 2.5D 立体质感明显优于 `nicegirls 0.65`**，成功把平面肤质拉出体积感；但副作用是**粉金异瞳颜色被稀释得比较厉害**。已归入 `T-03` 挂起待办（日后专做大脸特写时再配专用瞳孔 LoRA 或分步只遮瞳孔救回异瞳）。
- **2026-12-13 · 暗黑血月背面裸足修腿排查（`b6d3bcee.jpg` · `L-02` + `AURORAL 0.55~0.60`）**：
  - **发现 2 坑**：① 暗景里把 `AURORAL 0.60` + `masterpieces 0.30` 开太高，两张动漫插画卡合力把皮肤拉回了平滑插画感，真实度不如白天白车；② **脚趾放大出现重影**——系遮罩贴脚趾太紧，遇 `InpaintCropAndStitch` 32px 羽化 + `DifferentialDiffusion 1.00` 在脚趾边缘产生旧 2D 趾与新写实趾 50/50 叠影。
  - **升级 `L-03` 极端真实摄影档**：`starcatgirl` / `AURORAL` / `masterpieces` 全 `Bypass`（或 `AURORAL <=0.20`），本卡推满 **`0.95 ~ 1.00`** + `nicegirls 0.35 ~ 0.40` + `light 0.35` + `Detailer 0.06` + `Steps 20 / Denoise 0.65~0.68`，**脚趾外圈豪爽扩涂 40px 进黑石阶**且 `DifferentialDiffusion` 关掉或压至 `0.35`。
- **2026-12-13 · `L-03` 像素实测复盘（`45624a99.jpg`）**：
  - **✅ 已治好**：脚趾重影 100% 彻底消失（确认「脚趾外扩 40px 遮罩 + 关 `DifferentialDiffusion`」为治脚趾重影黄金法）。
  - **❌ 勘误（重要规律）**：关掉 `AURORAL` + 写 `raw candid photograph` 后，腿部高光反而被吸干成平光哑光，大腿变化率从 `L-02` 的 `8.9%` 跌到 `6.1%`——**原因：`Famegrid` 偏自然哑光生活照，暗夜水润镜面高光离不开 `AURORAL 0.60~0.70` + `light 0.40~0.42`！** 且 `AURORAL 1.00` 直出的暗黑底图腿部天生已带 80% 立体感，暗景修腿想明显拉升真实光泽需留着 `AURORAL 0.65` + 推 `light 0.42` + 写湿润细水珠高光词 + `Denoise 0.70~0.72`。
- **2026-12-13 · 修复 `InpaintCropImproved` (`expand=12 / blend=8`) 后实测（`0da29751.jpg`）**：
  - **突破 ✅**：修好 32px 羽化稀释 Bug 后真实度与脚趾清晰度瞬间拉满、零重影！
  - **微调定案**：`Famegrid 0.85 + light 0.42 + 水珠词` 略微过头且无雨场景不该加水珠（已记 **`GP-BAD-18`**）；用户经实测最终拍板 **`L-02` 修腿/修脚终定案组合**：**`Famegrid 0.83` + `nicegirls 0.30` + `AURORAL 1.00` + `light 0.40` + `Detailer 0.08`**（`starcatgirl` / `masterpieces` / `NIJISIS` / `si_(wooupp)` 全 `Bypass`）+ **`DifferentialDiffusion 0.35`** + `InpaintCropImproved`（`expand=12 / blend=8`）+ 干爽光泽肉感词。
