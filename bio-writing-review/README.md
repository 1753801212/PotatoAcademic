# bio-writing-review

中文生物学论文写作与审核技能，用于 **WorkBuddy**（也兼容 Claude Code 等使用 `SKILL.md` 的 agent）。

解决的是一个具体问题：论文写完后，**读起来像报告、像 AI，而不像研究者本人写的**。它不只查机械过渡词，而是判断每句话的职能——是提供事实，还是在自我辩护、留退路、给段落盖章。

## 能做什么

三种模式，由你的请求措辞自动判定：

- **写作模式**：按正面框架起草或补写开题报告、毕业论文、期刊正文。以研究者本人身份下笔，连贯叙述，必须交代的信息逐项确认。
- **审核模式（默认只出报告）**：诊断深层问题——写作姿态、防御性表述、段落功能、术语形态、跨领域借词——并输出带位置和严重程度的问题清单。
- **改写模式**：仅在明确要求时执行，按审核报告逐条修订，不新增事实、文献或数据。

## 安装

本技能位于 PotatoAcademic 合集的 `bio-writing-review/` 子目录。把这个子目录放到 WorkBuddy 的技能目录即可：

```bash
# 先克隆整个合集
git clone https://github.com/1753801212/PotatoAcademic.git

# 再把本子目录拷到用户级技能目录（跨项目可用）
cp -R PotatoAcademic/bio-writing-review ~/.workbuddy/skills/
```

也可以直接在 GitHub 页面点 `Code → Download ZIP`，解压后把 `bio-writing-review` 文件夹放到 `~/.workbuddy/skills/`。

项目级共享则放到项目的 `.workbuddy/skills/`。装完重开对话即可。

## 怎么用

直接在对话里说需求即可，`description` 里写了触发场景，不需要发技能名。例如：

- 「按这个框架帮我写开题报告的研究意义部分」
- 「审一下这段中文论文稿件，去 AI 化检查」
- 「按报告改写这段讨论」

想精确指定时说「用 bio-writing-review」即可。

## 包含内容

```
bio-writing-review/
├── SKILL.md                       # 总优先级规则与三模式流程
├── references/
│   ├── positive-framework.md      # 正面写作框架（写作与审核共用依据）
│   ├── negative-patterns.md       # N1–N5 负面模式兜底清单
│   ├── terminology.md             # 术语形态筛查与规范核对
│   ├── base-writing-core.md       # 基础层写作规范（禁用表达、排版、三轮检查）
│   ├── reporting-guidelines.md    # ARRIVE/CONSORT/STROBE/PRISMA + P 值规范
│   └── output-format.md           # 报告与交付格式
└── scripts/
    ├── style_check.sh             # 基础风格自检（macOS/Linux，不依赖 rg）
    └── style_check.ps1            # Windows 版
```

## 边界

- 审核模式默认只诊断、不改写；改写需明确要求。
- 不编造文献、DOI、数据或"正确数值"；不确定处标"待核"。
- 与基础写作规范、文献查证类技能互补，不替代它们。

## 许可

MIT License — 可自由使用、修改、分享。
