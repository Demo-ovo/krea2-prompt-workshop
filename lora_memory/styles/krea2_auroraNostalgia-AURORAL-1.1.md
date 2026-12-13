# 【光影分支】极光旧梦（`krea2_auroraNostalgia-AURORAL-1.1`）

- **文件名**：`krea2_auroraNostalgia-AURORAL-1.1.safetensors`
- **工作流节点定位**：【核心光影】极光旧梦 (`AURORAL 1.1`)
- **作者默认权重**：`1.00`
- **当前实测推荐区间**：
  - 夜景 / 黄昏 / 极光 / 梦幻逆光氛围大片：**`0.85 ~ 1.00`**
  - 白昼室内 / 清爽阳光日常场景：**`0.35 ~ 0.55`**（过高会把晴天室内染成青紫暮色）

---

## 一、核心视觉作用与权重阶梯表现
- **低权重（`0.30 ~ 0.50`）**：温和提升画面冷暖明暗对比与空气微光感，不明显改变原本环境时间段。
- **高权重（`0.80 ~ 1.00`）**：赋予强烈的电影级青蓝（cyan）、柔紫与暖琥珀（amber）边缘逆光、柔和空气光晕及怀旧通透质感，非常适合把 2D 二次元角色直接拉出 **2.5D 立体通透肤质**。
- **过载风险（`> 1.10`）**：暗部泛紫雾过重、角色固有发色或白色衣物被染上过浓青紫色偏。

---

## 二、与其他 LoRA 叠挂表现
- **搭 `light_krea2_loraholic (0.20~0.25)`**：🟢 黄金拍档，极光提供整体色彩氛围，`light_krea2` 强化发丝和肩膀的锐利轮廓光。
- **搭 `starcatgirl`（星夜猫娘）**：🟢 极度契合角色本身的蓝紫渐粉发色与星夜主题；注意拍纯白 T 恤或白百褶裙时观察白色是否被染紫过度。

---

## 三、联动提示词红黑榜
### 🌟 放大该 LoRA 优势的黄金词句（`ST-OK-xx`）
- **极光暮色轮廓光**：`twilight under glowing pastel aurora sky, dreamy nostalgic atmosphere, soft cyan and warm amber rim lighting illuminating stray hair, translucent luminous glow`
- **白色织物保白句（夜景必带）**：`thick pure white cable-knit ..., clean bright white wool that stays neutral white in the violet ambience and catches the warm amber lamp light`

### ❌ 与该 LoRA 冲突/翻车的黑名单（`ST-BAD-xx`）
- **大白天室内开 `1.00` 却硬写正午烈日**：当权重 `1.00` 时强写 `harsh midday sun, pure white hospital lighting` 会导致光影冷暖打架；拍明亮日常请同步把权重降到 `0.40~0.50`。
- **夜景 `0.65` 下大面积白色针织物被染成淡丁香紫**（`2026-12-12` 实测）：只写 `white knitted slouchy socks` 不够，出图白袜明显偏紫。属「物理正确但设定不符」——紫色环境光会真实地给白布上色。修正三档：①词法写死 `pure white` / `clean bright white wool` / `stays neutral white`；②让暖灯**明确照到白色织物**（`catching the warm amber lamp light`）；③仍偏就把 `AURORAL` 从 `0.65` 降到 `0.55`。

---

## 四、实测调参日志
- **2026-12-12 · Round 05（`0.65` 夜景卧室 · 角色穿纯白泡泡袜）**：白袜呈`浅丁香紫`，内层深紫袜口颜色正常 → 判定为**环境光染色**而非 LoRA 抢夺色相：夜紫氛围 + `Detailer` 高光让白布整体偏冷紫。`0.65` 档下白织物需显式保白，或降到 `0.55` 用暖灯补回。
- **2026-12-13 · 暗黑哥特血月石阶实测（本卡 **`1.00`** + `light 0.28` + `starcatgirl 0.85` + `masterpieces 0.30` + `Detailer 0.08` + 画风卡全 `Bypass`）**：
  - **结果 ✅ 极度惊艳（暗黑重光影新甜点确立）**：配合重明暗对比词块（`deep obsidian-black shadows` / `volumetric shafts` / `scarlet-crimson backlight & cold silver-cyan rim`），**`AURORAL 1.00` 彻底引爆电影级重光影与湿石阶镜面反光**，且在**关掉所有画风卡 + 强化 `very deep, rich, heavily saturated midnight violet-purple`** 后，**深紫发色完全没有被洗浅**！证明 Round 01 洗色主要是 `si_(wooupp) 0.40` 叠 `AURORAL 1.00` 引起，暗黑大场景下单独拉满 `AURORAL 1.00` 安全且极具史诗感。
