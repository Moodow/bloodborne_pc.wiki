# 维护手册

本 wiki 记录这个 fork 的维护方式，面向**换一台机器继续维护**的场景：不依赖任何单点记忆、本地笔记或对话历史，照文档即可复现。

## 这个仓库是什么

[Supermedo/bloodborne_pc](https://github.com/Supermedo/bloodborne_pc) 的个人 fork。bloodborne_pc 把 PS4 版 Bloodborne 的 x86-64 代码原生运行在 Windows 10/11 上，图形翻译为 Vulkan。

**与上游的差异只有两类**，功能层面的一切都来自上游：

1. **一个代码修复** —— `net: substitute the EU server info URL when the game's URL has no scheme`。中文文本只能通过 Unlock Game Region 补丁获得，而该补丁把游戏 region 改为 5，越过四条目服务器 URL 表后取到空字符串，`sceHttpCreateConnectionWithURL` 收到空 URL 被拒，联机永远无法启动。修复方式是在 URL 不带 scheme 时回退到 EU 端点，可用 `BB_SERVER_INFO_URL` 覆盖、设为 `0` 关闭。
2. **CI / 发版流水线** —— 上游的 CI 在本环境跑不通，重建为「push 快速验证 + tag 自动出双包」。

## 分支模型

| 分支 | 用途 |
| --- | --- |
| `windows` | **默认分支，也是发布主线。** 含全部个人改动 |
| `feat/*` `fix/*` | 从 `windows` 切出，改完合回 |
| `ci/*` | 历史遗留的临时测试分支，可删 |

`windows` 同时是 upstream 的分支名，容易混淆：**本仓库的 `windows` 已包含个人提交，不是上游镜像。**

## 常用命令

```bash
# 构建（MSYS2 CLANG64 环境）
bash build.sh

# 打完整包（需要 Windows 原生 Python 3.14）
bash packaging/windows/package.sh --zip-only

# 发版
git tag windows-v1.9.8.6-moodow.1
git push origin windows-v1.9.8.6-moodow.1
```

## 页面索引

- **[Environment](Environment)** —— 换机器要配什么：网络、凭据、工具链
- **[CI](CI)** —— 每个反直觉设置的由来，以及改错的后果
- **[Release](Release)** —— 发版流程与产物构成
- **[Upstream](Upstream)** —— 同步上游与冲突处理

## 维护原则

**改动 CI 前先读 [CI](CI) 页。** 那里每个设置都记录了实测数据和失败教训 —— 其中至少三项（`-j2`、`update: true`、`MSYS2_ROOT`）看起来像可以「优化」的地方，实际改回去会直接让构建失败或变慢。
