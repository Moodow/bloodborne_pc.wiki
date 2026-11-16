# 发版流程

## 触发方式

打一个 `windows-v*` 形式的标签即可，`.github/workflows/release.yml` 会自动构建并发布。

```bash
git checkout windows && git pull
git tag windows-v1.9.8.6-moodow.1
git push origin windows-v1.9.8.6-moodow.1
```

**版本号规则：跟随上游 + 后缀。** 上游当前版本号见 `launcher/bbport_launcher_win.py` 里的 `VERSION`，标签格式为 `windows-v<上游版本>-moodow.<序号>`。这样能一眼看出基于官方哪一版，跟进上游时排序也清晰。

## 不要改的东西

**`launcher/bbport_launcher_win.py` 里的 `VERSION` 不要动。**

它参与 `scripts/package_files.py --write` 生成 `bbport-files.json`，而启动器靠这个文件判断玩家本地是哪个版本、从而决定能否增量更新。改了会让玩家旧包的升级判断出错。

个人版本标识只体现在 **tag 名**和 **Release 标题**上（`release.yml` 用 `github.ref_name` 自动带上）。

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
