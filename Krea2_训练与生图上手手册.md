# Krea 2 一条龙上手手册：极速练人物 LoRA + 作者同款 2K 极光光影出图

这套方案把**训练**和**生图**彻底统一到 **Krea 2 生态**，直接对接你的 Google Colab + 2TB Google Drive，只需看这一份手册即可走完全流程。

| 文件名 | 用途 |
| :--- | :--- |
| `Krea2_LoRA_Train_Colab.ipynb` | **练人物 LoRA**（基于 `Krea-2-Raw`，已适配 Colab Python 3.13 + CPU 免装依赖；FP8 + `512/768` 极速档，20–35 分钟出成品） |
| `Krea2_ComfyUI_Colab.ipynb` | **云端出 2K 大图**（免密一键下作者同款 `KreaNoct_V4_int8_convrot` 三件套 + 预装 `rgthree` + 内置工作流） |
| `Krea2_作者同款光影+人物LoRA_工作流.json` | **现成 2K 生图工作流**（已配好 7 个 LoRA 位 + 10 步参数 + `VAEDecodeTiled` 2K 分块解码） |

---

## 零、30 秒必懂的 4 条核心常识（防走弯路）

1. **Krea 2 与 FLUX.1 互不通用**：`KreaNoct_V4` 和那 6 个 `krea2` LoRA 属于新一代 **Krea 2** 架构，不能和旧版 `FLUX.1 Krea [dev]` 的 LoRA 混用。
2. **训练用 `Raw`，生图用 `int8_convrot`**：
   - **训练**必须用未蒸馏的 `Krea-2-Raw`（单步速度和 8 步版完全一样，但不会把加速能力练崩）；
   - **生图**用作者同款 `KreaNoct_V4_int8_convrot`（10 步出图、显存砍半、画质接近满血 BF16，不会在 L4 24GB 出 2K 时爆显存）。
3. **训练和生图是两个独立工具**：用 `Krea2_LoRA_Train_Colab.ipynb` 练出 `.safetensors` 存进 `MyDrive/ComfyUI/models/loras/`，再打开 `Krea2_ComfyUI_Colab.ipynb` 挂载出图。
4. **人物 LoRA 和画风/光影 LoRA 必须拆开叠挂**：人物负责“像谁”，画风/光影 LoRA 负责“氛围和打光”，拆开后可以自由换风格、换角色。

---

## 第一部分：先用免费 CPU 把模型下好（0 算力单元消耗！）

> 下载几十 GB 模型千万别开 GPU！先在免费 **CPU** 运行时把文件全部缓存进你的 Google Drive，以后每次开机直接秒用。

### 1. 下载生图三件套（打开 `Krea2_ComfyUI_Colab.ipynb`）
1. 确认 Colab 右上角当前是 **CPU** 运行时。
2. 运行 **第 1 格**（挂载 Google Drive 并建好目录）。
3. 运行 **第 3 格**：
   - **需要填东西吗？不需要！** 默认勾选的 3 个模型都是公开免密仓库，`EXTRA_LORA_URLS`、`HF_TOKEN`、`CIVITAI_API_KEY` 全部留空，直接点左侧 **▶** 运行即可。
   - 会自动把作者同款三件套下进你的网盘：
     - `KreaNoct_V4_int8_convrot.safetensors` → `models/diffusion_models/`
     - `qwen3-vl-4b-heretic_int8_dynamic_convrot.safetensors` → `models/text_encoders/`
     - `qwen_image_vae.safetensors` → `models/vae/`
4. **放入作者的 6 个 LoRA**：把下载好的 `.safetensors` 传到 `MyDrive/ComfyUI/models/loras/`（或者把直链贴进第 3 格 `EXTRA_LORA_URLS`，多条用英文逗号 `,` 隔开）：

| LoRA 文件名 | 作者权重 | 作用 |
| :--- | :---: | :--- |
| `krea2_auroraNostalgia-AURORAL-1.1.safetensors` | **`1.00`** | **核心光影来源**（极光旧梦氛围） |
| `light_krea2_loraholic.safetensors` | **`0.25`** | **辅助打光**（配合极光旧梦强化光感） |
| `krea2-masterpieces-v51.safetensors` | **`0.40`** | 通用构图与画质增强 |
| `Detailer-KREA2.safetensors` | **`0.20`** | 画面精细度与细节增强 |
| `NIJISIS_krea2_V_2.safetensors` | **`0.45`** | 画风 1（想换风格或人物变二次元时可调低/替换） |
| `si_(wooupp)_000001000.safetensors` | **`0.40`** | 画风 2（同上，可按喜好调低或右键 Bypass） |

### 2. 缓存训练底模（打开最新版 `Krea2_LoRA_Train_Colab.ipynb`）
1. 免费领一次 HuggingFace Token（约 2 分钟，只需做一次）：
   - 打开 [https://huggingface.co/krea/Krea-2-Raw](https://huggingface.co/krea/Krea-2-Raw) 登录并点击 **Agree** 同意协议；
   - 打开 [https://huggingface.co/settings/tokens](https://huggingface.co/settings/tokens) 新建一个 **Read** 权限 Token（`hf_...`）。
2. 在免费 **CPU** 运行时下依次运行：
   - **第 1 格**（挂载 Drive）
   - **第 2 格**（填入你的 `HF_TOKEN`；CPU 模式下 3 秒完成，会自动跳过耗时的 GPU 训练依赖）
   - **第 3 格**（把约 30GB 的 `Krea-2-Raw` 永久缓存到 `MyDrive/ComfyUI/hf_cache/`，以后再也不用重下）

### 3. 准备 15–25 张人物照片（决定 80% 效果）
把照片（`.jpg` / `.png`）上传到 Google Drive：`MyDrive/ComfyUI/lora_datasets/my_character/`
- **黄金配比**：脸部正面/半侧面特写 8–10 张 + 半身照 5–8 张 + 全身/环境人像 3–5 张。
- **避坑铁律**：画面中**只能有主角一人**；衣服、背景、光线尽量多样；清晰无墨镜/口罩遮挡、不要重度美颜滤镜。

---

## 第二部分：20–35 分钟极速练出 Krea 2 人物 LoRA

打开最新版 **`Krea2_LoRA_Train_Colab.ipynb`**：
1. 顶部 **代码执行程序 → 更改运行时类型** → 推荐选 **A100** 或 **G4 GPU**（约 **15–25 分钟**练完，总耗算力单元与 L4 差不多但省一半等待时间）；选 **L4 GPU** 约 **25–35 分钟**。
2. 依次运行：
   - **第 1 格**（挂载 Drive，确认打印出 GPU 型号）
   - **第 2 格**（填入 `LORA_NAME`、`TRIGGER_WORD`、`HF_TOKEN`，保持默认极速配置：`fast_768` + `800` 步 + `DISABLE_MID_SAMPLING=True`；脚本已自动兼容 Colab Python 3.13，跳过冲突的 `scipy==1.12.0`）
   - **跳过第 3 格**（底模已经缓存在 Google Drive 里了！）
   - **第 4 格**（检查图片数量并自动写入 `.txt` 标签；练**人物**保持默认 `simple_trigger_only` 即可；注意把 `TRIGGER_WORD` 按性别改成 `ohwx woman` 或 `ohwx man`）
   - **第 5 格**（开始训练，每 200 步自动存一次权重，显存 > 36GB 如 A100 时会自动关闭 `low_vram` 全速跑）
   - **第 6 格**（把 `200 / 400 / 600 / 800` 步全部自动同步进 `MyDrive/ComfyUI/models/loras/`）
3. **练完立刻停表**：看到同步成功提示后，立刻点 Colab 右上角连接箭头 → **断开连接并删除运行时**！

> **进阶：以后想自己练一个「画风/光影 LoRA」怎么办？**
> 直接用同一个 `Krea2_LoRA_Train_Colab.ipynb`，只改 2 处：① 准备 **25–50 张**“色调/光影高度统一，但画面内容各不相同”的图；② 把第 4 格的 `CAPTION_MODE` 改成 **`auto_florence2`** 让 AI 把具体内容写进标签，从而只把纯粹的画风与光影学进 LoRA。

---

## 第三部分：用作者同款 2K 工作流 + 你的人物 LoRA 出大片

打开 **`Krea2_ComfyUI_Colab.ipynb`**：
1. 切换运行时为 **L4 GPU**（最省算力单元；缺货选 G4）。
2. 依次运行 **第 1 格 → 第 2 格 →（跳过第 3 格）→ 第 4 格**，等底部打印出 `To see the GUI go to: http://0.0.0.0:8188` 后，点击上方生成的 `https://xxxx.colab.googleusercontent.com` Google 官方直连链接打开 ComfyUI。
3. 点左上角 **Workflows**，直接打开自动内置好的 **`Krea2_作者同款光影+人物LoRA.json`**（或直接把本地同名 `.json` 拖进浏览器画布）。
4. 按键盘 **`R`** 键刷新模型列表，按需开关 LoRA 节点：
   - **启用你的人物 LoRA**：找到最上方深青色的 **`【0. 你的专属人物LoRA】`**（默认为了防报错设为 Bypass 旁路状态），**右键该节点 → 取消勾选 `Bypass`**，在下拉框选中你的 `my_character_krea2_v1.safetensors`（建议对比试一下 `_000000600` 和最终 `800` 步，权重 **`0.80 ~ 0.90`**）。
   - **缺某个画风 LoRA 怎么办？** 暂时没下的 LoRA，直接**右键该节点 → 点 `Bypass`** 跳过即可，完全不影响运行。
   - **想管理大量 LoRA 更清爽？** 第 2 格已预装 `rgthree-comfy`，你也可以随时双击画布搜 **`Power Lora Loader`** 把所有 LoRA 合并进一个面板。
5. 在正向提示词最前面加上你训练时的触发词（例如 `ohwx woman, ...`），按 **`Ctrl + Enter`** 即可 **10 步直出 `2560×1440` 2K 大图**（已内置 **`VAEDecodeTiled` 分块解码：`tile_size=512, overlap=64`**，防止最后解码爆显存且无接缝）。
6. **画完立刻停表**：图片自动保存在 `MyDrive/ComfyUI/output/`，出完图立刻点击 Colab 右上角 **断开连接并删除运行时**！

---

## 常见问题急救

| 问题 / 报错 | 原因与 10 秒解决办法 |
| :--- | :--- |
| **训练第 2 格报 `pip install -r requirements.txt` 退出码 1** | Colab 升级到 Python 3.13，与旧版 `scipy==1.12.0` 冲突。请重新上传最新的 **`Krea2_LoRA_Train_Colab.ipynb`**（已自动跳过 `scipy==1.12.0` 且 CPU 模式免装 GPU 依赖）。 |
| **挂上人物 LoRA 后脸不太像 / 偏二次元** | 作者的 2 个画风 LoRA（`NIJISIS 0.45` + `si_wooupp 0.40`）会拉偏写实五官。把它们降到 **`0.15 ~ 0.30`**，或右键 `Bypass` 关掉其中一个，人物还原度立刻回来！ |
| **直出 `2560×1440` 刚起步（0%）就爆显存（OOM）** | 分块解码只能防 100% 解码阶段的 OOM；若 0% 采样阶段爆显存，把 `EmptySD3LatentImage` 降到 **`1920×1080`** 或 **`1536×864`** 即可稳跑。 |
| **人物有点过拟合 / 表情或背景换不动** | 第 6 格已同步了 200 / 400 / 600 / 800 步全部权重，换用 **`_000000400`** 或 **`_000000600`** 版本往往自然得多。 |
| **ComfyUI 报错找不到 `krea2` CLIP 类型** | 确保使用的是 **`Krea2_ComfyUI_Colab.ipynb`**（自动拉取最新 ComfyUI 主线并安装 `comfy-kitchen`）。 |
