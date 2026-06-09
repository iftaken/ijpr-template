# International Journal of Production Research (IJPR) LaTeX Template

[![GitHub release](https://img.shields.io/github/release/iftaken/ijpr-template/all.svg)](https://github.com/iftaken/ijpr-template/releases)
[![Compile](https://github.com/iftaken/ijpr-template/actions/workflows/compile.yml/badge.svg)](https://github.com/iftaken/ijpr-template/actions/workflows/compile.yml)

心河Paper LaTeX 模板，适配 Taylor & Francis 旗下 **International Journal of Production Research (IJPR)** 期刊格式要求。

## 关于期刊

International Journal of Production Research (IJPR) 是生产与运营管理领域的国际权威期刊，由 Taylor & Francis 出版。该期刊发表关于生产调度、智能制造、优化算法、供应链管理、质量管理、工业工程等方向的高质量研究。

- **出版商**: Taylor & Francis
- **ISSN**: 0020-7543 (Print), 1366-588X (Online)
- **官网**: https://www.tandfonline.com/toc/tprs20/current
- **范围**: 生产调度、智能制造、优化算法、供应链管理、质量管理、工业工程、运筹学

## 快速开始

### 在线编译（推荐）

点击 [Use this template](https://github.com/iftaken/ijpr-template/generate) 创建自己的论文仓库，GitHub Actions 会自动编译并在 Releases 中发布 PDF。

### 本地编译

#### 使用 Tectonic

```bash
tectonic -X compile main.tex
```

#### 使用 latexmk

```bash
latexmk -pdf main.tex
```

#### 使用 Make

```bash
make          # 编译生成 main.pdf
make clean    # 清理中间文件
```

### Docker 编译

```bash
docker run --rm --platform linux/amd64 \
  -v $(pwd):/app \
  -v ~/.cache/paper-tectonic:/root/.cache/Tectonic \
  crpi-b75iph3qtzyryyvz.cn-hangzhou.personal.cr.aliyuncs.com/paper-prod/paper-sandbox-cli:latest \
  tectonic -X compile main.tex
```

## 文件结构

```
.
├── main.tex              # 论文主文件
├── main.pdf              # 编译输出
├── references.bib        # 参考文献数据库
├── Makefile              # 编译快捷命令
├── latexmkrc             # latexmk 配置
├── init.sh               # 初始化脚本
├── .gitignore            # 排除编译产物
└── AGENTS.md             # Agent 配置
```

## 模板说明

本模板使用标准 `article` 文档类，配合 `natbib` 宏包和 APA 参考文献样式，适配 Taylor & Francis 旗下 IJPR 期刊投稿格式要求。

### 格式特点

| 设置 | 值 |
|------|-----|
| 文档类 | article（标准 LaTeX） |
| 字号 | 12pt |
| 纸张 | A4 |
| 字体 | Times New Roman（mathptmx） |
| 行距 | 双倍行距（投稿用） |
| 参考文献样式 | APA 作者-年制（natbib + apa） |
| 页边距 | 2.5 cm 四周 |

### 引用命令

- `\citet{key}`: 文本引用 — Author (Year)
- `\citep{key}`: 括号引用 — (Author, Year)
- `\bibliographystyle{apa}`: APA 参考文献格式

### 获取官方 interact.cls

Taylor & Francis 官方 `interact.cls` 文档类不可公开分发。本模板使用标准 `article` 类，格式设置参考 T&F 投稿指南。在最终投稿前，可从 Taylor & Francis Author Services 获取官方模板：

1. 访问 [Taylor & Francis Author Services](https://authorservices.taylorandfrancis.com/)
2. 下载 IJPR 专属 LaTeX 模板
3. 将 `interact.cls` 放入项目目录并调整文档类声明

## 示例内容

模板包含一篇关于「智能制造环境下考虑分时电价的多目标柔性作业车间节能调度」的示例论文，涉及：

- 柔性作业车间调度 (FJSP)
- 能源感知制造
- 混合元启发式算法 (HMO-EDA)
- 多目标优化 (NSGA-II, MOEA/D, SPEA2)
- 分时电价策略
- 分布估计算法 (EDA)
- 智能制造与工业 4.0

## 许可

本仓库所有文件采用 MIT License。
