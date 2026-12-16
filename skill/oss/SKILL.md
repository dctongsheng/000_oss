---
name: oss
description: >-
  Use the local `oss` CLI to find, reference, and copy open-source repos kept in
  ~/xm26/000_oss. Use when the user wants to look at or search how an
  open-source project implements something, mentions `.refs/`, `000_oss`,
  "参考仓库", "开源参考", "看看 xxx 是怎么做的", wants to bring open-source code
  into a project to modify it, or asks to add/clone/register a new reference
  repo.
---

# oss：开源参考仓库库

`~/xm26/000_oss` 里收着一批克隆好的开源仓库，按分类放在 `repos/<分类>/<仓库名>`，用全局命令 `oss` 管理。完整约定见 `~/xm26/000_oss/AGENTS.md`。

## 1. 先查有什么

```bash
oss list                 # 按分类列出全部仓库（别名 oss ls）
oss list <分类>           # 只看某个分类
oss list --tag <标签>     # 按标签筛选
oss cats                 # 列出分类
```

不确定仓库名时先 `oss list`，不要猜。名字写错时 `oss` 会提示相近的名字。

## 2. 只读参考：link

在当前项目任意目录运行：

```bash
oss link <仓库名> [--as 短名]
```

它会在项目的 git 根目录生成 `.refs/<名>`，指向 000_oss 里的仓库，并自动把 `.refs/` 加进 `.gitignore`。

`.refs/` 被 git 忽略，而且里面是软链接，所以 ripgrep 默认搜不到，必须显式指定路径：

```bash
rg "关键词" .refs/<名>    # 搜某一个参考仓库
rg -L "关键词" .refs      # 搜项目引用的全部仓库（-L 跟随软链接）
```

读文件直接用 `.refs/<名>/路径`。用完可以 `oss unlink <名>` 删掉链接。

## 3. 要修改代码：copy

```bash
oss copy <仓库名>                   # 导出到 <项目根>/vendor/<仓库名>
oss copy <仓库名> --as <短名>        # 导出到 <项目根>/vendor/<短名>
oss copy <仓库名> <目录>/            # 已存在的目录或以 / 结尾：放到 <目录>/<仓库名>
oss copy <仓库名> <新路径>           # 不存在的路径：就是副本目录本身
```

副本是 HEAD 的已跟踪文件，不带 `.git`，归项目自己的 git 管，可以随意改，不会随 `oss update` 更新。目标已存在时拒绝覆盖。

## 4. 收录新仓库：add

只在用户明确要求时才收录：

```bash
oss add <owner/repo 或 URL> <分类> [--desc "一句话说明"] [--tags a,b] [--shallow]
```

分类先用 `oss cats` 查；拿不准就放 `_inbox`。超大仓库加 `--shallow`。`add` 会自动提交 000_oss 的 `repos.json` 和 `README.md`。

## 硬性规则

- **000_oss 里的仓库只读。** 不要编辑 `repos/` 下的任何文件，不要切分支、提交或 pull，更新只用 `oss update <仓库>`。要改代码就用 `oss copy`。
- **不手改 `README.md`。** 它由 `repos.json` 生成；改了 `repos.json` 后运行 `oss index`。
- **不移动、不重命名** `000_oss`、`repos/`、分类目录和仓库目录；换分类用 `oss move <仓库> <新分类>`。
- **学习笔记**写进 `~/xm26/000_oss/study/<仓库名>/`，不要写进仓库目录。
- 没有删除命令；用户要删仓库时，按 AGENTS.md 里“删除仓库”的步骤来。

## 出问题时

- 先跑 `oss doctor`：检查失效链接、本地改动、索引与磁盘是否一致。
- 链接指向的仓库不存在：`oss restore` 按 `repos.json` 重新克隆。
- 克隆或导出时网络报错（如 `SSL_ERROR_SYSCALL`）：直接重试同一条命令，失败不会留下残留。
