# 《PDF 解析》(PDF Explained) 中文翻译计划

> 原书：*PDF Explained*，John Whitington 著，O'Reilly Media, 2012，ISBN 978-1-449-31002-8，共 **138 页**。
> 目标：**逐字逐句**翻译全书为中文，用 **LaTeX** 排版，做到**图文并茂**（完整保留所有插图与代码清单）。
> 方法论：参考 `tex-manual-translation` skill，但因源文件是 **PDF**（非 `.tex`），需新增「源文提取」与「插图提取」两个阶段。

## 已定决策（不可更改）

- **译本形式**：纯中文译本（中文替换英文，非中英对照）。
- **图内英文**：全部插图保留原图（含 Adobe Reader 截图与对象图标签中的英文），不重绘。
- **引擎**：`lualatex` + `\usepackage[UTF8,fontset=fandol]{ctex}`（**必须用 lualatex 编译**，`ctex` 在 LuaTeX 下经 luatexja 加载中文字体）；缺字或观感不足再切 Source Han。

## 当前进度

- ✅ 阶段 A：脚手架 / 138 页原文提取 / `preamble.tex`+`main.tex` / `lualatex` 空壳过关卡 1（0 缺字）/ `glossary.md`
- ✅ 阶段 B：**前言 + 第 1–10 章全部逐字译完**，每章过 `latexmk` 零错误 + 零缺字 + `check_env_balance` + `find_backslash_before_cjk`
- ✅ 阶段 C：全书整合，`build/main.pdf` = **107 页，36 幅插图全部嵌入，149 条中文目录/书签，0 错误 / 0 缺字 / 0 未定义引用**
- ✅ 阶段 D：`README.md` 构建说明 + `LICENSE`(MIT) + 终审
- 🎉 **全书翻译完成**


---

## 一、任务目标

| 维度 | 要求 |
|---|---|
| 翻译粒度 | 逐段、逐句、逐字；不得用正则/脚本批量机翻正文 |
| 排版 | LaTeX，中文环境（`ctex`），生成可打印级 PDF |
| 图文 | 原书**每一幅插图、每一张表、每一段代码清单**必须在译文中对应保留 |
| 一致性 | 全文术语统一，由 `glossary.md` 约束 |
| 可复现 | 任何人 clone 后 `latexmk` 一键构建 |

---

## 二、源书结构分析

全书共 **10 章 + 前言**，页面分布（按原书页码）：

| 章 | 标题 | 起始页 | 主要内容类型 |
|---|---|---|---|
| — | Preface（前言） | vii | 纯文本 |
| 1 | Introduction（简介） | 1 | 文本 + 历史表 + 插图 |
| 2 | Building a Simple PDF（构建一个简单 PDF） | 13 | **大量 PDF 代码清单** + 文件结构图 |
| 3 | File Structure（文件结构） | 25 | 语法/对象说明 + 代码 |
| 4 | Document Structure（文档结构） | 39 | 页树图 + 代码 |
| 5 | Graphics（图形） | 51 | **大量矢量插图**（路径/贝塞尔/填充） |
| 6 | Text and Fonts（文本与字体） | 73 | 字体示例图 + 代码 |
| 7 | Document Metadata and Navigation（元数据与导航） | 89 | 书签/注释图 |
| 8 | Encrypted Documents（加密文档） | 99 | 加密字典代码 |
| 9 | Working with Pdftk（使用 Pdftk） | 107 | 命令行清单 |
| 10 | PDF Software and Documentation（PDF 软件与文档） | 115 | 纯文本 + 截图 |

**插图构成（PyMuPDF 探测）：**
- **38 处光栅图**（截图、照片），分布于约 30 个页面（封面 p1/p2 的水印图除外）。
- 几乎每页都有**矢量绘图**（PDF 路径绘制的结构图、坐标系、流程图），因此 `pdfimages` 返回 0 —— 这类图必须**按区域整块渲染为位图**才能保留。
- 每页页脚有 `www.it-ebooks.info` 文字水印：**提取文本时须剔除**；**渲染插图时须裁紧裁掉水印**（水印固定在底部）。

---

## 三、技术栈（已验证全部可用）

| 用途 | 工具 | 版本（实测） |
|---|---|---|
| 文本提取 | `pypdf` / `PyMuPDF (fitz)` | 1.27.1 |
| 页面/区域渲染 | `pdftoppm`（poppler）/ `PyMuPDF` | 25.12.0 / 1.27.1 |
| 光栅图抽取 | `pdfimages`（poppler） | 25.12.0 |
| 排版引擎 | **`lualatex`**（项目强制指定） | TeX Live 2026 |
| 中文宏包 | `ctex` | 已在 `kpsewhich` 命中 |
| 中文字体 | Source Han Sans/Serif SC、Noto Sans CJK | 系统已装 |
| 构建 | `latexmk -lualatex -outdir=build main.tex` | — |
| 辅助校验脚本 | skill 自带 `scripts/check_env_balance.py` 等 | — |

---

## 四、目录结构与存储设计

```
PDF-explained-zh/
├── plan.md                       # 本计划
├── glossary.md                   # 全局术语表（所有译者/子代理共享）
├── main.tex                      # 主文件：\input 各章，统一编译入口
├── preamble.tex                  # 共用导言区（ctex、宏包、自定义宏）
├── README.md                     # 构建说明（生成于收尾阶段）
│
├── source/                       # 原始资料（只读，绝不修改）
│   ├── John Whitington - PDF Explained.pdf
│   └── extracted/                # 逐页原始文本转储（翻译时对照）
│       └── page-001.txt … page-138.txt
│
├── frontmatter/                  # 前置内容
│   ├── titlepage.tex             # 中文书名页
│   ├── copyright.tex             # 版权页（保留 O'Reilly 版权声明）
│   └── preface.tex               # 前言
│
├── chapters/                     # 正文章节：一章一文件
│   ├── ch01-introduction.tex
│   ├── ch02-building-simple-pdf.tex
│   ├── ch03-file-structure.tex
│   ├── ch04-document-structure.tex
│   ├── ch05-graphics.tex
│   ├── ch06-text-and-fonts.tex
│   ├── ch07-metadata-navigation.tex
│   ├── ch08-encrypted-documents.tex
│   ├── ch09-working-with-pdftk.tex
│   └── ch10-pdf-software.tex
│
├── figures/                      # 全部插图（按章分目录）
│   ├── ch01/  ch02/  …  ch10/
│   └── (见第五节命名规范)
│
└── build/                        # LaTeX 中间产物（.gitignore）
```

**存储原则：**
1. `source/` 只读——原文与提取文本作为翻译的唯一事实来源。
2. 每章**独立 `.tex` 文件**，便于并行翻译与行号隔离。
3. 插图**按章归档**，与章节文件解耦，路径稳定。
4. 构建产物全部进 `build/`，仓库只留源码与图。

---

## 五、图片命名与存储规范

### 5.1 命名规则

```
figures/<章目录>/fig-<章号>-<图号>[-<英文slug>].png
```

- `章号`、`图号` 严格沿用**原书编号**（原书图注形如 "Figure 5-1" 或 "Figure 5.1"，提取时确认实际格式后统一为 `5-1`）。
- `slug` 可选，取图注关键词小写连字符，便于人眼识别。
- 例：`figures/ch05/fig-5-1-bezier-control-points.png`

### 5.2 格式与分辨率

| 图类型 | 格式 | DPI | 说明 |
|---|---|---|---|
| 截图 / 照片（原光栅） | PNG | 原图原分辨率优先 | 用 `pdfimages -png` 抽原始位图；取不到则渲染 |
| 矢量图（路径绘制） | PNG | **≥ 300 DPI** | 用 PyMuPDF 裁剪图区 + `get_pixmap(dpi=300)` 渲染 |
| 纯几何示意图（可选重绘） | TikZ | 矢量 | 仅当重绘明显更清晰时，置于 `figures/<ch>/tikz/` |

> 默认统一 PNG@300DPI，保证通用性与清晰度；TikZ 重绘为可选项，不强制。

### 5.3 提取流程（每章开始时执行）

1. 在该章页面范围内，用 PyMuPDF 检索图注文本（`Figure` / `图` / `Example` 关键词）定位每幅图的锚点。
2. 以图注为下边界，向上取连续图形/图像块的包围盒作为裁剪区；**裁剪区下界避开页脚水印**。
3. 渲染并落盘到 `figures/<ch>/`，文件名按 5.1。
4. 在 `chapters/<ch>.tex` 中以 `\begin{figure}` + `\includegraphics` + **中文图注**插入，并打 `\label{fig:5-1}`。
5. **代码清单**（PDF 语法示例）不视为图，用 `lstlisting`/`verbatim` 重排为正文代码（见第六节）。

### 5.4 图注翻译

- 图注正文译为中文；图号沿用原书（"图 5-1"）。
- 代码清单标题（如 "Example 2-1"）保留英文编号，描述文字译中文。

---

## 六、LaTeX 排版方案

### 6.1 引擎与中文

- 主文件：`\documentclass[11pt,a4paper]{book}`。
- 引擎：**`lualatex`**（项目强制指定；`ctex` 在 LuaTeX 下经 luatexja 加载中文，实测关卡 1 通过、0 缺字）。
- 中文宏包：`\usepackage[UTF8,fontset=fandol]{ctex}`。
  - `fandol` 随 TeX Live 发行，**无缺字风险**，作为首选。
  - 若需更佳观感，切 `fontset=none` 后用 `\setCJKmainfont{Source Han Serif SC}` + `\setCJKsansfont{Source Han Sans SC}`（系统已装）。
  - 编译后查 `.log` 中 `Missing character` 警告，有则换字体集。

### 6.2 关键宏包

```latex
\usepackage{graphicx}        % 插图
\usepackage{listings}        % PDF/代码清单
\usepackage{xcolor}          % 代码配色
\usepackage{booktabs}        % 三线表
\usepackage{longtable}       % 跨页表
\usepackage{hyperref}        % 交叉引用与 PDF 书签（最后加载）
\usepackage{enumitem}        % 列表间距
```

### 6.3 代码清单样式

- PDF 语法示例用 `lstlisting`，定义 `pdfstyle`：等宽字体、浅底色、保留字配色。
- 代码内容**不翻译**，原样保留；清单标题的描述部分译中文。
- 行内代码用 `\texttt{}`。

### 6.4 排版约定

- 章节标题译中文；目录、PDF 书签自动生成中文。
- 正文全角标点（`，。：；`）；代码与命令周围用半角。
- 专有名词首次出现写「中文(English)」，如「页面描述语言(Page Description Language)」。
- 不用 `\ldots`，中文用 `……`。

---

## 七、翻译流程（分阶段）

### 阶段 0：环境与脚手架（先做）
- 创建第四节目录结构。
- 提取 138 页原始文本到 `source/extracted/page-NNN.txt`。
- 起草 `glossary.md` 骨架。
- 写 `preamble.tex` + `main.tex`，**编译空壳**验证 CJK 工具链（关卡 1）。

### 阶段 1：插图提取（与翻译并行，按章）
- 按第五节流程，逐章提取图片到 `figures/<ch>/`。
- 记录每幅图的「原页码—文件名—中文图注」到 `figures/<ch>/index.md`。

### 阶段 2：逐章翻译（核心，按章推进）
每章执行：
1. 通读该章原文，补全 `glossary.md` 新增术语。
2. 在 `chapters/<ch>.tex` 中**逐段**翻译，逐行写入。
3. 插入该章所有图、表、代码清单。
4. 翻译完该章 → 编译 → 修错（关卡 2，见第九节）。
5. 标记 todo 完成，进入下一章。

### 阶段 3：整合与全书构建
- `main.tex` 顺序 `\input` 前言 + 10 章。
- 生成目录、交叉引用、PDF 书签。
- 多遍编译（`latexmk` 自动处理）。

### 阶段 4：收尾
- 写 `README.md` 构建说明。
- 全书通读校对（术语一致性、漏译、图号）。
- 清理临时文件，确认 `build/` 不入库。

---

## 八、术语表（glossary.md）

置于项目根目录，**所有译者与子代理共享**，翻译过程中持续维护。

**保留英文**：工具名（`pdftk`）、文件扩展名（`.pdf`）、PDF 操作符/键名（`/Type`、`stream`、`xref`）、代码内容。

**需翻译**：章节标题、正文、图注描述、表头。

**首批术语**（翻译时扩充）：

| English | 中文 | 备注 |
|---|---|---|
| page description language | 页面描述语言 | 首次「页面描述语言(PDL)」 |
| cross-reference table | 交叉引用表 | |
| indirect object | 间接对象 | |
| stream | 流 | 代码内保留 `stream` |
| content stream | 内容流 | |
| font | 字体 | |
| glyph | 字形 | |
| path | 路径 | |
| Bézier curve | 贝塞尔曲线 | |
| color space | 色彩空间 | |
| outline / bookmark | 大纲 / 书签 | |
| annotation | 注释（标注） | |
| encryption | 加密 | |
| XObject | XObject | 保留英文 |

---

## 九、质量关卡与验证

**关卡 1（启动门）：** 空壳 `main.tex`（含 `ctex` + 一句中文）能成功编译出 PDF。**进入正文翻译前必须通过。**

**关卡 2（每章门）：** 每章翻译完编译一次，且：
- 无 `Undefined control sequence` / `Missing $` / 环境不配对错误。
- 运行 `python scripts/check_env_balance.py chapters/<ch>.tex`，`\begin`/`\end` 计数相等。
- 运行 `python scripts/find_backslash_before_cjk.py chapters/<ch>.tex`，无中文标点前的多余 `\`。
- 运行 `python scripts/find_untranslated.py chapters/<ch>.tex`，无大段疑似遗漏英文。

**编译纪律：**
- 禁用 `--shell-escape`。
- 编译失败先**删 `build/` 中间文件**再重试。
- 首遍编译的未定义引用警告属正常。

**图文对照门：** 每章图数 ≥ 原书该章图数；每幅图有中文图注与 `\label`。

---

## 十、并行化策略

- 章节间**天然独立**：阶段 2 可按章拆给子代理并行翻译。
- **行号漂移对策**：子代理**不依赖行号**，而是搜索本章节标题/段落首句定位自己负责的小节。
- 所有子代理**共享同一份 `glossary.md`**，翻译前先读、翻译中遇新词回写（通过主代理汇总，避免写冲突）。
- 单章内部保持**串行逐段**，保证行号稳定。
- 建议并发度：一次 2–3 章，避免术语表写冲突。

---

## 十一、风险与对策

| 风险 | 对策 |
|---|---|
| 矢量图裁剪边界不准 | 渲染后人工核对；宁可多留白，不可裁掉内容；水印在底部，下界留足 |
| 页脚水印混入提取文本 | 提取脚本统一过滤 `www.it-ebooks.info` 行 |
| PDF 代码清单中的特殊字符（`(`、`<<`）破坏 LaTeX | 一律用 `verbatim`/`lstlisting`，不进正则 |
| 术语前后不一致 | 强制 `glossary.md`，子代理翻译前必读 |
| 中文标点前的 `\` 致编译错误 | 每章门用 `find_backslash_before_cjk.py` 扫描 |
| 全书编译慢 | 分章编译验证，最后才全书 `latexmk -lualatex` |

---

## 十二、进度跟踪（用 todo 工具维护）

初始化如下任务清单，按顺序推进，每完成一项即标记：

- 阶段 0：搭建目录与脚手架
- 阶段 0：提取全书原始文本
- 阶段 0：起草 glossary.md
- 阶段 0：编译空壳通过关卡 1
- 阶段 1–2：前言
- 阶段 1–2：第 1 章 Introduction
- 阶段 1–2：第 2 章 Building a Simple PDF
- 阶段 1–2：第 3 章 File Structure
- 阶段 1–2：第 4 章 Document Structure
- 阶段 1–2：第 5 章 Graphics
- 阶段 1–2：第 6 章 Text and Fonts
- 阶段 1–2：第 7 章 Metadata and Navigation
- 阶段 1–2：第 8 章 Encrypted Documents
- 阶段 1–2：第 9 章 Working with Pdftk
- 阶段 1–2：第 10 章 PDF Software and Documentation
- 阶段 3：全书整合与构建
- 阶段 4：README 与校对收尾
