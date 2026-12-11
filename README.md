# junyi_skills

Junyi 的技能集合，同一份内容可同时用于 Codex 和 Claude Code。每个技能放在独立目录中，可以分别维护和调用；在项目里克隆即可使用，无需安装脚本。

## 快速开始

在要操作的项目根目录执行对应命令，然后开一个新会话：

- **Codex**：
  ```bash
  git clone https://github.com/Haaareally/junyi_skills.git .agents/skills
  ```
  用 `$技能名` 调用，如 `$robot-deployment 处理当前部署项目`。
- **Claude Code**：
  ```bash
  git clone https://github.com/Haaareally/junyi_skills.git .claude/skills
  ```
  用 `/技能名` 调用，如 `/robot-deployment 处理当前部署项目`。

两份副本相互独立，分别 `git pull` 更新。更多选项和调用示例见下文[使用说明](#使用说明)。

## 目录结构

```text
junyi_skills/
├── README.md
├── .gitignore
├── model-train/
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
├── read-and-explain/
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
├── robot-deployment/
│   ├── SKILL.md
│   ├── references/
│   │   └── readme-demo.md
│   └── agents/
│       └── openai.yaml
├── survey-and-discuss/
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
└── update-codex/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

当前包含：

- [model-train](model-train/SKILL.md)：用于模型训练、续训和调参。它按数据流讲清架构与特征含义，在指定显卡上运行，管理实时进度、实验日志和检查点。
- [read-and-explain](read-and-explain/SKILL.md)：用中文讲解论文、架构和算法。首轮先讲本质、要解决的问题和核心算法，公式、推导、代码与实验细节按需逐层展开。显示名称为 `read_and_explain`，通过 `$read-and-explain` 调用。
- [robot-deployment](robot-deployment/SKILL.md)：机器人部署项目的中文进度说明、`LOG.md` 日志、文件管理、模型任务匹配、严重风险警告、安全终止与完整任务程序交付规则。
- [survey-and-discuss](survey-and-discuss/SKILL.md)：目标明确时聚焦检索，开放构思时跨方向探索；审核证据后逐项讲清具体方法、核心机制与改进，首轮讲到本质、核心流程和为什么有效，细节按需展开，再横向比较并独立讨论。
- [update-codex](update-codex/SKILL.md)：用于更新 Codex CLI 和共享后台，排查升级后模型缺失，并从默认交互界面的 `/model` 和 `/status` 验收。

## 使用说明

### Codex

在要操作的项目根目录执行：

```bash
git clone https://github.com/Haaareally/junyi_skills.git .agents/skills
```

Git 会自动创建目录。如果项目已经有 `.agents/skills/`，将本集合克隆到它下面，保留其他技能：

```bash
git clone https://github.com/Haaareally/junyi_skills.git .agents/skills/junyi_skills
```

这两种位置都已验证能被 Codex 识别。在该项目中开始新会话，通过技能名调用：

```text
$robot-deployment 按照这个技能的规则处理当前机器人部署项目。
```

也可以在已安装技能的机器人项目根目录，从终端发起 README 更新。

```bash
codex '$robot-deployment 根据当前项目的真实入口更新 README，用终端演示怎么启动服务、调整常用参数、确认就绪、调用主要功能和停止服务。'
```

阅读论文或代码时，可以这样调用：

```text
$read-and-explain 帮我读懂这篇论文，按输入到输出的顺序讲清架构，并结合仓库中的核心代码和必要公式解释。
```

调研方向或探讨想法时，可以这样调用：

```text
$survey-and-discuss 我想探索这个方向，请适度跨领域检索，逐项讲清重点工作要做什么、具体怎么做、为什么这样设计、改进了什么，最后简述效果，再讨论下一步值得验证什么。
```

Codex 会先了解各技能的名称、简介和位置，选中某个技能后再读取其完整规则；不会因为放在同一仓库就把所有技能正文一并加载。简介应简短，并明确适用任务。详见 [官方技能说明](https://learn.chatgpt.com/docs/build-skills)。

准备训练项目时，可以直接从方案讨论开始。

```text
$model-train 根据当前项目讲清模型怎样从输入学到目标，整理训练入口、验证指标和调参方案。到需要启动训练时，先确认我给出的 GPU ID。
```

升级后找不到模型时，可以先做只读排查。

```text
$update-codex 帮我检查升级后默认 /model 菜单为什么缺少目标模型。先核对 CLI、后台和登录状态，暂不重启。
```

### Claude Code

在要操作的项目根目录克隆一份到 `.claude/skills`，它和 `.agents/skills` 是两份独立的副本，互不依赖：

```bash
git clone https://github.com/Haaareally/junyi_skills.git .claude/skills
```

技能目录必须直接位于 `.claude/skills/` 下。Claude Code 不识别 `.claude/skills/junyi_skills/<技能>/` 这种多一层的结构，因此不要使用上面 Codex 的子目录方式。

从项目根目录启动 Claude Code，用 `/技能名` 调用，斜杠后面的文字会作为本次要求传给技能：

```text
/robot-deployment 按照这个技能的规则处理当前机器人部署项目。
```

其他技能同理，把上面 Codex 示例中的 `$` 换成 `/` 即可。不输入命令时，Claude 也会根据 `description` 判断是否自动使用某个技能；`update-codex` 设置了 `disable-model-invocation: true`，只能手动调用。

Claude Code 同样只在会话开始时读取各技能的名称和简介，选中某个技能后再读取完整规则。它不读取 `agents/openai.yaml`；`disable-model-invocation` 等字段只对 Claude Code 生效。详见 [Claude Code 技能说明](https://code.claude.com/docs/en/skills)。

## 更新与新增技能

在项目根目录分别更新两份副本：

```bash
git -C .agents/skills pull --ff-only
git -C .claude/skills pull --ff-only
```

如果 Codex 使用子目录方式，将第一条命令中的路径改为 `.agents/skills/junyi_skills`。更新后开始新的 Codex 或 Claude Code 会话。

新增技能时，在本仓库根目录创建独立文件夹，并写入带有 `name` 和 `description` 的 `SKILL.md`。文件夹和技能名称保持一致，使用小写字母、数字和连字符。需要时再增加 `agents/openai.yaml`（Codex 的界面信息）、Claude Code 专用的 frontmatter 字段、参考资料或脚本，不创建空占位目录。

如果已经克隆过旧版 `robot_deployment`，先保存本地改动，再按上述集合结构迁移；迁移后保留一份有效的 `robot-deployment` 技能，避免重复发现。不要覆盖已有目录或直接删除尚未保存的文件。
