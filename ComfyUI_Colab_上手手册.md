# ComfyUI 云显卡完整上手手册（Colab G4/L4 + 2TB Google Drive）

本手册专为你的当前配置定制：
- **算力**：Google AI Pro 自带 **200 计算单元/月**（L4 约 40–50 小时/月，G4 性能更强）
- **存储**：Google Drive `MyDrive/ComfyUI/`（模型、工作流、生成图片永久保存）
- **主力模型组合**：`FLUX.1 [schnell]`（4 步极速抽卡） + `FLUX.1 Krea [dev]`（高审美写实精修 + FLUX 全生态）

---

## 一、日常标准流程（以后每次打开只需 1 分钟）

> 首次运行已经把模型下载到你的 Google Drive 里了，**以后每次开机都不需要再跑第 3 格下模型！**

1. **开机选显卡**
   - 打开 Colab 中的 `ComfyUI_Colab_L4.ipynb`。
   - 菜单栏 **代码执行程序 → 更改运行时类型** → 优先选 **L4 GPU**（省算力单元）；如果提示“无法分配后端”，点取消改选 **G4 GPU**。
   - 确认右上角出现 **`GPU RAM`** 进度条。
2. **按顺序点运行 3 个格子（跳过第 3 格）**
   - 运行 **第 1 格**（检查显卡 + 挂载 Google Drive）
   - 运行 **第 2 格**（1 分钟装好 ComfyUI 并链接 Drive 里的模型）
   - **跳过第 3 格**（除非你要下载新模型）
   - 运行 **第 4 格**（等待打印出 `https://xxxx.trycloudflare.com` 链接，点击直接进入 ComfyUI）
3. **画完图立刻停表（最重要！）**
   - 所有生成的图片已自动保存在你的 Google Drive：`MyDrive/ComfyUI/output/`（随时去网盘下载，不需要开着 GPU 慢慢挑图）。
   - 画完后**立刻点击 Colab 右上角连接箭头 → 断开连接并删除运行时（Disconnect and delete runtime）**，瞬间停止扣减计算单元！

---

## 二、ComfyUI 界面 5 分钟扫盲

新手不需要背所有节点，只要认识最核心的 5 个操作：

| 操作 / 快捷键 | 作用 |
| :--- | :--- |
| **左上角 `Workflows → Browse Templates`** | 加载官方现成工作流模板（新手永远先从模板改，不要从零连线） |
| **鼠标滚轮 / 按住空格+左键拖动** | 缩放画布 / 拖动画布 |
| **`Ctrl + Enter`**（或点蓝色 **Run / Queue**） | 开始生图 |
| **按键盘 `R` 键** | 刷新模型列表（新下载的模型如果下拉框没出现，按 `R` 立刻出来） |
| **双击画布空白处** | 搜索并添加新节点（例如搜 `Lora` 添加 LoRA 加载器） |
| **右上角 `Manager` 按钮** | 安装缺失插件、更新节点（导入别人工作流出现**红色节点**时，点 `Manager → Install Missing Custom Nodes` 一键补齐） |

### 一条生图流水线的 5 个核心积木
1. **模型加载器**（`Load Diffusion Model` / `Load Checkpoint`）：决定画风与上限。
2. **文本编码器**（`DualCLIPLoader` + `CLIP Text Encode`）：把你写的英文提示词翻译给模型看。
3. **画布尺寸**（`EmptySD3LatentImage`）：决定图片宽、高和一次出几张（`batch_size`）。
4. **采样器**（`KSampler`）：核心渲染引擎（决定步数、随机种子 `seed`、采样算法）。
5. **解码与保存**（`VAE Decode` → `Save Image`）：把潜空间数据还原成图片并自动存进 Google Drive 的 `output/`。

---

## 三、两套主力工作流参数速查表（直接抄作业）

### 工作流 A：极速抽卡流（`FLUX.1 [schnell]`）
**适用场景**：测试脑洞、快速试构图和提示词，3–5 秒出 1 张。
- **打开模板**：`Workflows → Browse Templates` → 搜 `Flux Schnell`
- **关键参数**：
  - Checkpoint：`flux1-schnell-fp8.safetensors`
  - 分辨率：`1024 × 1024`（方图） / `832 × 1216`（手机竖图） / `1216 × 832`（电影横图）
  - `steps`（步数）：**`4`**
  - `cfg`：**`1.0`**
  - `sampler_name`：**`euler`**，`scheduler`：**`simple`**

### 工作流 B：Krea 高审美精修流（`FLUX.1 Krea [dev]`）
**适用场景**：正式出大片、真实胶片/自然光人像、产品图、挂载各种 FLUX LoRA 冲上限。
- **打开模板**：`Workflows → Browse Templates` → 搜 `Krea` → 选 **Flux.1 Krea Dev**
- **模型选择**：
  - `Load Diffusion Model`：`flux1-krea-dev_fp8_scaled.safetensors`
  - `DualCLIPLoader`：`clip_l.safetensors` + `t5xxl_fp8_e4m3fn_scaled.safetensors`（Type 选 **`flux`**）
  - `Load VAE`：`ae.safetensors`
- **黄金参数**：
  - `steps`（步数）：**`24` ~ `28`**
  - `FluxGuidance`（引导系数）：**`2.5` ~ `3.5`**（写实/胶片风推荐 **`2.5–3.0`**，数值越低越自然、越没有 AI 味）
  - `KSampler` 里的 `cfg`：固定 **`1.0`**
  - `sampler_name`：**`euler`**，`scheduler`：**`simple`**

> **新手最常踩的坑**：FLUX 系列（含 Krea Dev）**不支持传统反向提示词（Negative Prompt）**，反向提示词框留空即可，`KSampler` 的 `cfg` 一定要保持 `1.0`，画面遵循度通过 **`FluxGuidance`** 节点调节！

---

## 四、写好 FLUX / Krea 提示词的万能公式

FLUX 和老式 SD1.5 不同，**不要堆 `masterpiece, best quality, 8k, ultra detailed` 这类关键词**（反而容易显假）。它最吃**流畅的英文自然语言描述**。

### 5 段式万能模板
```text
[主体与动作] + [服装与神态细节] + [场景与背景] + [光线与构图] + [摄影风格/质感]
```

### 3 个可直接复制测试的 Krea 范例

1. **自然光胶片人像（测试去 AI 味质感）**
   ```text
   A candid 35mm film photograph of a young East Asian woman sitting by a rainy Tokyo cafe window at dusk, wearing an oversized cream knit sweater, holding a warm ceramic coffee cup, looking thoughtfully outside. Soft diffused natural light from the window illuminating subtle skin texture and stray hair strands, shallow depth of field, warm bokeh street lights in the background, shot on Kodak Portra 400, natural grain, unretouched realism.
   ```
2. **电影感街头氛围**
   ```text
   Wide cinematic shot of a lone cyclist riding down a wet neon-lit alleyway in Hong Kong after midnight, reflections of red and cyan signs shimmering on the asphalt, light mist in the air, moody shadows, shot on anamorphic 35mm lens, Wong Kar-wai color palette, natural film grain.
   ```
3. **极简商业静物**
   ```text
   Minimalist studio product photography of a matte amber glass perfume bottle resting on a rough travertine stone block, dappled afternoon sunlight casting soft leaf shadows across a warm plaster wall behind it, clean composition, crisp focus, subtle editorial aesthetic.
   ```

> **提示词技巧**：不会写英文没关系，直接用中文把画面想法发给我，我帮你翻成最契合 FLUX/Krea 胃口的英文提示词！

---

## 五、进阶玩法：免费下新模型 & 挂 LoRA 冲上限

### 1. 零算力消耗下载新模型（必学技巧！）
以后你想去 **HuggingFace** 或 **Civitai** 下载新模型（例如 `Krea 2 Turbo`、`Qwen-Image`、各种画风/人物 LoRA）：
1. 把 Colab 运行时切回 **CPU**（免费，**0 计算单元消耗**！）。
2. 运行第 1 格挂载 Google Drive，再用 `aria2c`（或第 3 格的 `CUSTOM_MODEL_URL`）把文件下进对应的 Google Drive 目录。
3. 下载完毕后，再切回 **L4 / G4 GPU** 开画！

### 2. Google Drive 模型目录速查表
所有模型都放在 `MyDrive/ComfyUI/models/` 下对应子目录：

| 文件夹名 | 放什么文件 |
| :--- | :--- |
| `checkpoints/` | 单文件整合大模型（如 `flux1-schnell-fp8.safetensors`、SDXL / Illustrious 大模型） |
| `diffusion_models/` | 独立底模权重（如 `flux1-krea-dev_fp8_scaled.safetensors`、Krea 2、Wan 2.1） |
| `text_encoders/` | 文本编码器（`clip_l.safetensors`、`t5xxl_fp8_e4m3fn_scaled.safetensors`） |
| `vae/` | VAE 解码器（`ae.safetensors`） |
| `loras/` | 所有画风/人物/写实增强 LoRA 文件（`.safetensors`） |
| `controlnet/` | ControlNet 控图模型（控姿势、线稿、深度图） |
| `upscale_models/` | 超分放大模型（如 `4x-UltraSharp.pth`） |

### 3. 怎么给 FLUX Krea 挂载 LoRA？
1. 把下载好的 FLUX LoRA 放进 `MyDrive/ComfyUI/models/loras/`，在 ComfyUI 按 `R` 刷新。
2. 双击空白处搜 **`LoraLoaderModelOnly`**（只加载模型权重，比完整 LoraLoader 更干净）。
3. 把它串在 `Load Diffusion Model` 和 `KSampler`（或 `BasicGuider`）的紫色 `MODEL` 线中间。
4. 权重 `strength_model` 建议从 **`0.6` ~ `0.8`** 开始调（太高容易画面崩坏）。

---

## 六、200 算力省钱铁律 & 常见报错急救

### 让 200 单元稳稳用满 1 个月的 4 条铁律
1. **先构思再开机**：离线写好 5–10 条提示词再开 GPU 集中跑图。
2. **用 CPU 下模型**：下载几十 GB 模型一律切 CPU，绝不花 GPU 算力等下载。
3. **选卡优先 L4**：日常画图 L4（4–5 单元/h）最划算，L4 缺货时再切 G4。
4. **画完必删运行时**：右上角下拉 → **断开连接并删除运行时**，不要只关浏览器标签。

### 常见报错速查
| 现象 / 报错 | 原因 | 10 秒解决办法 |
| :--- | :--- | :--- |
| `FileNotFoundError: 'nvidia-smi'` | 当前连的是 CPU 运行时 | 右上角断开并删除运行时 → 更改运行时类型选 L4/G4 → 确认右上角出现 `GPU RAM` 后重跑第 1 格 |
| 弹窗 `无法分配后端` | 当前显卡池满或节点 IP 被限流 | 点**取消**（别点连接），换一张卡（L4 ↔ G4 ↔ T4），或切换冷门美国/日本/新加坡代理节点 |
| 界面里找不到刚下的模型 | ComfyUI 未刷新文件列表或目录放错 | 确认放对子目录（见第五节表格），在 ComfyUI 网页按键盘 **`R`** 键刷新 |
| 打开别人的工作流出现红色节点 | 缺少第三方自定义插件 | 点右上角 **`Manager` → `Install Missing Custom Nodes`** 勾选安装，然后点 `Restart` 重启 |
| 链接打不开 / 突然断连 | Colab 空闲超时断开 | 回到 Colab 看第 4 格是否已停，重新运行第 4 格获取新的 `trycloudflare.com` 链接即可（数据不丢） |
