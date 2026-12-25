# Skills

Agent 技能集合，每个 Skill 封装一个高频工作流。

## 使用方法

Agent 会根据用户输入自动匹配 Skill，也可直接调用：

| Skill | 触发词 | 用途 |
|-------|--------|------|
| [devops-audit](skills/devops-audit/SKILL.md) | "审查"、"review" | 流程审查 |

十条装在 `~/.agents/skills/`，本目录不再保留：`design-review`、`execute-collect`、`language-govern`、`think-reflect`、`product-collect`、`product-organize` 六条随 `qtfounder` CLI 发布（正文在 `apps/qtfounder/src/cli/skills/`），`write-express`、`write-review` 随 `write` 命令迁 qtcloud-write，`code-reflect`、`code-review` 随 `code` 命令迁 qtcloud-code（各在所属仓 `src/cli/skills/`），由所属 CLI 发布。

`git-commit`、`git-submodule`、`devops-release` 三条迁 qtcloud-github 仓（`assets/skills/`），改名 `qtcloud-github-commit`、`qtcloud-github-submodule`、`qtcloud-github-release`。

## 目录结构

```
.agents/
└── skills/
    └── devops-audit/
        └── SKILL.md
```

每个 Skill 包含 `SKILL.md`（YAML Frontmatter + Markdown 正文）和可选的 `scripts/`、`references/`、`assets/` 目录。

## 新建 Skill

```bash
mkdir -p .agents/skills/<name>
# 编辑 .agents/skills/<name>/SKILL.md
```

详见 [CONTRIBUTING.md](../CONTRIBUTING.md)。
