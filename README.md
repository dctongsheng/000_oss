# 000_oss 开源参考仓库库

> 本文件由 `oss index` 根据 `repos.json` 自动生成，请勿手动编辑。

按功能分类存放只读的 GitHub 开源项目，其他项目通过 `.refs/` 软链接引用。约定见 [AGENTS.md](AGENTS.md)。

## 工作方式

```text
~/xm26/000_oss/                 # 本仓库：git 只跟踪元数据和脚本
├── repos.json                  # 唯一数据源：分类定义 + 仓库清单
├── README.md                   # 由 oss 自动生成（本文件）
├── AGENTS.md                   # 约定，写给 Agent 看
├── bin/oss                     # 管理脚本
├── skill/oss/SKILL.md          # 给其他 AI 用的 Agent Skill，oss skill install 软链接到各 AI 的 skills 目录
├── repos/<分类>/<仓库名>/       # 克隆下来的仓库，只读，不进 git
└── study/<仓库名>/              # 分析和学习笔记，可自由编辑，不进 git

~/xm26/<某个项目>/
└── .refs/<仓库名> -> ~/xm26/000_oss/repos/<分类>/<仓库名>    # 绝对路径软链接，被 git 忽略
```

- 每个开源仓库只克隆一份，所有项目共享，所以参考仓库**只读**，不要通过软链接修改代码。
- 每个仓库只放在一个主分类下，其他归属写进标签。
- `add`、`update`、`move`、`restore`、`index` 执行后会自动把 `repos.json` 和 `README.md` 提交到本地 git（只提交这两个文件，不带上其他改动）；加 `--no-commit` 可跳过。

## 安装

依赖：git、Python 3.9+（只用标准库）。

```bash
git clone <000_oss 仓库地址> ~/xm26/000_oss       # 路径固定，软链接都用绝对路径指向这里
ln -s ~/xm26/000_oss/bin/oss ~/.local/bin/oss     # ~/.local/bin 需在 PATH 中
mkdir -p ~/.config/git && echo '.refs/' >> ~/.config/git/ignore
oss restore                                       # 按 repos.json 克隆全部仓库，并建好分类目录
oss skill install                                 # 让各个 AI 都能用上 oss（见下文“给其他 AI 使用”）
oss --version
```

## 使用

### 查看仓库

```bash
oss list                    # 按分类列出全部仓库，别名 oss ls
oss list memory             # 只看某个分类
oss list --tag rag          # 按标签筛选
oss cats                    # 列出分类及各自的仓库数
```

```text
personal_agent（1）
  linger  2026-12-04  一句话说明  #标签
共 1 个仓库
```

登记了但磁盘上没有的仓库会标 `[缺失]`，运行 `oss restore` 重建。

### 添加仓库

```bash
oss add owner/repo memory --desc "一句话说明" --tags rag,graph
oss add https://github.com/owner/huge-repo database --shallow   # 超大仓库用浅克隆
```

- 默认 `git clone --filter=blob:none`：提交历史完整，文件内容按需下载。
- 目录名默认用仓库名；撞名时自动改为 `仓库名__作者`，也可用 `--name` 指定。
- 分类拿不准就放 `_inbox`，之后用 `oss move` 归类。

### 在项目中引用

```bash
cd ~/xm26/001_many_agents/16_luxi
oss link linger             # 生成 <项目 git 根目录>/.refs/linger
oss link linger --as lg     # 自定义软链接名
oss unlink lg               # 删除软链接（写仓库名也行），.refs/ 空了会一并删除
```

- 在项目任意子目录执行都行：软链接总是建在项目的 git 根目录，不是 git 仓库时建在当前目录。
- 第一次链接时会自动在项目 `.gitignore` 中加入 `.refs/`。

需要修改参考代码时用 `oss copy`，导出一份不带 `.git` 的独立副本，副本归项目自己管、进项目 git：

```bash
oss copy linger             # 导出到 <项目 git 根目录>/vendor/linger
oss copy linger --as lg     # 导出到 <项目根>/vendor/lg
oss copy linger .           # 已存在的目录或以 / 结尾：放到其中，得到 ./linger
oss copy linger lib/mylinger    # 不存在的路径：就是副本目录本身，父目录自动创建
```

- 内容是仓库 HEAD 的已跟踪文件（`git archive`），不含 `.git` 和未跟踪文件；`blob:none` 克隆首次导出可能需要联网下载文件内容。
- 目标已存在时拒绝，不会覆盖。
- link 只读、所有项目共享一份；copy 是项目私有副本，可以随意改，但不会随 `oss update` 更新。

`.refs/` 被 git 忽略，`rg` 默认会跳过它，搜索参考代码时要显式指定路径：

```bash
rg "关键词" .refs/linger    # 搜某一个参考仓库
rg -L "关键词" .refs        # 搜项目引用的全部参考仓库（-L 跟随软链接）
```

### 查看软链接情况

```bash
ls -la .refs                # 当前项目链接了哪些仓库，即时返回
oss usage                   # 扫描 ~/xm26：每个仓库被哪些项目引用，哪些没被引用
oss usage linger            # 只看某个仓库被哪些项目引用
oss doctor                  # 找出失效的软链接等问题
```

```text
linger (personal_agent)：1 处引用
  /Users/biws01/xm26/001_many_agents/16_luxi/.refs/linger
未被引用：mem0, graphiti
```

`usage`、`doctor`、`move` 需要扫描整个 `~/xm26`（已跳过 `node_modules`、构建产物等目录），每次大约 5～10 秒。

### 更新

```bash
oss update linger           # git pull --ff-only，回写同步 commit 与日期
oss update --all
```

只做快进更新，不会定时自动拉取。仓库有本地改动（违反只读约定）时会拒绝更新。

### 整理与维护

```bash
oss move linger agent_core  # 换分类，并修复 ~/xm26 下所有指向它的软链接
oss doctor                  # 检查失效链接、本地改动、非默认分支、索引与磁盘是否一致
oss restore                 # 按 repos.json 克隆所有缺失的仓库
oss index                   # 手动改过 repos.json 后重新生成本文件
```

### 给其他 AI 使用

`skill/oss/SKILL.md` 是通用格式的 Agent Skill，告诉 AI 什么时候用 oss、怎么 link / copy / 搜索、哪些操作禁止。用软链接装进各个 AI 的 skills 目录，任何项目里的 AI 都能按需加载：

```bash
oss skill install           # 装到 ~/.agents、~/.claude、~/.cursor、~/.codex、~/.gemini 下的 skills/oss（只装已存在的 AI）
oss skill install --to DIR  # 装到其他 AI 的 skills 目录，可重复 --to
oss skill status            # 查看各目录的安装情况（不带参数时也是 status）
oss skill uninstall         # 只删除指向本仓库的 oss 软链接
```

已有同名文件或指向别处的 `oss` 时拒绝覆盖。改 `SKILL.md` 后无需重装，软链接直接生效。

- **补简介和标签：** 编辑 `repos.json` 中对应条目的 `description`、`tags`，然后运行 `oss index`。
- **分类：** `oss cats` 列出分类及各自的仓库数；`oss addcat skills "Agent Skills 与能力包"` 新增分类（小写 snake_case，排在 `_inbox` 之前，自动建目录）。攒到约 3 个仓库再开新分类。
- **删除仓库：** 为避免误删，没有专门命令。先用 `oss usage <仓库>` 确认没有项目在用，再删掉目录和 `repos.json` 中的条目，最后运行 `oss index` 和 `oss doctor`。

## 常见问题

- **项目挪了位置，软链接会失效吗？** 不会。软链接用绝对路径指向 `000_oss`，项目放哪都行。反过来，`000_oss` 以及其中的分类和仓库目录不能手动移动或改名，换分类请用 `oss move`。
- **软链接失效了怎么办？** 运行 `oss doctor` 找出来。仓库目录丢了就用 `oss restore` 重建；仓库已不再登记就用 `oss unlink` 删掉链接。
- **`oss update` 拒绝更新？** 说明仓库里有本地改动。用 `git -C ~/xm26/000_oss/repos/<分类>/<仓库> status` 查看，确认不需要后用 `git -C <同一路径> checkout -- .` 丢弃。
- **需要修改参考代码？** 不要在这里改。用 `oss copy <仓库>` 复制一份到项目里改，或者 fork 一份放在项目里。

## 索引

共 19 个仓库。

| 分类 | 数量 | 说明 |
|---|---|---|
| [personal_agent](#personal_agent) | 4 | 有身份、记忆、陪伴属性的个人 Agent |
| [agent_core](#agent_core) | 2 | Agent 框架、运行时、SDK、编码 Agent |
| [memory](#memory) | 3 | 记忆系统、RAG、上下文管理 |
| [database](#database) | 0 | 数据库、向量库、存储 |
| [multi_agent](#multi_agent) | 2 | 多 Agent 编排与调度 |
| [agent_ui](#agent_ui) | 0 | Agent 的桌面端、Web 端与会话可视化工具 |
| [skills](#skills) | 1 | Agent skills 能力包 |
| [infra](#infra) | 3 | 推理引擎、服务框架 |
| [base](#base) | 4 |  |
| [_inbox](#_inbox) | 0 | 刚克隆、还没想好放哪的仓库，定期清理 |

### personal_agent

有身份、记忆、陪伴属性的个人 Agent

| 仓库 | 简介 | 标签 | 同步 |
|---|---|---|---|
| [linger](https://github.com/simplexai-labs/linger) |  |  | 2026-12-18 `0db13c7f` |
| [Mika](https://github.com/wangzan101/Mika) |  |  | 2026-12-18 `48467477a` |
| [OpenBot](https://github.com/CopilotKit/OpenBot) |  |  | 2026-12-18 `e0fd8e725` |
| [OpenMausBot](https://github.com/milind-soni/OpenMausBot) |  |  | 2026-12-18 `bb2e2eed4` |

### agent_core

Agent 框架、运行时、SDK、编码 Agent

| 仓库 | 简介 | 标签 | 同步 |
|---|---|---|---|
| [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) |  |  | 2026-12-18 `9e7a095561` |
| [ZCode](https://github.com/zai-org/ZCode) |  |  | 2026-12-18 `82a618d4` |

### memory

记忆系统、RAG、上下文管理

| 仓库 | 简介 | 标签 | 同步 |
|---|---|---|---|
| [memora](https://github.com/StartLuxLabs/memora) |  |  | 2026-12-18 `4494f19` |
| [mirabase](https://github.com/mirabase/mirabase) |  |  | 2026-12-07 `6d17bc8` |
| [personal-model](https://github.com/Intuition-Lab/personal-model) | Persome 开源个人记忆引擎，提供个人记忆模型与 MCP 接口 | `persom` `persome` `mcp` | 2026-12-18 `b7a28ff` |

### database

数据库、向量库、存储

_暂无_

### multi_agent

多 Agent 编排与调度

| 仓库 | 简介 | 标签 | 同步 |
|---|---|---|---|
| [LangBot](https://github.com/langbot-app/LangBot) |  |  | 2026-12-18 `6baa0c175` |
| [LobsterAI](https://github.com/netease-youdao/LobsterAI) |  |  | 2026-12-18 `dca7079b` |

### agent_ui

Agent 的桌面端、Web 端与会话可视化工具

_暂无_

### skills

Agent skills 能力包

| 仓库 | 简介 | 标签 | 同步 |
|---|---|---|---|
| [mattpocock-skills](https://github.com/mattpocock/skills) |  |  | 2026-12-18 `61703f8` |

### infra

推理引擎、服务框架

| 仓库 | 简介 | 标签 | 同步 |
|---|---|---|---|
| [magpie](https://github.com/yetone/magpie) |  |  | 2026-12-18 `2cf5f35ef` |
| [splash](https://github.com/incoai/splash) |  |  | 2026-12-18 `dc47951` |
| [unsloth](https://github.com/unslothai/unsloth) |  |  | 2026-12-18 `12966a5d9` |

### base



| 仓库 | 简介 | 标签 | 同步 |
|---|---|---|---|
| [Dayflow](https://github.com/JerryZLiu/Dayflow) |  |  | 2026-12-18 `343fe6b` |
| [ScreenContext](https://github.com/StartLuxLabs/ScreenContext) |  |  | 2026-12-18 `29b85d0` |
| [screenpipe](https://github.com/screenpipe/screenpipe) |  |  | 2026-12-18 `f0dc3ce72` |
| [sentient-os](https://github.com/Sentient-OS-Labs/sentient-os) |  |  | 2026-12-18 `8d1dfb6` |

### _inbox

刚克隆、还没想好放哪的仓库，定期清理

_暂无_
