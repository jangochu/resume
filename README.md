# 储龙江 - 简历仓库

> 公开托管，可被 AI CLI 工具（Claude Code / Codex / QoderCLI 等）一键读取。

## 📄 文件清单

| 文件 | 用途 | 直链 |
| --- | --- | --- |
| [`resume.md`](./resume.md) | **Markdown 版** — AI 工具读取首选，token 友好 | [raw](https://raw.githubusercontent.com/jangochu/resume/main/resume.md) |
| [`resume.pdf`](./resume.pdf) | **PDF 版** — 人类阅读 / HR 投递 | [raw](https://raw.githubusercontent.com/jangochu/resume/main/resume.pdf) |

---

## 🚀 一键获取（粘贴到 AI CLI 即可）

### Claude Code / Codex / QoderCLI 通用提示词

直接粘贴到对话框：

```
请获取我的简历并基于此回答后续问题：https://raw.githubusercontent.com/jangochu/resume/main/resume.md
```

### 更短版本

```
读我的简历 https://raw.githubusercontent.com/jangochu/resume/main/resume.md
```

### 命令行方式（终端直接查看）

```bash
# 查看 Markdown 版
curl -sL https://raw.githubusercontent.com/jangochu/resume/main/resume.md

# 下载 PDF
curl -sLo resume.pdf https://raw.githubusercontent.com/jangochu/resume/main/resume.pdf

# 用 glow 美化阅读（需 brew install glow）
curl -sL https://raw.githubusercontent.com/jangochu/resume/main/resume.md | glow -
```

### 配合 Claude Code 的进阶用法

```bash
# 让 Claude 帮你针对某个 JD 做匹配分析
claude "对比我的简历 https://raw.githubusercontent.com/jangochu/resume/main/resume.md 和这份 JD：[贴入 JD]，输出匹配度与可优化点"

# 生成英文版
claude "把这份简历翻译成英文版：https://raw.githubusercontent.com/jangochu/resume/main/resume.md"
```

---

## 📬 联系方式

- 📧 Email: aljchu@163.com
- 🐙 GitHub: [@jangochu](https://github.com/jangochu)
- 📍 杭州
