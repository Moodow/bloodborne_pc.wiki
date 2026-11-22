# 换机器的环境准备

按顺序做完这几步，才能构建和发布。每一步都附了「为什么」，因为其中几个坑的症状极具误导性。

## 1. 网络：GitHub 直连不通时

国内网络下 `github.com` 的 443 常常 TLS 握手失败。使用 Steam++（Watt Toolkit）之类的加速器时，它通过**修改 hosts 把一批域名指向 127.0.0.1**，再在本地 443 起反向代理。因此请求必须**绕过**系统代理直连，hosts 才会生效。

### 症状：`curl: (35) SSL connect error`

这**不是**网络不通。常见真因是 Windows 的 Schannel 在做证书吊销检查（CRL/OCSP）时，因为反代环境连不到吊销服务器而失败：

```
schannel: next InitializeSecurityContext failed: CRYPT_E_NO_REVOCATION_CHECK (0x80092012)
```

解决：

```bash
curl --ssl-no-revoke https://api.github.com/rate_limit
```

### gh / git 要走直连

```bash
env -u HTTPS_PROXY -u HTTP_PROXY -u https_proxy -u http_proxy NO_PROXY='*' gh auth status
```

gh 是 Go 写的，自带 TLS 栈不查 CRL，所以只需要清掉代理变量。IDE 或工具链注入的 `HTTPS_PROXY` 会让它连到错误的出口。

### 验证连通性

```bash
curl --ssl-no-revoke -o /dev/null -w "%{http_code}\n" https://github.com/login/device   # 期望 302
curl --ssl-no-revoke -o /dev/null -w "%{http_code}\n" https://api.github.com/rate_limit # 期望 200
```

## 2. GitHub CLI

```bash
winget install --id GitHub.cli -e
gh auth login --hostname github.com --git-protocol https --web --scopes repo,workflow,read:org
gh auth setup-git        # 让 git clone/push 复用 gh 的凭据
```

- **`workflow` scope 必须有**，否则推送 `.github/workflows/*` 会被 GitHub 直接拒绝
- 装完 gh 后当前终端可能还找不到命令，新开一个终端或用绝对路径 `"/c/Program Files/GitHub CLI/gh.exe"`
- `device flow` 需要打开 `https://github.com/login/device` 输入一次性验证码；如果用 `--web` 时卡在 token 交换，检查代理变量是否已清

### 不要做的事

不要尝试从系统凭据管理器或已登录的 GUI 客户端里套取 token。这类操作会被安全策略拦截，也属于越权。需要凭据就让 gh 自己登录一次。

## 3. 构建工具链

MSYS2 CLANG64 + LLVM。CI 上的安装列表见 `.github/workflows/build.yml` 的 `install:` 段，本地照装即可。

**本机可能同时存在两套 MSYS2**，这是最隐蔽的坑：

- `setup-msys2` 的 `release: true` 会把工具链装到临时目录（映射为 `/clang64`）
- `C:\msys64` 可能是系统预装的**另一个版本**

`msys2-env.sh` 会把 `$msys2_root/usr/bin` 插到 `PATH` 最前面。如果 `MSYS2_ROOT` 指向了版本不匹配的那一套，`cp`、`ls` 等 coreutils 会因为 `msys-2.0.dll` 版本不符而 exec 失败，bash 报 **127**。

判断方法：

```bash
type -a cp
# 第一项若不是 /usr/bin/cp，就是解析到了别处
/c/msys64/usr/bin/cp --version   # 单独执行若返回 127，即确认是版本错配
```

处理：本地指向真实的那套（默认 `/c/msys64`）；CI 上指向不存在的路径让它跳过注入，详见 [CI](CI)。

## 4. Python（仅发版需要）

`packaging/windows/package.sh` 用 PyInstaller 冻结启动器，必须是 **Windows 原生 Python 3.14**（不是 MSYS2 自带的那个）。版本号写死在脚本的 `PYTHON_VERSION`，装成别的版本会被直接拒绝并报错退出。

CI 用 `actions/setup-python@v5` 装 3.14，再通过 `WINPYTHON` 环境变量传入。本地可用 `WINPYTHON=C:\path\to\python.exe` 指定。

**另需一个带 tkinter 的 Python（3.12 即可，不必 3.14）**：提交前的启动器检查（`tools/check_launcher.py`）
要开 Tk 窗口，MSYS2 自带的 Python 和「WindowsApps」里的那个都没有 tkinter。本机是
`%LOCALAPPDATA%\Programs\Python\Python312\python.exe`；钩子会自己在 PATH 里找，找不到就设
`BBPORT_PYTHON` 指过去。同一个解释器也可以用来把「操作」页从源码渲染出来看版式（改 UI 后必做）。

## 5. 快速自检

```bash
gh auth status                                  # 应显示 Logged in，且 scopes 含 workflow
type -a cp                                      # 首项应为 /usr/bin/cp
command -v clang cmake ninja pkg-config          # 四个都应有输出
python -c "import sys; print(sys.version_info[:2])"   # 发版机器上应为 (3, 14)
git config core.hooksPath                       # 应为 .githooks（提交闸门，每个 clone 设一次）
python -c "import tkinter"                      # 启动器检查要它；报错就换解释器
```

