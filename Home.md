# 维护手册

本 wiki 记录这个 fork 的维护方式，面向**换一台机器继续维护**的场景：不依赖任何单点记忆、本地笔记或对话历史，照文档即可复现。

## 这个仓库是什么

[Supermedo/bloodborne_pc](https://github.com/Supermedo/bloodborne_pc) 的个人 fork。bloodborne_pc 把 PS4 版 Bloodborne 的 x86-64 代码原生运行在 Windows 10/11 上，图形翻译为 Vulkan。

**与上游的差异只有三类**，功能层面的一切都来自上游：

1. **一个代码修复** —— `net: substitute the EU server info URL when the game's URL has no scheme`。中文文本只能通过 Unlock Game Region 补丁获得，而该补丁把游戏 region 改为 5，越过四条目服务器 URL 表后取到空字符串，`sceHttpCreateConnectionWithURL` 收到空 URL 被拒，联机永远无法启动。修复方式是在 URL 不带 scheme 时回退到 EU 端点，可用 `BB_SERVER_INFO_URL` 覆盖、设为 `0` 关闭。
2. **CI / 发版流水线** —— 上游的 CI 在本环境跑不通，重建为「push 快速验证 + tag 自动出双包」。
3. **两处输入改进**（尚未进上游）—— 地牢铭文输入框从剪贴板预填（`ime_clipboard`），以及游戏内输入框的 Ctrl+V 粘贴（已提上游 PR #180）。

启动器的简体中文等 13 种语言翻译**来自上游**，不是本仓库加的；本仓库只维护上面三项，
外加「改启动器必须过 644 项检查」的本地提交钩子（`.githooks/pre-commit`，见 [CI](CI#提交闸门启动器检查本地钩子)）。

## 分支模型

| 分支 | 用途 | 保护 |
| --- | --- | --- |
| `windows` | **默认分支，也是发布主线。** 含全部个人改动 | 已启用（禁 force push / 禁删除） |
| `feat/*` `fix/*` | 从 `windows` 切出，改完合回 | 无 |
| `net/ss-info-fallback` | net 修复的开发分支，已合并 | 无 |
| `ci/build` | 历史遗留的临时测试分支，已合并 | 无 |
| 其余 9 个 | 从上游 fork 时继承（`release-*`、`pr-*`、`beta-*` 等） | 无 |

**分发模型**：本仓库是独立分发。启动器的更新检查指向本仓库，玩家点「更新」装到的是这里发布的
构建（详见 [Release](Release) 的「更新通道」）。因此上游发版不会自动到玩家手上，必须走一次
「同步上游 → 递增 `FORK_REV` → 打标签」。

**关键区分**：本仓库的 `windows` **不是上游的镜像**。它和上游分支同名，但已包含个人提交。这是为了让访客打开仓库就能看到中文 README 和 Releases，代价是不能用「跟随上游」的快捷操作，详见 [Upstream](Upstream)。

## 防止个人提交被覆盖

`windows` 分支已启用保护规则，以下操作会被 GitHub 拒绝：

```json
{ "allow_force_pushes": false, "allow_deletions": false, "enforce_admins": true }
```

`enforce_admins` 是开启的 —— 管理员（也就是仓库所有者）同样受限。理由很简单：误操作不区分身份，护栏拦所有人才有意义。

**如果确实需要强制重写**（例如误提交了敏感信息）：

1. 仓库 **Settings → Branches** → 编辑 `windows` 规则 → 临时允许 force push
2. 执行操作
3. **立即改回**

不要长期留着这个口子。

## 常用命令

```bash
# 构建（MSYS2 CLANG64 环境）
bash build.sh

# 打完整包（需要 Windows 原生 Python 3.14）
bash packaging/windows/package.sh --zip-only

# 发版（先递增 launcher/bbport_fork.py 的 FORK_REV，与标签序号一致，
#       否则 release.yml 的校验会直接失败）
git tag windows-v1.9.8.6-moodow.N
git push origin windows-v1.9.8.6-moodow.N
```

## 页面索引

- **[Environment](Environment)** —— 换机器要配什么：网络、凭据、工具链
- **[CI](CI)** —— 每个反直觉设置的由来，以及改错的后果
- **[Release](Release)** —— 发版流程与产物构成
- **[Upstream](Upstream)** —— 同步上游、冲突处理、危险操作清单

## 维护原则

**改动 CI 前先读 [CI](CI) 页。** 那里每个设置都记录了实测数据和失败教训 —— 其中至少三项（`-j2`、`update: true`、`MSYS2_ROOT`）看起来像可以「优化」的地方，实际改回去会直接让构建失败或变慢。

**动 `windows` 前先读 [Upstream](Upstream) 页。** 有四个操作会丢掉全部个人提交，其中两个就在网页上、一键可点。
