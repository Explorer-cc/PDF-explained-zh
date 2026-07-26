# 《PDF 解析》(PDF Explained) 中文翻译版

John Whitington 所著 *PDF Explained*（O'Reilly Media, 2012，ISBN 978-1-449-31002-8）的中文翻译，逐字逐句译出，用 LaTeX 排版，图文并茂。

## 构建

需要 TeX Live（含 `ctex`、`latexmk`）。

```bash
latexmk -lualatex -outdir=build main.tex
```

产物：`build/main.pdf`（全书 107 页）。清理中间文件：

```bash
latexmk -C -outdir=build
```

> 引擎必须用 **`lualatex`**（`ctex` 经 luatexja 加载中文字体）。

## 目录结构

```
main.tex            主文件（\input 各章）
preamble.tex        共用导言区（ctex、listings、表格、超链接）
frontmatter/        标题页、版权、前言
chapters/           第 1–10 章，一章一文件
figures/chXX/       36 幅插图（按章归档）+ manifest.json + index.md
glossary.md         全局术语表
source/             原书 PDF（只读）+ 138 页提取文本
build/              LaTeX 中间产物与 main.pdf（不入库）
```

## 翻译约定

- **保留英文**：工具名、文件扩展名、PDF 操作符/键名/对象类型、代码与命令、URL。
- **需翻译**：章节标题、正文、图注描述、表头。
- **标点**：正文全角（，。：；），代码与命令周围半角；省略号用「……」。
- **代码清单**：PDF 语法用 `lstlisting`（`pdfsyntax` 语言）；清单内的中文注释经 `escapeinside={<|}{|>}` 转义，确保 LuaLaTeX 下 CJK 正确渲染。
- **插图**：原书 36 幅插图均以原始分辨率无损提取（`figures/manifest.json`），译文按原位置插入并配中文图注。

## 质量关卡

每章均通过：`latexmk -lualatex` 编译零错误 + 零缺字 + `check_env_balance`（环境配对）+ `find_backslash_before_cjk`（无中文标点前的多余反斜杠）。

## 许可

本项目代码与排版产物以 MIT 许可发布（见 `LICENSE`）。原书著作权 © 2012 John Whitington / O'Reilly Media；本译本仅供学习研究之用。
