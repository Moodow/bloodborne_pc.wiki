# CI 设计说明

**这一页比其他页都重要。** 下面每个设置看起来都有「更优」的写法，但其中至少三项改回去会直接让构建失败、或者变慢 200 秒以上。每条都附了实测数据。

## 两个 workflow

| 文件 | 触发 | 做什么 |
| --- | --- | --- |
| `build.yml` | push 到 `windows` / `ci/**` / `feat/**` / `fix/**` | 只编 `bb-probe.exe`，约 9 分钟，验证代码能编译 |
| `release.yml` | 打 `windows-v*` tag | 编全部 4 个 exe + 跑 `package.sh`，出完整包与精简包 |

## 非直觉设置逐条说明

### `MSYS2_ROOT=/nonexistent-msys2`

**必须保留。** 这是本仓库最关键的修复。

`build.sh` 会 `source ./msys2-env.sh`，后者把 `$msys2_root/usr/bin` 插到 `PATH` 最前面。CI 上 `C:\msys64` 是 runner 镜像**预装的旧版 MSYS2**，而 `setup-msys2` 用 `release: true` 装的真工具链映射在 `/clang64`。结果 `cp` 解析到旧版二进制，与当前 bash 已映射的新版 `msys-2.0.dll` 不匹配，exec 失败，bash 报 **127**。

指向不存在的路径可以让 `[[ -d ]]` 判假、跳过注入，改用 setup-msys2 已配好的工具链。

**删掉这行的后果**：`build.sh` 会在最后的 `cp` 处静默失败，报 `exit code 127`，日志停在 `+ cp` 那一行，且**看不出任何错误原因**。排查这个症状曾耗费十几轮。

### `ninja -j2`（不要改成 -j4）

实测同一份代码：

| 并行度 | 编译耗时 |
| --- | --- |
| `-j2` | **378s** |
| `-j4` | 573s |

runner 是 4 vCPU / 16 GB，但 4 vCPU 是 **2 物理核 + 超线程**。编译是 CPU 密集型负载，超线程争抢会让总时间反而增加约 50%。`nproc` 返回 4，照它设并行度是错的。

### `update: true`（保留）

| 配置 | setup-msys2 耗时 |
| --- | --- |
| 保留 `update: true` | **109s** |
| 去掉 | 156s（缓存命中后仍是这个数） |

去掉之后**无论如何都更慢**：缓存 key 包含该状态，改动会导致一次 cache miss（232s），之后也回不到 109s。此外不更新有 base 与包版本 ABI 错配的风险，而该症状正是上面那个 `cp` 返回 127。

### `BB_GPU_TARGETS=bb-probe`

Windows 上 `bbgpu` 是 STATIC，`bb-gpu-capabilities`、`bb-fg401-capabilities`、`bb-play` 这三个工具会**各自再静态链接一份完整副本**。CI 的 `collect-runtime.py` 只用 `bb-probe.exe`，编其余三个纯属浪费。

这是本项目唯一被实测证明有效的性能优化：失败版约 10–13 分钟 → 8 分 45 秒。

**注意**：`release.yml` **不能**设这个变量，`package.sh` 第 19 行硬性要求 4 个 exe 全部存在。

### `PYTHONUTF8: "1"`

MSYS2 的 Python 3.14 在 Windows 上默认按 **cp1252** 输出。`collect-runtime.py` 里有中文 `print`，会抛：

```
UnicodeEncodeError: 'charmap' codec can't encode characters
```

这个错误在编译失败时被 skip 掩盖，编译修好后才会暴露。

### `tee` + `PIPESTATUS`

```bash
bash -x build.sh 2>&1 | tee build-trace.txt
rc=${PIPESTATUS[0]}
```

**不要改回 `> build-trace.txt 2>&1`**。重定向到文件是全缓冲的，进程被硬杀时缓冲区里最后几十行会整体丢失，日志看起来"死在某行"，实际后面还有输出。

`rc` 必须取 `PIPESTATUS[0]`，否则拿到的是 `tee` 的退出码，永远是 0。

### `paths-ignore` 与 `concurrency`

```yaml
paths-ignore: ['**.md', 'docs/**']   # 纯文档改动不跑构建
concurrency:
  group: build-${{ github.ref }}
  cancel-in-progress: true            # 同分支连推自动取消上一轮
```

`paths-ignore` 的判定粒度是**整个 push**：只有所有改动文件都匹配时才跳过。混提交（README + 代码）照常触发，这是符合预期的。

## ccache：已放弃（留档）

**ccache 目前完全不参与编译，相关配置已从 `build.sh` 和 `build.yml` 中移除。** 编译约 378s 是全量编译的真实开销。

四次尝试全部失败，记录下来是为了避免重复踩坑：

| 尝试 | 做法 | 失败点 |
| --- | --- | --- |
| 1 | workflow 里给 cmake 传 `-DCMAKE_CXX_COMPILER_LAUNCHER=ccache` | 被 `build.sh` 内部的第二次 cmake 覆盖，从未生效 |
| 2 | 把 launcher 挪进 `build.sh`（`command -v ccache` 判断） | `ccache: command not found` —— action 不装二进制 |
| 3 | 在 setup-msys2 装 MSYS2 版 `ccache` | `Could not find compiler "D:\a\...\clang++.exe"` —— MSYS2 版处理不了反斜杠路径 |
| 4 | 用 `cmd //c where ccache` 定位 Windows 版 ccache | `未找到 Windows 版 ccache` |

### 如果以后想重启这件事

第 4 次留下的线索最有价值：`hendrikmuhs/ccache-action` 的 `Post ccache` 步骤能用 **Git for Windows 的 sh** 成功执行 `ccache --set-config`，说明二进制**确实存在**，但只在该 sh 的 PATH 里，`cmd //c where` 找不到。

下一步应该从 Git bash 内部定位：

```bash
"/c/Program Files/Git/bin/sh.exe" -lc 'command -v ccache'
```

拿到真实路径后，用 `cygpath -u` 转成 POSIX 路径加进 MSYS2 的 PATH。**不要装 MSYS2 版的 ccache** —— 它处理不了 CMake 传出来的 Windows 绝对路径。

若继续尝试，务必保持优雅降级：找不到 ccache 时打印一行提示继续构建，不要让编译失败。第 3 次尝试就是把构建打挂的直接原因。

### 判断是否生效

若恢复配置，构建日志里应出现 `ccache: <路径> -> version x.y.z`，且 `ccache -s` 的 `Cache size (GB)` 大于 0。始终是 `0.0 / 3.0` 说明 launcher 没接上。

## 提交闸门：启动器检查（本地钩子）

改 `launcher/` 的提交必须先过 `tools/check_launcher.py --quick`：**644 项，130–160 秒，不开窗口**。
钩子随仓库走（`.githooks/pre-commit`），每个 clone 启用一次：

```bash
git config core.hooksPath .githooks
```

**为什么做成硬闸**：2026-11-22 的「剪贴板填充」开关就是这么漏出去的 —— 标签只写了英文和俄语，
其余 11 种语言的界面显示英文；版式也和同页其它行不同（开关横跨两列、说明缩进落在两列之间）。
`tests/test_launcher_translations.py::test_every_text_is_translated_everywhere` 本来会当场失败
（它用 AST 扫 `launcher/bbport_*.py` 里所有 `_('…')` 再逐语言查表），但当时没人跑。

- **触发条件**：暂存区包含 `launcher/*` 或 `tools/check_launcher.py`。文档、CI 配置的提交不受影响
- **找不到 Python**：钩子需要带 tkinter 的解释器，可用 `BBPORT_PYTHON=/path/to/python.exe` 指定。
  本机是 `%LOCALAPPDATA%\Programs\Python\Python312\python.exe` —— 默认 `python` 没有 tkinter，
  会直接报 `no Python with tkinter found`
- **`--no-verify` 能绕**，但仅限确实不改变检查对象的提交，理由写进提交信息
- `core.hooksPath` 是**本地**配置：新 clone、换机器都要重设一次（钩子文件本身跟着仓库走，
  所以别人 clone 后设一行就生效）

跑一遍的意义不只是那 644 项：`test_launcher_completeness` 还会查「每个页面在两种视图下都能打开」
「只写不读/只读不写的属性」这类启动器特有的结构错误，这些在 CI 里没人替你看。

## 诊断套路

排查 CI 时按这个顺序，能省很多时间：

1. **先看是不是「进程被硬杀」** —— 特征：失败步骤内自己写的诊断代码从未执行。此时把诊断挪到独立的 `if: always()` 步骤
2. **输出走 `tee`**，不要走文件重定向（理由见上）
3. **对照实验** —— 同一个操作在「裸环境」和「改动后环境」各跑一次，比读代码快得多。`cp` 的根因就是这样定位的：裸环境成功 0.1s，`source msys2-env.sh` 之后 0.071s 返回 127
4. **连续两轮推测落空就停手去搜** —— 关键词用「退出码 + 宿主环境 + 具体命令」，例如 `msys2 cp exit 127 github actions`。抽象描述搜不到东西
5. **不要靠直觉调参数** —— 本项目三次「优化」全部是负收益：`-j4` 更慢、去掉 update 更慢、ccache 从未生效

## 资源与上限

- 实测 runner：**4 vCPU / 16 GB**，磁盘 220 GB
- 早期注释写的「2 核 7 GB」是过时信息，据此设的 `-j2` 恰好是对的，但理由是错的
- 失败时曾怀疑 OOM 和磁盘满，实测内存空闲 13 GB、磁盘占用 4.7/220 GB，**均不成立**

## 耗时波动

各步骤耗时随 runner 负载明显波动，**同一配置**多次运行的区间：

| 步骤 | 区间 |
| --- | --- |
| setup-msys2 | 109–232s |
| 编译 | 378–576s |
| 总计 | 约 8.5–13.5 分钟 |

波动来源是 GitHub 共享 runner 的 **CPU 争抢与网络下载速度**，不是配置问题。

判断某次变慢是否异常，先看是否超出上述区间。**单次运行的数据不足以判断配置优劣** —— 本项目早期「`-j4` 更慢」「去掉 `update` 更慢」两条结论都是各取一次运行对比得出的，置信度有限，仅作参考。`-j2` 与 `update: true` 的保留理由是安全性（规避链接内存峰值、规避 ABI 错配），性能层面的依据并不可靠。
