# Supernova-123M (`v3`) — 面向 Nova 星语输入法的 Llama 中英混输整句模型

> **使用范围声明**：本模型权重仅供**个人日常使用与学术研究（非商业用途）**，遵循 [CC-BY-NC-4.0](LICENSE) 及上游数据集与标注工具的原始协议（详见下方「许可与致谢」与 [NOTICE](NOTICE)）。**未经相关上游权利方许可，禁止用于商业用途。**

模型权重文件不进 git，托管在 [Releases](https://github.com/Ben-Daming/supernova-model/releases) 中按 `SHA256SUMS` 校验下载。本模型配套 [`nova-ime/nova-macos#24`](https://github.com/nova-ime/nova-macos/pull/24)（Llama 架构 + 中英混合 BPE 引擎支持）使用，不改动 Nova 现有默认 GPT-2 路径。

---

## 下载与校验（`v3`）

从 [Release `v3`](https://github.com/Ben-Daming/supernova-model/releases/tag/v3) 下载：

- `supernova_v3_step74000_q8_0_with_heads.gguf`（135,574,600 bytes / 129.3 MiB，Q8_0 权重 + F32 Norm/Heads）
- `SHA256SUMS`

> `charmap.tsv` 直接复用 Nova 自带文件（SHA256 `dd2acac0bbf15361653be94d6fe74736f38ed365702b1d7b799167b3366e77a6`），本仓库不重复分发。

```text
d0c159fe7fbd205b4180004e2454df9c8669421a2f6e8f6318d14e217f66e984  supernova_v3_step74000_q8_0_with_heads.gguf
```

### 手动在 Nova 中试用（需搭配支持 Llama + Mixed BPE 的 `librime-nova-lm` 插件，见 PR #24）

1. 将下载的 `supernova_v3_step74000_q8_0_with_heads.gguf` 放入 `~/Library/NovaSquirrel/nova_lm/`；
2. 在 `~/Library/NovaSquirrel/nova.custom.yaml` 的 `patch:` 下添加：
   ```yaml
   patch:
     "nova_lm/enabled": true
     "nova_lm/model": nova_lm/supernova_v3_step74000_q8_0_with_heads.gguf
     "nova_lm/context": 64
     "nova_lm/threads": 4
     "nova_lm/beam": 12
     "nova_lm/repick": true
   ```
3. 在菜单栏点击「重新加载设置」（或重启输入法），打开 `debug.on` 可确认加载日志为：
   `arch=llama quant=q8_0 mixed=1 root=4 ent=1 seg=1`。

---

## 模型架构

- **骨架**：Llama 123M（`L=16`, `D=768`, `H=12`, `KV=4` GQA, `d_ff=2304`, `V=16384` tied embedding/output, NeoX RoPE, RMSNorm, SwiGLU, 无 bias）
- **分词**：Unicode 字符 + ASCII 标识符 BPE 混合词表（`BOS=4`），避免长英文技术词被拆成单字符导致 `cap=2048` 溢出
- **量化与体积**：154 个张量（113 × `Q8_0` + 41 × `F32`），KV cache 相比原版 GPT-2 由 `72 MiB` 降至 **`32 MiB`**，Apple M4 上全部 65 个线性层均触发 ARM `q8_0_4x8` repack
- **辅助头（Heads v2.1）**：接在第 8 层后的实体识别（`nova.ent.*`）与中文分词（`nova.seg.*`）MLP，冻结底座单独训练，含空白边界与纯技术词硬负例修正
- **训练量**：从零预训练约 9.70B tokens（74,000 步，WSD 学习率调度 + 同音对比损失 + 句首 `[BOS]` 训练）

---

## Apple M4 评测对比

### 1. 九赛道 3,300 句整句评测（`cap=8192`）

每格为 **Sentence Exact / Sentence Norm / Char Exact（%）**；其中后三项为 900 句外部盲测集（历史用户评论、GitHub 公开技术 Issue、新闻，与本地合成及评测集 10-CJK 零重叠）：

| 赛道 | N | Nova v1 (GPT-2) | Supernova v3 (74k) | 提升（Exact） |
|---|---:|---:|---:|---:|
| `general_cn` | 500 | 75.80 / 79.20 / 98.11 | **83.00** / 85.20 / 98.87 | +7.20 pp |
| `cs_ai` | 500 | 13.80 / 14.40 / 85.81 | **73.40** / 74.40 / 98.21 | +59.60 pp |
| `public_wiki` | 500 | 50.00 / 52.20 / 94.43 | **55.20** / 56.80 / 95.39 | +5.20 pp |
| `hard_homophones` | 300 | 74.33 / 82.00 / 98.85 | **84.67** / 89.33 / 99.32 | +10.34 pp |
| `colloquial_chat` | 300 | **70.33** / 74.00 / 97.89 | 67.33 / 69.33 / 97.71 | -3.00 pp |
| `code_switch` | 300 | 26.33 / 26.67 / 90.55 | **63.33** / 63.33 / 97.06 | +37.00 pp |
| `human_spoken`（盲测） | 300 | 70.00 / 73.67 / 97.84 | **73.00** / 76.33 / 97.91 | +3.00 pp |
| `human_github_tech`（盲测） | 300 | 40.67 / 41.33 / 92.38 | **77.00** / 78.00 / 98.07 | +36.33 pp |
| `human_news`（盲测） | 300 | 65.00 / 67.67 / 97.01 | **71.00** / 74.00 / 97.50 | +6.00 pp |
| **外部盲测汇总** | **900** | 58.56 / 60.89 / 95.98 | **73.67 / 76.11 / 97.80** | **+15.11 pp** |
| **全部九赛道汇总** | **3300** | 52.67 / 55.30 / 94.61 | **71.73 / 73.73 / 97.69** | **+19.06 pp** |

- 3,300 句配对 McNemar 检验：相对 Nova v1 修复 817 句、回退 188 句（$p = 5.46 \times 10^{-94}$）。
- 说明：以上英文技术词在离线评测中以 literal token 步骤提供，用于衡量混排上下文下的中文同音选词质量，不等同于前端英文召回率评测。

### 2. 120 句黄金集辅助头评测（M4 量化 C++ `eval_heads`）

| 模型 | 分词 F1 (%) | 空格切分 | 实体 @0.80 P / R / F1 (%) | 纯技术词误报 | 尾随空格探针误报 |
|---|---:|---:|---:|---:|---:|
| Nova v1 | 80.36 | 98/202 | 100.00 / 65.69 / 79.30 | 0/32 | — |
| **Supernova v3 (74k)** | **97.56** | **202/202** | **100.00 / 86.13 / 92.55** | **0/32** | **0/0** |

---

## 训练数据来源、许可与致谢

本项目不分发任何原始训练语料。本模型权重在训练和标注过程中使用了以下上游公开语料与工具：

1. **`opencsg/Fineweb-Edu-Chinese-V2.1`**（主力中文语料）— Apache-2.0
2. **`HuggingFaceFW/fineweb-edu`**（英文技术语料）— ODC-By 1.0
3. **`Skywork/SkyPile-150B`**（中文网页语料）— 遵循 **Skywork Community License** 与 Apache-2.0
4. **`wangrui6/Zhihu-KOL`**（中文问答语料）— 源于公开社区问答，受原平台版权与条款约束
5. 早期 Stage-2 混合的少量公开中文对话数据（`YeungNLP/firefly-train-1.1M`、`BelleGroup/train_2M_CN`、`Mxode/Chinese-Instruct`；Stage-3 已排除）及约 0.2% 合成技术/口语样本
6. **实体/分词辅助头伪标签**：**使用了哈工大社会计算与信息检索研究中心研制的语言技术平台（LTP，`LTP/base`）**。根据 LTP 开源协议，LTP 面向国内外大学、中科院各研究所以及个人研究者免费开放，**用于商业目的需联系 `car@ir.hit.edu.cn` 取得商业授权**。

鉴于上述上游条款（特别是 LTP 的非商用协议、Skywork Community License 及社区/合成数据条款）：
- 本仓库发布的 `supernova_v3_step74000_q8_0_with_heads.gguf` 权重采用 **CC-BY-NC-4.0** 许可，**仅限个人免费使用与学术研究**；
- 任何商业用途须自行核查并另行取得对应上游数据集与 LTP 的授权，或在合规语料上重新训练；
- 如上游 `nova-ime` 维护者希望未来将同类架构模型纳入 GPL-3.0 官方发行版，建议基于纯兼容语料（如 Apache-2.0 / ODC-By）与可商用标注器重新训练。
