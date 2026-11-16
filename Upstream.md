# 同步上游

上游仓库：`https://github.com/Supermedo/bloodborne_pc`，分支 `windows`。

## 不要用 gh repo sync

```bash
# 危险，不要用
gh repo sync Moodow/bloodborne_pc -b windows
```

`gh repo sync` 的设计前提是「本地没有独立提交」：它默认走 force 推送，会**直接覆盖掉本仓库的 11 个个人提交**；即使关掉 force 也只能 fast-forward，而带着个人提交时必然失败。

本仓库的 `windows` 是**发布主线**，已经偏离上游，同步必须用 merge。

## 正确流程

```bash
git remote add upstream https://github.com/Supermedo/bloodborne_pc.git   # 只需一次
git fetch upstream

git checkout windows
git merge upstream/windows        # 必须是 merge，不能 rebase
```

用 merge 而不是 rebase，是因为这里的分支已经推送过、且在 GitHub 上作为默认分支。rebase 会重写历史，导致所有已经打过的 tag 与远端分支脱节。

## 预期冲突

个人改动集中的 4 个文件会产生冲突：

| 文件 | 冲突频率 | 处理方式 |
| --- | --- | --- |
| `.github/workflows/build.yml` | 低（上游很少改 CI） | 保留个人改动中的关键设置，见 [CI](CI) |
| `build.sh` | 低 | 保留 `BB_GPU_TARGETS` 参数化与 `ccache_args` |
| `README.md` | 中（上游常更新） | 直接采用个人版本，把上游新增的功能描述并入 |
| `packaging/windows/package.sh` | 低 | 只差一行：多拷贝 `README.en.md` |

新增文件不冲突：`.github/workflows/release.yml`、`README.en.md`。

`README.en.md` 是英文版，内容与上游 README 高度重合。如果上游 README 有重要更新，需要同步翻译到中文 `README.md` 和 `README.en.md` 两处。

## 减少重复劳动

```bash
git config --global rerere.enabled true
```

开启后 git 会记住每次冲突的解法，下次遇到同样的冲突自动套用。对「每次同步都在同几个位置冲突」的场景很有效。

## 合并后

同步完建议跑一次构建验证（push 到 `windows` 会自动触发）：

```bash
git push origin windows
```

特别留意上游是否新增了依赖包 —— 如果 `build.sh` 或 `gpu/CMakeLists.txt` 引入了新的第三方库，`build.yml` 的 `install:` 列表需要补上对应的 MSYS2 包。

## 判断偏离程度

```bash
gh api "repos/Moodow/bloodborne_pc/compare/Supermedo:windows...Moodow:windows" \
  --jq '"ahead=\(.ahead_by) behind=\(.behind_by)"'
```

`behind` 是落后上游的提交数。若 `behind` 很大，说明该同步了。
