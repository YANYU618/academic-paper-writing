# academic-paper-writing

通用科研论文写作辅助 Skill，面向科研工作者提供覆盖论文全流程的写作、润色、自查与投稿支持，适用于中英文期刊、会议论文与学位论文。

## 核心能力

- **全流程写作支持**：覆盖大纲规划（IMRaD）、主题式文献综述、摘要/引言/方法/结果/讨论/结论分节起草与格式整理（Markdown / LaTeX / Word）。
- **去 AI 味与修改力度分级**：支持**轻度润色（Light Edit）**与**深度改写（Deep Revision）**两档力度，规避中英文高频 AI 套话，保持自然克制的学术语体并附带修改说明。
- **图表与统计报告规范**：强化图表标题（Caption）自解释性、正文与图表数据一致性，以及精确 p 值、效应量与置信区间的规范呈现。
- **模拟审稿人投稿前自查**：内置投稿前核查清单，从同行评议视角按 Major / Minor Comments 分级指出逻辑与方法漏洞。
- **可复用投稿模板**：提供中英文逐条审稿回复（Point-by-Point Rebuttal）与投稿信（Cover Letter）标准模板。
- **学术诚信红线**：严禁编造文献、DOI、样本量或实验指标，缺失信息一律以显式占位符标注。

## 目录结构

```text
academic-paper-writing/
├── README.md
├── SKILL.md
└── references/
    ├── rebuttal-cover-letter-templates.md
    └── review-checklist.md
```

## 快速上传到 GitHub

1. 在 GitHub 上新建一个仓库（例如 `academic-paper-writing`）。
2. 解压本压缩包，进入 `academic-paper-writing/` 目录后执行：

```bash
git init
git add .
git commit -m "Add academic-paper-writing skill"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<你的仓库名>.git
git push -u origin main
```

也可以直接在 GitHub 仓库页面点击 **Add file -> Upload files**，将解压后的 `README.md`、`SKILL.md` 和 `references/` 文件夹拖拽上传。

## 示例用法

- “帮我对这段英文摘要做深度改写并去 AI 味，保留所有统计指标，附带修改说明。”
- “请以顶刊审稿人视角自查这段方法和结果部分，按 Major / Minor Comments 列出问题。”
- “这是审稿人的 3 条意见和我的补充实验结果，帮我起草英文逐条 Rebuttal。”
