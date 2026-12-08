# PotatoAcademic

Mr.P 的科研小工具合集。目前以 WorkBuddy 技能（`SKILL.md` 格式）为主，也放脚本、提示词和其他能省时间的东西。

## 工具清单

| 目录 | 类型 | 作用 | 说明 |
|---|---|---|---|
| [`bio-writing-review/`](bio-writing-review/) | WorkBuddy 技能 | 中文生物学论文写作与审核 | 写作 / 审核 / 改写三模式；诊断"像报告、像 AI、不像研究者本人写的"深层问题 |

后续新增工具时，在表里加一行即可。

## 通用安装方法

本仓库**不是**一个单独的 skill，而是合集。每个工具是一个独立子目录。

以 `bio-writing-review` 为例：

```bash
# 克隆合集
git clone https://github.com/1753801212/PotatoAcademic.git

# 把需要的子目录拷到 WorkBuddy 技能目录
cp -R PotatoAcademic/bio-writing-review ~/.workbuddy/skills/
```

也可以在 GitHub 页面点 `Code → Download ZIP`，解压后把对应子目录放到 `~/.workbuddy/skills/`（用户级，跨项目可用）或项目的 `.workbuddy/skills/`（项目级共享）。装完重开对话即可。

每个子目录内都有自己的 `README.md`，写明该工具的具体用法和触发语。

## 目录约定

新增 WorkBuddy 技能时，子目录至少包含：

```
skill-name/
├── SKILL.md              # 必需：frontmatter（name / description / agent_created）+ 正文
├── README.md             # 用法说明
├── references/           # 可选：按需加载的规范、模板
├── scripts/              # 可选：确定性执行的脚本
└── LICENSE               # 可选：需要单独分发时带上
```

`description` 决定触发，要把用户可能说的话写进去，别只写技能名。

## 许可

MIT License — 可自由使用、修改、分享。详见 [LICENSE](LICENSE)。
