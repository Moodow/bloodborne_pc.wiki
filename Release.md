# 发版流程

## 触发方式

打一个 `windows-v*` 形式的标签即可，`.github/workflows/release.yml` 会自动构建并发布。

```bash
git checkout windows && git pull
git tag windows-v1.9.8.6-moodow.1
git push origin windows-v1.9.8.6-moodow.1
```

**版本号规则：跟随上游 + 后缀。** 上游当前版本号见 `launcher/bbport_launcher_win.py` 里的 `VERSION`，标签格式为 `windows-v<上游版本>-moodow.<序号>`。这样能一眼看出基于官方哪一版，跟进上游时排序也清晰。

## 发版前必须改的一件事：`FORK_REV`

两个版本常量，一改一不改，而且**放在两个文件里**：

| 常量 | 位置 | 何时改 | 作用 |
| --- | --- | --- | --- |
| `VERSION` | `launcher/bbport_launcher_win.py` | **不要手动改**，跟随上游 | 上游版本号。写进 `bbport-files.json`（`scripts/package_files.py --write`），玩家端的混合版本检查靠它 |
| `FORK_REV` | `launcher/bbport_fork.py` | **每次打标签都递增** | 本仓库在这一版上的第几次构建。启动器用它判断「我是不是比发行版新」 |

分开是有意的：上游每次发版只改 `VERSION` 那一行，本仓库的东西全在 `bbport_fork.py` 里，**同步上游时
不会撞在同一处**（详见 [Upstream](Upstream)）。

启动器的比较键是 `own_version()` = `VERSION` 的数字 + `FORK_REV`。标签 `windows-v1.9.8.6-moodow.2` 解析成 `(1,9,8,6,2)`，与 `VERSION=1.9.8.6`、`FORK_REV=2` 的构建相等 —— 所以：

- 忘了递增 `FORK_REV` → 自己的构建被自己提示更新，每次启动都弹
- 忘了改标签序号 → 新构建永远不会被提示

两个都记不住，就让 `release.yml` 来记：**编译前**有一道校验，标签后缀与 `VERSION` / `FORK_REV` 不一致直接失败，不会白跑四小时。

```bash
# 打标签前的完整动作
sed -i "s/^FORK_REV = .*/FORK_REV = 4/" launcher/bbport_fork.py
git commit -am "release: FORK_REV 4 for windows-v1.9.8.6-moodow.4"   # 钩子会先跑 644 项启动器检查
git tag -a windows-v1.9.8.6-moodow.4 -F notes.md
git push https://github.com/Moodow/bloodborne_pc.git windows windows-v1.9.8.6-moodow.4
```

这次提交只要碰到 `launcher/`，`.githooks/pre-commit` 会先跑 `tools/check_launcher.py --quick`
（644 项 / 约 2 分钟），失败就提交不了，详见 [CI](CI#提交闸门启动器检查本地钩子)。
推 GitHub 时可能打印 `unable to write credential store: Permission denied`，**无害**，是 git 想把凭据
存回磁盘被系统拒绝，push 已经成功。

`build.yml` 每次 push 也会查一遍通道（文件在、`REPOSITORY` 是本仓库、`FORK_REV ≥ 1`、启动器仍
`import bbport_fork`、启动器里没有 `Supermedo/bloodborne_pc`），合并上游时把冲突解决成上游那一侧，
会在编译前失败。

界面上的 `BUILD_TEXT`（侧栏署名、状态行、帮助页 Launcher）会自动带上 `-moodow.<FORK_REV>`，玩家截图就能看出是第几次构建。

## 发布页的正文来自标签说明

`release.yml` 用 `git tag -l --format='%(contents)' <tag>` 取标签的 **annotated message**，拼上文件表
写成 release body。**标签没有说明，发布页就只剩一张文件表** —— 玩家无从判断这一版要不要下载。
所以标签一律 `git tag -a`，多行中文写进文件用 `-F` 传，不要塞 `-m`。

写什么：

- 这一版新增/修好了什么（玩家看得懂的说法，不要贴提交标题）
- 要不要重新下载：只改启动器就说清「本版只动启动器，用完整包里的 `Bloodborne.exe` 覆盖即可」
- 注意事项：需要重开游戏、存档兼容性、已知问题

漏写只能手工补：`GH_TOKEN=<Moodow 的 token> gh release edit <tag> --notes-file notes.md`
（用默认的 `slacker-pro` 身份会 404）。

## 更新通道

本仓库是**独立分发**：启动器的 `RELEASES_API` / `RELEASES_PAGE` / `RELEASES_LIST_API` 全部指向
`Moodow/bloodborne_pc`，`game_zip()` 认 `bbport-windows.zip` 这个名字（本仓库的 release 还带
`bb-probe-only.zip`，只靠「唯一的非源码 zip」规则会判为不确定而不提示）。

含义有三条：

1. **玩家点「更新」装到的是本仓库的构建**，不会回到官方版，联机修复不会被覆盖
2. **上游发版不会自动送到玩家手上** —— 必须同步上游、递增 `FORK_REV`、打标签，才有下一次更新
3. **装着上游启动器的旧安装不会自己切过来**：它的更新检查写死上游。需要对玩家手动解压一次本仓库的
   完整包（解包后把 `bbport-windows\` 里的内容覆盖到安装目录；`user\`、`out\`、`bbport.ini`
   不在包里，不会被覆盖）

## 不要动 `game_zip()` 的包名判断

`GAME_PACKAGES = ('bloodborne-windows.zip', 'bbport-windows.zip')`，上游的名字在前。上游的包名仍然
保留在列表里，是为了让上游自己的构建也能读这份代码；顺序决定了同一个 release 里两者都有时取上游的。

## 完整包是怎么打出来的

完整包复用官方的 `packaging/windows/package.sh`，用 `--zip-only` 参数：

```bash
bash packaging/windows/package.sh --zip-only
```

`--zip-only` 只产出 `dist/bbport-windows.zip`，**不刷新 `dist/bbport-windows/`** 那个可玩副本 —— 后者会保留玩家的存档与设置，CI 环境里既不需要也不该碰。

脚本做的事比想象的多：

1. 用 PyInstaller 冻结 `launcher/` 为 `Bloodborne.exe`（需要 Windows 原生 Python 3.14）
2. `llvm-strip` 四个可执行文件，另存为 `Play Bloodborne.exe`
3. 递归收集 CLANG64 的 DLL（排除 `vulkan-1.dll`，用显卡驱动自带的）
4. 下载并放入各版本 FSR 运行库（FSR 4.1.1 DX12、SDK 2.4、FG 4.0.1、Vulkan provider）
5. 拷贝 `scripts`、`patches`、`scripts/legacy-cpu-plan.json`、`data/local_chalice/catalog.bin`
6. 生成 `bbport-files.json`，打包并压缩

**注意**：`package.sh` 第 19 行硬性要求 `out/` 下四个 exe 全部存在 —— 所以发版流程**不能**设 `BB_GPU_TARGETS=bb-probe`。

## 产物

| 文件 | 内容 |
| --- | --- |
| `bbport-windows.zip` | 完整包，与上游发行版同构，解压即用 |
| `bb-probe-only.zip` | 精简包，仅主程序，依赖静态链接，无图形启动器 |
| `fsr4vk-*-src.zip` | 第三方对应源码，随完整包分发（`package.sh` 从 `out/fsr4vk/` 取出） |

## 依赖

- **Windows 原生 Python 3.14**：`package.sh` 的 `PYTHON_VERSION` 写死为 3.14，装其他版本会被拒绝。CI 用 `actions/setup-python@v5` 提供，通过 `WINPYTHON` 传入
- **PyInstaller + Pillow**：脚本会自己在 `out/pyenv` 建 venv 并安装
- **网络**：首次构建需要下载各版本 FSR SDK 归档，下载内容会缓存在 `out/`，后续构建只校验

## 验证清单

发版后检查：

- `dist/bbport-windows.zip` 体积应与上一版量级相当（数百 MB 级）。若只有几 MB，说明 `package.sh` 中途失败但仍产出了文件
- 精简包内的 `bb-probe.exe` 应约 17 MB（strip 后），而不是 `out/gpu/` 里那个 200 MB 的中间文件
- Release 页面三个资产齐全

## 失败排查

`release.yml` 在失败时会把 `build-trace.txt`、`package-trace.txt`、`out/gpu-build.log` 上传为 `release-logs` artifact。

`package.sh` 内部也用 `tee` 实时输出，常见失败点：

- PyInstaller 找不到 Python 3.14 → 检查 `WINPYTHON` 是否被 `cygpath -u` 转换
- FSR SDK 下载失败 → 网络问题，重试即可
- `Build first: bash build.sh` → 四个 exe 不齐，说明编译步骤设了 `BB_GPU_TARGETS`
