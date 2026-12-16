# 000_oss

只读的开源参考仓库库，供 `~/xm26` 下其他项目通过软链接引用。索引见 `README.md`。

## 规则

- **仓库目录只读。** 只能通过 `oss add`、`oss update`、`oss move`、`oss restore` 改动；禁止编辑代码、切换分支、提交。需要修改的项目不要放进这里，放在项目内部或自己的 fork。
- **`repos.json` 是唯一数据源。** `README.md` 由脚本生成，不要手改；手动改过 `repos.json` 后运行 `oss index`。
- **路径固定。** 其他项目里的软链接用绝对路径指向这里，不要移动或重命名 `000_oss`、`repos/`、分类目录和仓库目录；换分类用 `oss move`，它会修复所有软链接。

## 结构

- 顶层只放元数据和工具：`repos.json`、`README.md`、`AGENTS.md`、`bin/`、`skill/`，以及 `repos/`、`study/` 两个目录。
- `skill/oss/SKILL.md`：给其他 AI 用的 Agent Skill（通用格式），由 `oss skill install` 软链接进各 AI 的 skills 目录。改命令或约定时同步更新它。
- `repos/<分类>/<仓库名>`：克隆下来的仓库。每个仓库只属于一个主分类，其他归属写进 `tags`。
- `study/<仓库名>/`：分析和学习开源项目的笔记，可自由编辑，被 git 忽略。笔记写在这里，不要写进 `repos/` 下的仓库目录。
- 仓库名用 GitHub 原名；撞名时为 `仓库名__作者`（`oss add` 自动处理）。
- 分类定义在 `repos.json` 的 `categories` 中。新增分类用 `oss addcat <分类> "说明"`（小写 snake_case）；攒到约 3 个仓库再开新分类，拿不准就放 `_inbox`。
- 默认用 `git clone --filter=blob:none`（保留完整提交历史，文件内容按需下载）；超大仓库用 `--shallow`。

## 在其他项目中引用

在项目任意目录运行 `oss link <仓库名> [--as 短名]`：

- 在项目的 git 根目录（不是 git 仓库时为当前目录）生成 `.refs/<名>`，一个仓库一个绝对路径软链接。
- 自动在项目 `.gitignore` 中加入 `.refs/`；全局 `~/.config/git/ignore` 也忽略了 `.refs/`。
- `.refs/` 被 git 忽略，ripgrep 默认搜不到，需显式指定路径：`rg xxx .refs/<名>` 搜单个仓库，`rg -L xxx .refs` 搜全部（`-L` 跟随软链接）。
- 查看引用：当前项目用 `ls -la .refs`；全局用 `oss usage [仓库]`（扫描 `~/xm26`，约 5～10 秒）。

需要修改代码时用 `oss copy <仓库名> [目标路径] [--as 短名]`：导出 HEAD 的已跟踪文件（不带 `.git`），默认放在项目根目录的 `vendor/<名>`；目标是已存在的目录或以 `/` 结尾时放到其中的 `<名>`，否则目标本身就是副本目录。副本不进 `.refs`，归项目自己的 git 管，不会随 `oss update` 更新。

## 删除仓库

没有 `remove` 命令，避免误删。按顺序：`oss usage <仓库>` 确认无引用 → 删除仓库目录 → 删除 `repos.json` 中的条目 → `oss index` → `oss doctor`。

## 命令

| 命令 | 作用 |
|---|---|
| `oss add <url\|owner/repo> <分类> [--name] [--desc] [--tags a,b] [--shallow]` | 克隆并登记 |
| `oss list [分类] [--tag 标签]`（别名 `oss ls`） | 列出已登记的仓库，标出磁盘上缺失的 |
| `oss cats` / `oss addcat <分类> ["说明"]` | 列出分类 / 新增分类（排在 `_inbox` 前，自动建目录） |
| `oss link <仓库> [--as 短名]` / `oss unlink <名>` | 在当前项目创建 / 删除软链接 |
| `oss copy <仓库> [目标路径] [--as 短名]` | 复制一份不带 `.git` 的可修改副本，默认到项目的 `vendor/<名>` |
| `oss update <仓库>` / `oss update --all` | `git pull --ff-only`，回写 commit 与日期；有本地改动时拒绝 |
| `oss move <仓库> <新分类>` | 换分类，并修复 `~/xm26` 下所有指向它的软链接 |
| `oss usage [仓库]` | 扫描 `~/xm26`，列出引用关系 |
| `oss index` | 重新生成 `README.md` |
| `oss doctor` | 检查失效链接、本地改动、非默认分支、索引与磁盘不一致 |
| `oss restore` | 按 `repos.json` 克隆所有缺失的仓库 |
| `oss skill [install\|status\|uninstall] [--to DIR]` | 把 `skill/oss` 软链接进 `~/.agents`、`~/.claude`、`~/.cursor`、`~/.codex`、`~/.gemini` 的 skills 目录（只装已存在的 AI），或 `--to` 指定目录 |

脚本位于 `bin/oss`（仅依赖 Python 标准库），通过 `~/.local/bin/oss` 软链接全局可用。

## Git

外层仓库只跟踪 `.gitignore`、`AGENTS.md`、`README.md`、`repos.json`、`bin/`、`skill/`，整个 `repos/` 和 `study/` 被忽略。

`oss add`、`update`、`move`、`restore`、`index` 执行后会自动提交 `repos.json` 和 `README.md`（`git commit -- <这两个文件>`，不影响其他已暂存或未暂存的改动），加 `--no-commit` 跳过。改 `bin/oss`、`AGENTS.md`、`skill/` 仍需手动提交。

换机器时：

```bash
git clone <本仓库> ~/xm26/000_oss
ln -s ~/xm26/000_oss/bin/oss ~/.local/bin/oss
echo '.refs/' >> ~/.config/git/ignore
oss restore
oss skill install
```
