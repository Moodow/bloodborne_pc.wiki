# 同步上游

上游仓库：`https://github.com/Supermedo/bloodborne_pc`，分支 `windows`。

## 先看这一节：会丢掉个人提交的操作

本仓库的 `windows` **不是上游镜像**，它含 11+ 个个人提交。以下操作会覆盖它们：

| 操作 | 位置 | 后果 |
| --- | --- | --- |
| **"Discard N commits"** | 仓库首页的 **Sync fork** 按钮下拉 | 丢弃全部个人提交，`windows` 回到上游状态 |
| **"Update branch"**（有分歧时） | 同上 | 只能 fast-forward，有分歧时该操作不可用；若被强制走则等同覆盖 |
| `gh repo sync Moodow/bloodborne_pc -b windows` | 命令行 | 默认 force 推送，结果同上 |
| `git push --force` / `-f` | 命令行 | 覆盖远端历史 |
| rebase 后强推 | 命令行 | 重写历史，已发布的 tag 与远端脱节 |

**`windows` 已启用分支保护**（禁止 force push、禁止删除、管理员同样受限），上述操作会被 GitHub 拒绝。如果网页上点了 "Discard commits" 报错，那不是故障，是保护生效。

## 正确流程

```bash
git remote add upstream https://github.com/Supermedo/bloodborne_pc.git   # 只需一次
git fetch upstream

git checkout windows
git merge upstream/windows        # 必须是 merge，不能 rebase
git push origin windows           # 普通推送，不受保护限制
```

用 merge 而不是 rebase：这个分支已经推送过，且是 GitHub 上的默认分支。rebase 会重写历史，导致已发布的 tag 与远端分支脱节。

**不要用 `gh repo sync`。** 它的设计前提是「fork 没有独立提交」，只适合纯跟随场景。本仓库已经偏离上游，这条命令要么失败，要么覆盖。

## 预期冲突

**先看这一条：`launcher/bbport_fork.py` 是分叉面唯一存放处，上游没有这个文件，merge 永远不冲突。**

更新通道、`FORK_REV`、标签解析、版本比较、包名判断全在这个文件里；`launcher/bbport_launcher_win.py`
里只剩几处单行调用点（`forked.RELEASES_*` 之类）。早先把这些写在启动器里时，上游每次发版提交
（`Release: 1.9.9` 只改 `VERSION` 和它上面那行注释）都会和它冲突，而冲突解决成上游那一侧就等于
通道静默退回官方仓库 —— 所以那份改动被搬进了新文件。

其余个人改动集中在 4 个文件：

| 文件 | 冲突频率 | 处理方式 |
| --- | --- | --- |
| `.github/workflows/build.yml` | 低（上游很少改 CI） | 保留个人设置，逐条对照 [CI](CI)，不要整段采用上游版本 |
| `build.sh` | 低 | 保留 `BB_GPU_TARGETS` 参数化与 `ccache_args` |
| `README.md` | 中（上游常更新） | 采用个人版本，把上游新增的功能描述并入中文 |
| `packaging/windows/package.sh` | 低 | 只差一行：多拷贝 `README.en.md` |
| `launcher/bbport_launcher_win.py` | 低 | 只剩导入块末尾的三行别名与几处 `forked.*` 调用点；冲突时**保留本仓库的一侧** |

新增文件不冲突：`.github/workflows/release.yml`、`README.en.md`。

`README.en.md` 与上游 README 高度重合。上游 README 更新时，中文版和英文版**两处**都要同步，否则会出现「英文版比中文版新」的不一致。

## 减少重复劳动

```bash
git config --global rerere.enabled true
```

git 会记住每次冲突的解法，下次同样的冲突自动套用。对「每次同步都在同几个位置冲突」很有效。

## 合并后

push 到 `windows` 会自动触发构建验证。额外留意：

- 上游是否新增了依赖包 —— 若 `build.sh` 或 `gpu/CMakeLists.txt` 引入了新的第三方库，`build.yml` 的 `install:` 列表要补对应的 MSYS2 包
- 上游是否改了 `package.sh` 对 exe 的硬性要求（当前第 19 行要求 4 个 exe 齐全）
- 上游是否改了 `launcher/bbport_launcher_win.py` 的 `VERSION`。**变了就把 `FORK_REV` 重置为 1** ——
  上游版本号一变，本仓库的序号重新计数（`1.9.8.6-moodow.5` → `1.9.9-moodow.1`，比较键仍然递增），
  标签写成 `windows-v<新版本>-moodow.1`。忘了改 `FORK_REV` 的话 `release.yml` 的校验会拦下来

## 合并后必做

```bash
cd tests
python -m unittest test_launcher_update test_launcher_news test_launcher_beta_channel
```

`test_launcher_update` 里的 `ForkChannelTests` 就是通道的看门测试（地址、包名、标签解析、版本排序、
自身不提示、上游同版本不提示）。合并后这三条全绿，才说明「玩家点更新仍然装到本仓库的构建」。
push 之后 `build.yml` 的「更新通道仍指向本仓库」还会在编译前再挡一次。

## 上游自己修好这个 bug 之后

若上游合并了 URL 兜底（或用了别的办法让中文补丁能联机），本仓库的 `src` 修复就多余了：

1. `git revert <net 修复的 sha>`，用上游的实现（见上一节的「撤销自己的某个改动」）
2. 更新通道这一步仍建议留着 —— 本仓库的构建和上游的构建不是同一个东西，混着更新会出别的问题；
   若不打算继续分发，才把 `launcher/bbport_fork.py` 的 `REPOSITORY` 改回 `Supermedo/bloodborne_pc`、
   `FORK_REV` 设为 `0`，退回跟随上游

## 判断偏离程度

```bash
gh api "repos/Moodow/bloodborne_pc/compare/Supermedo:windows...Moodow:windows" \
  --jq '"ahead=\(.ahead_by) behind=\(.behind_by)"'
```

`behind` 是落后上游的提交数，数值大说明该同步了。`ahead` 是个人提交数，应稳定在 11 左右 —— 若突然变大，检查是否误合入了上游分支的重复提交。

## 撤销自己的某个改动

当上游后来也修了同样的问题，想放弃自己的实现、采用上游的。

### 首选：revert（不重写历史）

```bash
git checkout windows
git revert <sha>
# 提交信息写清楚原因，例如：
# Revert net 修复：上游 v1.9.8.x 已修复同一问题
git push origin windows
```

优点：

- **不需要 force push**，因此不受分支保护限制
- **已发布的 tag 不受影响** —— tag 仍指向旧 commit，历史没变
- 语义清晰，后来者一看提交信息就知道为什么撤

### 不推荐：rebase 删除提交

```bash
git rebase -i <base>          # drop 掉对应那行
git push --force-with-lease   # 会被分支保护拒绝
```

两个代价：必须临时解除保护；重写历史会让已打的 tag 与分支脱节，以后对着 tag 排查会对不上。唯一收益是「历史看起来像没改过」，不值得。

### 如果改动与上游撞在同一处且尚未 merge

等合并时让上游覆盖：

```bash
git merge upstream/windows
git checkout --theirs path/to/the/file   # 冲突时采用上游版本
git add path/to/the/file
```

**注意**：如果上游改的是另一个文件（你在 A 文件修的，上游在 B 文件修的），merge 不会冲突，你的改动会保留，这时仍需 revert。

### 选择依据

| 目标 | 做法 |
| --- | --- |
| 只要功能回到上游行为 | `revert` |
| 历史也必须干净 | `rebase` + 临时解除保护 |
| 撞在同一处且还没 merge | 等 merge，冲突选 `--theirs` |

`revert` 若报冲突，说明该提交之后又有提交动过同一区域，手工解即可，原则是「最终状态 = 上游的实现」。
