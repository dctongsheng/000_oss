# 000_oss 开源参考仓库库

> 本文件由 `oss index` 根据 `repos.json` 自动生成，请勿手动编辑。

按功能分类存放只读的 GitHub 开源项目，其他项目通过 `.refs/` 软链接引用。约定见 [AGENTS.md](AGENTS.md)。

## 安装

依赖：git、Python 3.9+（只用标准库）。

```bash
git clone <000_oss 仓库地址> ~/xm26/000_oss       # 路径固定，软链接都用绝对路径指向这里
ln -s ~/xm26/000_oss/bin/oss ~/.local/bin/oss     # ~/.local/bin 需在 PATH 中
mkdir -p ~/.config/git && echo '.refs/' >> ~/.config/git/ignore
oss restore                                       # 按 repos.json 克隆全部仓库，并建好分类目录
oss --version
```

## 使用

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
oss link repo               # 生成 <项目 git 根目录>/.refs/repo -> ~/xm26/000_oss/<分类>/repo
oss link repo --as short    # 自定义软链接名
oss unlink short            # 删除软链接，.refs/ 空了会一并删除
```

- `oss link` 会自动在项目 `.gitignore` 中加入 `.refs/`。
- `.refs/` 被 git 忽略，ripgrep 默认搜不到，需显式指定路径：`rg xxx .refs/repo`。
- 参考仓库只读：不要通过软链接修改代码。

### 维护

```bash
oss list [分类] [--tag x]   # 列出已登记的仓库，别名 oss ls
oss update repo             # git pull --ff-only，回写同步 commit 与日期
oss update --all
oss move repo agent_core    # 换分类，并修复 ~/xm26 下所有指向它的软链接
oss usage [repo]            # 查看哪些项目引用了哪些仓库
oss doctor                  # 检查失效链接、本地改动、索引与磁盘是否一致
oss index                   # 手动改过 repos.json 后重新生成本文件
```

新增分类：在 `repos.json` 的 `categories` 中加一项，然后运行 `oss index`。

## 索引

共 1 个仓库。

| 分类 | 数量 | 说明 |
|---|---|---|
| [personal_agent](#personal_agent) | 1 | 有身份、记忆、陪伴属性的个人 Agent |
| [agent_core](#agent_core) | 0 | Agent 框架、运行时、SDK、编码 Agent |
| [memory](#memory) | 0 | 记忆系统、RAG、上下文管理 |
| [database](#database) | 0 | 数据库、向量库、存储 |
| [multi_agent](#multi_agent) | 0 | 多 Agent 编排与调度 |
| [agent_ui](#agent_ui) | 0 | Agent 的桌面端、Web 端与会话可视化工具 |
| [_inbox](#_inbox) | 0 | 刚克隆、还没想好放哪的仓库，定期清理 |

### personal_agent

有身份、记忆、陪伴属性的个人 Agent

| 仓库 | 简介 | 标签 | 同步 |
|---|---|---|---|
| [linger](https://github.com/simplexai-labs/linger) |  |  | 2026-12-04 `37f89f67` |

### agent_core

Agent 框架、运行时、SDK、编码 Agent

_暂无_

### memory

记忆系统、RAG、上下文管理

_暂无_

### database

数据库、向量库、存储

_暂无_

### multi_agent

多 Agent 编排与调度

_暂无_

### agent_ui

Agent 的桌面端、Web 端与会话可视化工具

_暂无_

### _inbox

刚克隆、还没想好放哪的仓库，定期清理

_暂无_
