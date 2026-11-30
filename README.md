# 伯克希尔·哈撒韦股东大会 · 巴菲特 & 芒格问答全文

历年伯克希尔股东大会（shareholder meeting）问答环节全文合集，以巴菲特（Warren Buffett）与芒格（Charlie Munger）的发言为主。

> 站内含三个附加板块：[巴菲特历年股东信（1977–2024，48 封）](letters/index.html) · [贝佐斯致股东信（1997–2020，24 封）](bezos/index.html) · [公众号精选（35 篇）](gzh/index.html)

## 概览

- **覆盖范围**：1985、1986、1987（早期会议，Kingswell 译本）+ **1994–2025 连续 32 年**
- **总规模**：35 篇，约 **720 万字符**（corpus.json）
- **语言**：**全部 35 篇均为中文**
- **格式**：每年一个 Markdown 文件（`zh/YYYY.md`）；另提供 `corpus.json`（全量结构化语料）与 `viewer.html`（可检索阅读器）

## 目录结构

```
berkshire_meetings/
├── README.md            # 本说明
├── viewer.html          # 浏览器内可检索阅读器（搜索 + 按年浏览）
├── corpus.json          # 全量语料（year / lang / title / file / text）
├── zh/                  # 中文译本（每年一个文件）
│   ├── 1985.md … 1987.md
│   ├── 1994.md … 2025.md
└── en/
    └── 2025_brownadvisory.pdf  # 2025 来源 PDF（Brown Advisory 编辑笔记，英文）
```

## 覆盖年份与译本来源

| 年份 | 中文译本来源 |
|------|------|
| 1985 / 1986 / 1987 | Kingswell 中文译本（早期会议） |
| 1994 – 2016、2019 – 2022 | 一朵喵（wuxiaoda）中文全译本 / RanRan（pzponge）中文逐字译本 |
| 2024 | RanRan（pzponge）中文逐字译本 |
| **2017 / 2018 / 2023** | **英文逐字转录（pzponge 源）由模型逐段翻译为中文** |
| **2025** | **英文编辑笔记（wayou 源 Brown Advisory）由模型翻译为中文** |

> 1994 年起伯克希尔开始有系统、连续的会议问答转录，因此以 1994 为全集主体；1985–1987 作为早期补充。

## 数据来源与版权

- **1985–1987、1994–2024 中文逐字译本**：来自 GitHub 仓库 [`pzponge/Yestoday`](https://github.com/pzponge/Yestoday)（译者 RanRan）与 [`wuxiaoda/BRK-Annual-Meeting`](https://github.com/wuxiaoda/BRK-Annual-Meeting)（译者一朵喵）。译文版权归原作者所有，本合集仅作本地归档与检索之用。
- **2017 / 2018 / 2023**：原始英文逐字转录来自 `pzponge/Yestoday`，因无现成中文译本，由 AI 模型逐段翻译为中文（非第三方现成译本）。
- **2025**：英文编辑笔记来自 [`wayou/buffett-archive`](https://github.com/wayou/buffett-archive) 中的 `qa_2025_brownadvisory.pdf`（R. Hutchings Vernon 编辑笔记，明确标注 “Rather than a transcript, these are my edited notes”），由 AI 模型翻译为中文。
- 原始英文逐字转录的版权归属 Berkshire Hathaway / CNBC 等，请遵守其使用条款，勿用于商业用途。

## 关于翻译质量

- 2017 / 2018 / 2023 / 2025 为 **AI 模型翻译**（底本为英文），并非人工精校译本。术语已统一（浮存金、护城河、内在价值、账面价值等），发言者标签保留「巴菲特：/ 芒格：/ 贝基：」格式。
- 若对译文准确性要求较高，建议对照英文原版逐字转录（CNBC `buffett.cnbc.com`、[berkshire.memorex.ai](https://berkshire.memorex.ai)）。

## 使用方法

1. **可视化检索（推荐）**：用浏览器打开 `viewer.html` —— 左侧按年浏览，顶部搜索框可跨全部年份检索关键词（如“能力圈”“浮存金”“AI”“可口可乐”），结果可点击直达对应年份。
   - 注意：若以 `file://` 方式直接打开，`corpus.json` 可能因浏览器安全策略无法加载；此时在该目录执行 `python3 -m http.server` 后访问 `http://localhost:8000/viewer.html` 即可。
2. **单年阅读**：直接打开 `zh/YYYY.md`。
3. **程序化处理**：读取 `corpus.json`，每条记录含 `year / lang / title / file / text` 字段，便于做 NLP、检索、引用等。

## 已知缺口

- **1988–1993**：源仓库未提供任何译本，故未收录。
- **2025 年**：逐字全文至今无干净的单文件来源（中文译本分散在雪球多页、可下载 PDF 仅为编辑笔记），收录的是编辑笔记的中文翻译而非逐字转录。

## 历年股东信（letters/）

`letters/index.html` 收录 **1977–2024 共 48 封**巴菲特致股东信，逐段中英对照：

- `letters/YYYY.html`：每年一个 HTML 阅读页，英文原文与中文译文逐段对照，页顶可切换「中英对照 / 英文 / 中文」；页内可跳相邻年份或下载 PDF。
- `letters/YYYY.pdf`：每年一个 PDF，从合并版按书签拆出。
- `letters/Berkshire_Hathaway_Letters_1977-2024.pdf`：全集合并版，956 页，带逐年书签。
- 来源：英文原文取自 `berkshirehathaway.com/letters/`（1977–1997 为官网 HTML，1998–2024 为官网 PDF 文本层）。中文译文取自 [Yestoday](https://github.com/cdsunxiaoxiao/Yestoday)（1977–2023，芒格书院共读群友等译）与 [yapex/warren_buffett_wiki](https://github.com/yapex/warren_buffett_wiki)（2024）；部分年份译本本身有节选，阅读页已注明来源。
- 原始信件版权归 Berkshire Hathaway Inc. 所有；译文版权归各译者所有，仅供个人学习研究。

## 贝佐斯致股东信（bezos/）

`bezos/index.html` 收录 **1997–2020 共 24 封**贝佐斯亲笔撰写的亚马逊致股东信，英文原文（2021 年起由 Andy Jassy 接笔，不在收录范围）：

- `bezos/YYYY.html`：每年一个 HTML 阅读页，正文全文可在线浏览，页内可跳相邻年份或下载 PDF。
- `bezos/pdf/YYYY.pdf`：每年一个 PDF 原文。
- `bezos/Bezos_Shareholder_Letters_1997-2020.pdf`：全集合并版，165 页，带逐年书签。
- 来源：1997–2019 取自 amazonshareholderletters.com；2020 年取自亚马逊官方 aboutamazon.com 正文（该站未收录 2020 年 PDF）。
- 原始信件版权归 Amazon.com, Inc. 及 Jeff Bezos 所有，仅供个人学习研究。

## 阅读进度

股东信阅读页会**在本机记住你读到哪儿**：滚动位置按年份分别保存在浏览器本地存储中，下次打开同一篇自动恢复到上次位置，并显示提示条（可点「从头开始」清零）。两个板块的目录页会在卡片上标注各篇进度，并在顶部提供「继续上次阅读」入口。进度仅保存在你自己的浏览器里，不上传、不跨设备同步。
