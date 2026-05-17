# AI 项目管理骨架

一套**工具无关**的项目管理规则骨架，用于让 Claude Code / Codex / Gemini 等 AI 编程助手按统一约定管理项目：寻址、初始化、索引、模板、红线与进度记录。

根目录保留三个入口文件：

- `README.md`：给人看的项目说明。
- `AGENTS.md`：给 Codex / OpenAI 系工具看的启动指引。
- `CLAUDE.md`：给 Claude Code 看的启动指引。

具体规则、索引、环境描述和项目模板统一放在 `Project/AI_RULE/`。这个目录是 AI 项目管理控制面；业务项目默认放在 `Project/` 下的独立项目目录中。

---

## 快速使用

1. Clone 本仓库，或把整个目录放到你想作为 AI 工作区的位置。
2. 把 AI 工具的工作目录指向仓库根目录。
3. 对 AI 说：

   > 请先阅读根目录 `AGENTS.md`，然后按其中要求完成初始化。

4. AI 的预期行为：
   - 读取 `Project/AI_RULE/RULES_GLOBAL.md`
   - 读取 `Project/AI_RULE/PROJECTS_INDEX.md`
   - 读取 `Project/AI_RULE/DESC_ENV.md`
   - 读取 `Project/AI_RULE/DESC_DIR.md`
   - 读取 `Project/AI_RULE/PROJECTS_LOCAL.md`（若存在）
   - 简短汇报项目索引、运行环境与目录红线

---

## 使用示例

### 示例一：创建一个新项目

> 场景：新开一个项目叫 `aicarrox`，让 AI 在骨架内按规范开出项目文件夹。

你可以直接说：

> 我要新建一个项目 `aicarrox`，用于计划收购 OpenAI，并完成初始化。

AI 的预期行为：

- 在 `Project/AI_RULE/PROJECTS_INDEX.md` 中确认没有同名项目。
- 向你确认建议的文件夹名，例如 `20260518_aicarrox`，日期取当天真实系统日期。
- 你确认后，AI 读取 `Project/AI_RULE/_template/PROJECT.md` 和 `Project/AI_RULE/_template/PROGRESS.md`。
- AI 替换占位符后，把模板写入新项目目录。
- AI 在 `Project/AI_RULE/PROJECTS_INDEX.md` 的「活跃项目」表里追加一行项目索引。
- 后续该项目的文件操作锁定在 `Project/20260518_aicarrox/` 内。

最终目录形如：

```text
README.md
AGENTS.md
CLAUDE.md
Project/
├── AI_RULE/
│   ├── PROJECTS_INDEX.md
│   └── _template/
│       ├── PROJECT.md
│       └── PROGRESS.md
└── 20260518_aicarrox/
    ├── PROJECT.md
    └── PROGRESS.md
```

### 示例二：关联本机已有项目

> 场景：本机 `D:\Code\Web2\my-old-project` 已经有一个老项目，希望今后也按这套规则管理它，但**不把它物理迁移**到骨架目录里。

你可以直接说：

> 请把 `D:\Code\Web2\my-old-project` 关联到当前工作区作为一个外部项目，并完成初始化。

AI 的预期行为：

- 在 `Project/AI_RULE/PROJECTS_LOCAL.md` 的「外部项目」表里追加一行。
- 外部项目用绝对路径登记在 `PROJECTS_LOCAL.md`，不写入同步用的 `PROJECTS_INDEX.md`。
- 进入外部项目目录读取或创建 `PROJECT.md`，按 `Project/AI_RULE/_template/` 补齐缺失的文档骨架。
- 后续针对该项目的修改锁定在 `D:\Code\Web2\my-old-project` 内。

`PROJECTS_LOCAL.md` 中追加后形如：

```text
| `D:\Code\Web2\my-old-project` | My Old Project | 活跃 | 外部引用，受本工作区规则约束 |
```

---

## 目录结构

```text
仓库根/
├── README.md                         # 给人看的项目说明
├── AGENTS.md                         # Codex / OpenAI 系工具入口
├── CLAUDE.md                         # Claude Code 入口
└── Project/                          # AI 管理的项目工作区
    ├── AI_RULE/        # AI 项目管理控制面
    │   ├── RULES_GLOBAL.md           # 全局行为准则
    │   ├── DESC_ENV.md               # 本机环境描述
    │   ├── DESC_DIR.md               # 目录红线和工作流
    │   ├── PROJECTS_INDEX.md         # 骨架内项目索引
    │   ├── PROJECTS_LOCAL.md         # 本机外部项目索引
    │   └── _template/                # 新项目模板源
    │       ├── PROJECT.md
    │       └── PROGRESS.md
    ├── AI_PLAN/                         # 规划区，默认静默
    ├── AI_ARCHIVE/                      # 归档区，默认静默
    └── 20260518_demo/                # 示例：具体业务项目目录
        ├── PROJECT.md
        └── PROGRESS.md
```

---

## 文件职责

| 文件 / 目录 | 作用 |
|------------|------|
| `README.md` | 给人看的仓库说明和快速开始 |
| `AGENTS.md` | Codex / OpenAI 系工具入口，指向 AI 项目管理控制面 |
| `CLAUDE.md` | Claude Code 入口，指向 AI 项目管理控制面 |
| `Project/AI_RULE/RULES_GLOBAL.md` | 行为准则：语言、确认、上下文、代理、状态存储 |
| `Project/AI_RULE/DESC_ENV.md` | 当前机器环境，帮助 AI 给出正确命令 |
| `Project/AI_RULE/DESC_DIR.md` | 目录红线：寻址、静默区、新项目、模板、边界 |
| `Project/AI_RULE/PROJECTS_INDEX.md` | 跟随仓库同步的骨架内项目索引 |
| `Project/AI_RULE/PROJECTS_LOCAL.md` | 仅本机使用的外部项目索引 |
| `Project/AI_RULE/_template/` | 新项目文档模板源 |
| `Project/AI_PLAN/` | 规划区，AI 默认不主动读取 |
| `Project/AI_ARCHIVE/` | 归档区，AI 默认不主动读取 |

---

## 注意事项

- 根目录只保留面向发现和启动的 `README.md`、`AGENTS.md`、`CLAUDE.md`。
- `Project/AI_RULE/` 是 AI 项目管理控制面；除非明确更新规则、索引、环境或模板，否则不要随意修改。
- 新项目默认创建在 `Project/[YYYYMMDD]_[项目名]/`。
- 日期必须使用当天真实系统日期，不能编造。
- `Project/AI_RULE/PROJECTS_LOCAL.md` 适合记录本机绝对路径，不建议参与跨设备同步。
- 到新机器后，优先核对 `Project/AI_RULE/DESC_ENV.md`，避免 AI 按错误 shell 或版本给命令。
