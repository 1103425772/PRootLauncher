# PRoot Launcher

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Android](https://img.shields.io/badge/Android-8.0%2B-green.svg)](https://github.com/1103425772/PRootLauncher/releases)

**在 Android 上跑完整 Linux，不用 root。**

<p>
<img src="docs/screenshots/01-main-running-window.jpg" width="24%" />
<img src="docs/screenshots/02-multitab.jpg" width="24%" />
<img src="docs/screenshots/03-neofetch-x86_64.jpg" width="24%" />
<img src="docs/screenshots/04-neofetch-armv7.jpg" width="24%" />
</p>

当前版本 **v39.7.75 / 1.19.0**（versionCode 175）。下载见 [Releases](https://github.com/1103425772/PRootLauncher/releases)。

---

## 它能做什么

| 能力 | 说明 |
|---|---|
| **下载即跑** | 主界面填 rootfs 下载链接（`.tar.gz` / `.tar.xz`）或选本地文件，自动解压、修权限、识别发行版 |
| **真终端，不是玩具** | 接入 Termux `terminal-emulator` / `terminal-view` 源码 + `libtermux.so`，完整 pty、ANSI 彩色、光标、退格、Ctrl 组合键都正常 |
| **网页终端** | 内置 ttyd 式 web 终端（xterm.js + pty + WebSocket），浏览器直接开，多标签、可缩放字号；**默认直接进容器**，不是宿主 shell |
| **多标签** | 单个窗口最多 5 个终端会话，标签栏点击切换，长按关闭 |
| **快捷键栏** | `ESC` `TAB` `CTRL` `HOME` `↑` `END` `PGUP` `←` `↓` `→` `PGDN`；`CTRL` 是 toggle，点亮后下一次按键自动带修饰 |
| **X11 图形链路** | Xvfb + prlx 自带截图流：网页里每个 X 窗口 = 一个独立窗口，实时 JPEG 推流，触控与键盘直接打到 X |
| **Wayland 图形链路** | sway（headless）+ wayvnc 多输出：每个虚拟输出 = 网页里一个独立窗口，内置 RFB 客户端，手势和 X11 一模一样 |
| **网页桌面** | Manjaro 风 Web 桌面（`127.0.0.1:8900`），应用图标、窗口管理、终端、文件、设置都在里面 |
| **跨架构** | 内置 QEMU（arm64 + arm 32 位两套），自动探测 rootfs 架构，天玑 7300 上跑 `ubuntu-amd64` 的 `apt update` 实测正常 |
| **声音** | 内置 pulseaudio 17.0 + AudioTrack 桥接，走 AAudio 降级链，Android 16 正常出声 |
| **本地 API** | 一套 REST + WebSocket + 裸 TCP 三种接入，所有功能都能远程调用 |
| **自定义 DISPLAY** | 主界面可填任意 `DISPLAY`，也可按单次会话覆盖 |
| **主题** | Material 3，预设色 + 任意 HEX，浅色/深色/跟随系统 |

---

## 快速开始

1. 从 [Releases](https://github.com/1103425772/PRootLauncher/releases) 下载对应包：
   - `PRootLauncher-v39.7.77-arm64-v8a.apk`（67 MB）—— 绝大多数手机（arm64）
   - `PRootLauncher-v39.7.77-armeabi-v7a.apk`（61 MB）—— 老 32 位设备
   - `PRootLauncher-v39.7.77-universal.apk`（120 MB）—— 两种 ABI 都要时用这个

   分 ABI 的包里只装本架构的运行时：arm64 包不带 32 位的 audio / proot /
   termux-exec / qemu 依赖，armv7 包不带 arm64 那套。想在 64 位手机上跑
   **armhf（32 位）rootfs**，请用 universal 包；arm64 包里已经带了
   `lib/arm64-v8a/libqemu_arm.so` 与 proot 的 `loader32`，纯 proot 场景仍可跑 32 位 rootfs。
2. **先装扩展包**：桌面和 qemu 都不内置了。App 主界面右上角点「扩展」→「安装 zip」，
   选 `webdesk.zip`（桌面）；要跑异构 rootfs 再加 `qemu-arm64.zip`（或 `qemu-armv7.zip`）。
   三个包都在同一个 Release 里。
3. 安装后打开 App，主界面已预填 Alpine 官方源地址，直接点「下载并解压」。
4. 列表里出现的发行版点「启动」进终端，输 `neofetch` 试试。
5. 想跑图形桌面，打开浏览器访问 `http://127.0.0.1:8900`，用网页桌面里的
   「Wayland 多窗口」或 xapp 图标。

装应用需要给「所有文件访问权限」，否则解压 rootfs 会失败。

> 装新 APK 后请把 App 后台**完全划掉再重开**，否则可能仍跑着旧的 `libprlx.so`。
> 面板日志里 `[prlx] ver=` 那行就是当前实际运行的版本。

---

## 网页终端

工具栏从左到右：

| 按钮 | 作用 |
|---|---|
| `容器` | 进入当前选中的 rootfs（**默认模式**） |
| `本机` | App 进程自己的 Android shell（提示符在 `files/tmp`，不是容器） |
| `宿主` | 宿主侧命令执行（Arch 检测 + qemu 前导），不进容器 |
| 容器下拉 | 选中 rootfs；改动下拉会立刻新开会话 |
| `QEMU · 自动` | 按 rootfs 架构自动选模拟器；`不使用` = 纯宿主架构 |
| `检测` | 打印宿主 / 容器架构、`/opt/qemu` 就绪情况 |
| `新建终端` | 用当前容器重开一个会话 |
| `真实模拟` | Tiny Container：伪造 `/proc`、`/sys`、selinux，绕过容器检测 |
| `新窗口` | 另开一个终端窗口，不影响当前会话 |
| `启动音频` | 起 pulseaudio 桥接 |
| `局域网` | 打印本机与局域网入口地址 |
| `X11` | 只给手动启动 Xvfb 的命令（**不再自动启动**） |
| `诊断` | 容器 / X / 通道一次性体检，结果直接打印在终端 |
| `清屏` | 清屏 |

**默认进容器。** v39.7.71 之前，终端初始化完会直接连 App 自己的宿主 shell，
下拉里选着容器却落到 `files/tmp`；现在启动时先等 `/api/roots` 就绪，
用选中（或默认）的容器开会话，一个 rootfs 都没有才回退宿主 shell。

**Xvfb 改为手动。** X11 只是可选链路，Wayland 会话根本不需要 X 服务。
终端页不再自动探测、也不代你启动 Xvfb；点 `X11` 按钮只会显示一条可复制的命令：

```bash
Xvfb :99 -screen 0 1280x720x24 -nolisten tcp -ac -noreset &
```

在容器里手动执行它即可。xapp / xwin 页面打开时仍会「连不上才起」地确保 X 可用；
你自己起的 Xvfb 只要能被连上，prlx 不会去动它。

**快捷键栏**
底部一排 `ESC TAB CTRL HOME ↑ END PGUP ← ↓ → PGDN DEL`。
`CTRL` / `ALT` 点一下高亮，下一次按键自动加修饰，按完自动取消。
`vim`、`less`、`top`、`htop` 都能正常用。

**最小化 vs 退出**
- `-` 按钮 / 返回键 → 回主界面，容器继续在后台跑
- `退出` 按钮 → 结束会话，收回资源

---

## 图形桌面

两条链路互相独立，端口不冲突，可以同时开。

### X11（Xvfb + 实时流）

1. 容器里装依赖：`apt-get install -y xvfb xterm`（或你发行版对应包名）。
2. 起 Xvfb：见上一节的手动命令，或让 xapp 页面自己确保。
3. 网页桌面打开 `xapp`，里面每个 X 窗口会实时推流过来。

- 画面：`GET /api/xwin/list` 列窗口，`WS /api/xwin/ws?win=&fps=&q=&scale=` 推 JPEG 帧
- 输入：`POST /api/xwin/input`，`{win, mode, rx, ry, button, key, text}`
- 手势：**单指=左键**、**长按=右键**、**双指=中键**、`⌨` 调输入法
- 「缩放」= 改远端窗口尺寸（`ConfigureWindow` 夹到屏幕内），不是把画面放大

### Wayland（sway headless + wayvnc）

1. 容器里装：`apt-get install -y --no-install-recommends sway wayvnc foot fonts-noto-cjk`
2. 网页桌面打开「Wayland 多窗口」面板，选 `2 窗 / 3 窗 / 4 窗`，点「启动」。
3. 面板显示「运行中 · N 个虚拟输出」后，在**新开的终端**里起程序：

```bash
foot &
```

4. 程序落到某个输出，网页桌面会自动多出一个窗口（标题就是程序标题）。

原理与要点：

- sway 用 `WLR_BACKENDS=headless`、`WLR_HEADLESS_OUTPUTS=N`、`WLR_RENDERER=pixman`
- 每个输出一个 wayvnc 实例（`-r -f 30 -o HEADLESS-N 127.0.0.1 590N`）
- sway 在 proot 里会因 `setuid(0)` 假成功而拒绝启动，prlx 会写一个
  `/usr/local/lib/prlx-noroot.so` 垫片（stub `setuid/setgid/setresuid/setresgid` 返回 -1）
- runtime 目录固定 `/tmp/prlx-wayland`，启动脚本会把实际
  `XDG_RUNTIME_DIR` / `WAYLAND_DISPLAY` 落盘到 `/tmp/prlx-wayland/env`
- 网页终端、桌面图标启动、通用命令三条入口都会自动注入这两个变量；
  已经开着的旧终端可以手动接上：

```bash
set -a; source /tmp/prlx-wayland/env; set +a
```

- 手势与 X11 一致：单指=左键、长按=右键、双指=中键、`⌨` 输入法
- 手动起完想让网页接管，先打一次状态接口，prlx 会从 socket 反推并开始轮询：

```bash
curl -s "http://127.0.0.1:8900/api/wayvnc/status?fresh=1"
```

**「未启动」和「0 fps 灰块」怎么来的（v39.7.73 已修）**

启动脚本原来只删 runtime 里的 socket 文件，不清理上一轮的 sway / wayvnc 进程。
旧实例还占着 5901..590N 时，新实例 bind 失败直接退出（日志里就是 `wayvnc1=no`），
而网页连上的其实是旧合成器的输出 —— 那里面没有新起的窗口，画面永远不变，
表现正好是「实时 0 fps」加一块灰底。现在：

- 脚本第一件事就是 `pkill` 上一轮的 `wayvnc` / `sway`，等端口释放再起新的
- 多实例**顺序启动**（每个间隔 1.2 秒）：真机上三个实例同一毫秒起，只有最后一个能抢到 seat，
  5901/5902 会秒退、5903 正常；顺序起 + 每一路最多重试 3 次后才判定失败
- 端口检测不再读 `/proc/net/tcp`（Android 的 SELinux 下容器里通常是空表，
  旧逻辑会把刚起好的实例误判成「未监听」直接杀掉），只按进程存活判定
- 某一路最终失败时，它自己的日志尾部会被搬进主日志（`[prlx] wvN 最终失败：…`）
- 面板标题显示 `运行中 · M/N 个输出可连`，每一路带一个绿/红点；
  红点那一路点「补拉」就单独重拉（`POST /api/wayvnc/output/relaunch {"out":1}`）
- 网页流端加了 5 秒读超时：连续 15 秒没有帧就直接报错并附上 wayvnc 日志，
  不再假装 0 fps 挂着

**启动诊断**（面板「启动诊断」或 `GET /api/wayvnc/dbg`）分段输出：

| 段 | 内容 |
|---|---|
| `HOST` | 宿主侧 rootfs / tmp 路径 / 架构 |
| `SOCKETS` | runtime 目录里的 socket 真伪 |
| `LOG` | 合成器日志尾部（含 `[prlx] ver=` 版本行） |
| `WVNC` | 每个 wayvnc 实例日志 |
| `PORTS` | 5901–5906 监听状态（读 `/proc/net/tcp` 与 `tcp6`，仅供参考，Android 上可能为空） |
| `WVCHK` | 主动自检：`--version`、依赖库、前台跑一个 5999 测试实例并给出 `probe_rc` |
| `GUEST` | 容器内二进制 ELF 架构 |

`probe_rc=124` 是超时（前台挂起不服务）；`139` 是崩；`1` 是自己退出。

---

## 本地 API

主界面「本地 API」开关打开后，App 会在本机起两个端口，一套逻辑三种接入：

| 通道 | 地址 | 说明 |
|---|---|---|
| HTTP REST | `http://127.0.0.1:8765/api/v1/...` | 查询、管理 |
| WebSocket | `ws://127.0.0.1:8765/api/v1/ws` | 通用控制，一行一个 JSON 请求 |
| WebSocket（终端） | `ws://127.0.0.1:8765/api/v1/sessions/{id}/ws` | 终端双向流，含回滚快照 |
| 裸 TCP | `tcp://127.0.0.1:8766` | 一行一个 JSON，`nc` 可直接用 |

**默认不需要 token**：服务只监听 `127.0.0.1`，本机任何程序直接访问即可。只有打开「允许局域网访问」（绑定 `0.0.0.0`）时才要求 token，此时用 `X-Api-Token` 请求头或 `?token=` 传入。

### 容器端

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/api/v1/status` | 版本、端口、会话数、当前 DISPLAY |
| GET | `/api/v1/settings` | 读 DISPLAY / X11 开关 |
| POST | `/api/v1/settings/display` | 写自定义 DISPLAY，`{"display":":1"}` |
| POST | `/api/v1/settings/x11` | 开关 X11 注入，`{"enabled":true}` |
| GET | `/api/v1/rootfs` | 列出已安装 rootfs |
| POST | `/api/v1/rootfs` | 异步下载并解压，`{"url":"...","name":"可选"}`，返回 task |
| DELETE | `/api/v1/rootfs/{name}` | 删除 |
| POST | `/api/v1/rootfs/{name}/rename` | 重命名，`{"to":"新名字"}` |
| GET | `/api/v1/tasks/{id}` | 下载任务进度（`percent` / `stage` / `state`） |
| GET | `/api/v1/sessions` | 列出会话 |
| POST | `/api/v1/sessions` | 起会话，`{"rootfs":"alpine-x86_64","cmd":"可选","display":":1"}` |
| GET | `/api/v1/sessions/{id}` | 会话详情 |
| DELETE | `/api/v1/sessions/{id}` | 结束会话 |
| POST | `/api/v1/sessions/{id}/input` | 写入按键，`{"data":"ls\n"}` |
| GET | `/api/v1/sessions/{id}/output?since=N&limit=200` | 增量读输出 |
| POST | `/api/v1/exec` | 一次性执行命令，`{"rootfs":"...","cmd":"uname -a","timeout":30000}` |
| GET/POST | `/api/v1/forward` | 列 / 加端口转发，`{"listen":8080,"port":80}` |
| DELETE | `/api/v1/forward/{id}` | 删转发 |

### 增强包（网页桌面，端口 8900）

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/api/info` | 版本、DISPLAY、X socket、内存、uptime |
| GET | `/api/roots` | 网页里的容器列表 |
| GET | `/api/term/new` | 新建容器会话（返回 App 侧 ws 地址） |
| POST | `/api/exec` | 容器内一次性执行 |
| GET | `/api/diag` | 容器 / X / 通道体检 |
| GET | `/api/xvfb/status` | X 服务状态（手动启动前可查） |
| POST | `/api/xvfb/start` | 起一个带 `-listen tcp` 的 Xvfb |
| GET | `/api/xwin/list` | X 窗口列表 |
| WS | `/api/xwin/ws?win=&fps=&q=&scale=` | X 窗口实时 JPEG 流 |
| POST | `/api/xwin/input` | `{win,mode,rx,ry,button,key,text}` |
| GET | `/api/wayvnc/status?fresh=1` | Wayland 状态（sockets/outputs/running） |
| POST | `/api/wayvnc/start` | 启动 sway + wayvnc 多输出 |
| GET | `/api/wayvnc/dbg` | 分段启动诊断 |
| GET | `/api/wayvnc/windows` | 输出 → 窗口映射 |
| WS | `/api/wayvnc/stream/<out>` | 单输出 JPEG 流（先发 `{"t":"geo"}`） |
| POST | `/api/wayvnc/input` | `{out,mode,rx,ry,button,key,text}` |
| POST | `/api/wayvnc/output/relaunch` | 单独重拉某一路输出，`{"out":1}` |

### 用 curl 走一遍

```bash
curl -s http://127.0.0.1:8765/api/v1/status
```

```bash
curl -s -X POST -H "Content-Type: application/json" -d '{"rootfs":"ubuntu-rootfs-arm64"}' http://127.0.0.1:8765/api/v1/sessions
```

```bash
curl -s -X POST -H "Content-Type: application/json" -d '{"rootfs":"ubuntu-rootfs-arm64","cmd":"uname -a"}' http://127.0.0.1:8765/api/v1/exec
```

### 用裸 TCP

```bash
nc 127.0.0.1 8766
{"method":"GET","path":"/api/v1/status"}
```

### 自定义 DISPLAY

`POST /api/v1/settings/display {"display":":1"}` 或主界面输入框设置后，下次点 X11 / 起会话会：

1. 把 X server 真正启动在 `:1`（不是像以前硬编码 `:0`）；
2. 容器内注入 `DISPLAY=:1`；
3. `.X11-unix/X1` 通过 proot bind 进 rootfs 的 `/tmp/.X11-unix`。

> 只支持本地编号写法（`:0` / `:1` / `:2`）。`127.0.0.1:10.0` 这种会归一化成 `:10`。

### 端口转发

`POST /api/v1/forward {"listen":8080,"port":80}` 之后，本机 `:8080` 会转发到容器里的 `:80`，用来把容器内的服务（ttyd、HTTP 应用）暴露出来。

---

## 命令行客户端 prl（静态）

Release 附 `prl-cli` 源码，含三个静态二进制（arm64 / armv7 / amd64）：

```bash
./prl-arm64 status
```

```bash
./prl-arm64 ls
```

```bash
./prl-arm64 start ubuntu-rootfs-arm64 --display :1
```

```bash
./prl-arm64 attach s01
```

```bash
./prl-arm64 exec ubuntu-rootfs-arm64 uname -a
```

```bash
./prl-arm64 bridge s01 --listen 7001
```

全部命令见 `./prl-arm64 help`。零第三方依赖，可静态运行在任意 Linux（含 Termux）。

---

## 跨架构模拟

不用手动配 qemu。启动时自动 `detectRootfsArch` 探测 rootfs 真实架构，和目标架构不一致就自动纠正，然后引导对应 `qemu-user`。

支持 `x86_64` / `i386` / `arm` / `aarch64` / `m68k` / `ppc` / `ppc64` / `riscv64` / `riscv32`，已自动隐藏与本机相同的架构。

**为什么必须内置、不能放 files 目录**
Android 16 的 W^X 禁止从 app 私有 `files/` 目录 mmap 可执行 `.so`，导致
`CANNOT LINK EXECUTABLE libqemu_x86_64.so: library "libandroid-shmem.so" not found`。
所以：

- 全部 qemu 二进制和依赖库打进 `nativeLibraryDir`（`jniLibs/`）
- 无版本号后缀的库直接复制进 `jniLibs/`
- 带 SONAME 版本号的库（`libglib-2.0.so.0`、`libdw.so.1`、`libz.so.1` 等）AGP 会按 `lib*.so` 规则过滤，改用 ndk-build `PREBUILT` + `LOCAL_MODULE_FILENAME` 编译，再用 `zip -0 -r` 追加进 APK 的 `lib/<abi>/`

`assets/qemu/arm64/lib/` 23 个库，`assets/qemu/arm/lib/` 22 个库。

---

## 扩展包（桌面 / qemu / 自定义站点）

从 v39.7.77 起，**Web 桌面和 qemu 依赖库不再打进 APK**，改成 zip 扩展包，装到
`/data/data/com.proot.launcher/files/ext/<id>/`。这样 APK 只留必要的运行时，想用什么装什么。

### 官方三个包

| 包 | type | 大小 | 作用 |
|---|---|---|---|
| `webdesk.zip` | `webdesk` | 20 MB | Web 桌面（8900 的首页），必须有 `files/index.html` |
| `qemu-arm64.zip` | `qemu` | 51 MB | QEMU8 全量：35 个 static-pie 二进制 + 23 个依赖库（64 位宿主） |
| `qemu-armv7.zip` | `qemu` | 45 MB | QEMU8 全量：35 个静态二进制 + 22 个依赖库（32 位宿主） |
| 自定义 | `web` | 任意 | 你的静态站点，装完挂在 `/ext/<id>/` |

> qemu 扩展包里的 35 个 `qemu-<arch>` 与你之前给我的那两份是同一批文件。
> APK 里的 `lib/…/libqemu_*.so` 是它们的**可执行副本**（Android 10+ 禁止从应用数据目录
> `execve`，只有随 APK 安装到 `nativeLibraryDir` 的 `lib*.so` 才能执行），所以模拟器本体
> 仍然内置；扩展包提供完整一套 + 依赖库，可以离线备份、在容器里直接调用。

### 安装

1. **App 主界面右上角「扩展」按钮**（v39.7.77 起）：点系统文件选择器挑 zip，本地解压安装；
   列表里可以直接卸载。不依赖 prlx 是否在跑。
2. **桌面里也有「扩展」应用**：同样的列表 / 上传 / 卸载，走 `127.0.0.1:8900` 的 API。
3. **没装桌面时**：打开 `http://127.0.0.1:8900/` 会看到安装引导页，可以选本地 zip 或填 zip 直链。
4. **命令行**（手机上有 curl 就行）：
   ```
   curl -X POST --data-binary @webdesk.zip "http://127.0.0.1:8900/api/ext/install?name=webdesk.zip"
   curl -X POST "http://127.0.0.1:8900/api/ext/install?url=https://example.com/webdesk.zip"
   curl "http://127.0.0.1:8900/api/ext/list"
   curl -X POST "http://127.0.0.1:8900/api/ext/uninstall?id=webdesk"
   ```

### 包格式

```
myext.zip
├── manifest.json      # 必须在根目录
└── files/…            # 任意内容，装完是 files/ext/<id>/files/
```

`manifest.json`：

```json
{
  "id": "myext",
  "name": "我的扩展",
  "version": "1.0.0",
  "type": "web",
  "entry": "index.html",
  "desc": "一句话说明"
}
```

| 字段 | 说明 |
|---|---|
| `id` | 必填。小写字母/数字/`_`/`-`，1~32 位，同时是安装目录名 |
| `type` | `webdesk` / `qemu` / `web` / `any` |
| `version` | 任意字符串，扩展页会显示 |
| `entry` | 默认 `index.html` |
| `desc` | 可选 |

安装时会拒绝路径穿越（`../`）、单文件 >256MB、解压总量 >1GB；重复安装同 id 是覆盖（先删旧目录再原子替换）。

### 自己写一个扩展（3 分钟）

```bash
mkdir -p myext/files
cat > myext/manifest.json <<'JSON'
{"id":"myext","name":"我的扩展","version":"1.0.0","type":"web"}
JSON
echo '<h1>Hello from my ext</h1>' > myext/files/index.html
cd myext && zip -r ../myext.zip manifest.json files
```

装进去后访问 `http://127.0.0.1:8900/ext/myext/`（`/ext/myext` 会 302 到 index.html）。
`type=any` 也一样挂载，区别只是语义；`type=webdesk` 会接管根路径，`type=qemu` 供模拟器用。

桌面包就是 `manjaro-ui/dist` 整个塞进 `files/`：

```bash
mkdir -p webdesk && cp -a manjaro-ui/dist webdesk/files
cp manifest-webdesk.json webdesk/manifest.json
cd webdesk && zip -rq9 ../webdesk.zip manifest.json files
```

## 体积与包内容

v39.7.75 起按 ABI 剪掉冗余资产，三包体积如下（压缩后）：

| 包 | 体积 | 内含运行时 |
|---|---|---|
| arm64-v8a | 67 MB | `assets/{audio,proot,termux-exec}/arm64-v8a` + 35 个 `libqemu_*.so` |
| armeabi-v7a | 61 MB | `assets/{audio,proot,termux-exec}/armeabi-v7a` + 35 个 `libqemu_*.so` |
| universal | 120 MB | 两套都在 |

v39.7.77 起桌面（webdesk）不再 `go:embed` 进 `libprlx.so`（so 从 30.6 MB 降到 9.6 MB），
qemu 依赖库也移出 APK —— 这两样都变成扩展包，见上一节。

`splits.abi` 只切 `lib/`，`assets/` 是全量打包的。所以构建末尾挂了
`pruneSplitAssets`：assemble 之后按 APK 文件名判断 ABI，用 `zip -d` 删掉错配的
`assets/audio/<other-abi>`、`assets/proot/<other-abi>`、`assets/termux-exec/<other-abi>`、
`assets/qemu/<other-host>`，再 `zipalign` + `apksigner` 重签（同一个 debug.keystore）。

`assets/x11/`（内置 `termux-x11.apk` 13.4 MB + `loader.apk`）**已移除**：不再离线内置这个
显示端安装包。要用 Termux:X11 请自行从其 releases 下载安装；X11 主链路是
Xvfb + prlx 自建截图流，不依赖它。`X11Support.installTermuxX11` / `extractLoaderApk`
在资产缺失时抛明确的中文错误，不会空指针。

arm64 包里仍保留 `assets/proot/arm64-v8a/libexec/proot/loader32`（proot 加载 32 位
rootfs 用的 loader），它是唯一一个 32 位 ELF，不是冗余。

## 构建

依赖 JDK 17、Android SDK（platform 36 / build-tools 34.0.0）、NDK 26.1、Go 1.23。

**1. 网页桌面（前端）**

```bash
cd /home/user/manjaro-ui
npx vite build
```

```bash
rm -rf /home/user/prl-src/enhance-src/webdesk
```

```bash
cp -a /home/user/manjaro-ui/dist /home/user/prl-src/enhance-src/webdesk
```

**2. 增强包（Go，交叉编译进 jniLibs）**

arm64：

```bash
cd /home/user/prl-src/enhance-src
```

```bash
export CGO_ENABLED=1
export GOOS=android
export GOARCH=arm64
export CC=/home/user/android-sdk/ndk/26.1.10909125/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android24-clang
```

```bash
go build -ldflags="-s -w -extldflags=-Wl,-z,max-page-size=65536" -o /home/user/prl-src/app/src/main/jniLibs/arm64-v8a/libprlx.so .
```

armv7：

```bash
export GOARCH=arm
export GOARM=7
export CC=/home/user/android-sdk/ndk/26.1.10909125/toolchains/llvm/prebuilt/linux-x86_64/bin/armv7a-linux-androideabi24-clang
```

```bash
go build -ldflags="-s -w -extldflags=-Wl,-z,max-page-size=65536" -o /home/user/prl-src/app/src/main/jniLibs/armeabi-v7a/libprlx.so .
```

> 输出目录必须是 `app/src/main/jniLibs/<abi>/`。编到别处 gradle 不会带进 APK。
> 改过 so 后先删掉合并中间产物，避免打到旧包：

```bash
rm -rf /home/user/prl-src/app/build/intermediates/merged_jni_libs /home/user/prl-src/app/build/intermediates/merged_native_libs /home/user/prl-src/app/build/intermediates/stripped_native_libs
```

**3. APK**

```bash
cd /home/user/prl-src
```

```bash
env JAVA_HOME="/home/user/jdk-17.0.12+7" ANDROID_HOME=/home/user/android-sdk PATH="/home/user/jdk-17.0.12+7/bin:$PATH" /home/user/gradle-dist/gradle-8.11.1/bin/gradle :app:assembleHiRelease -x lintVitalAnalyzeHiRelease -x lintVitalReportHiRelease -x lintVitalHiRelease --no-daemon --console=plain --max-workers=1 -Dorg.gradle.jvmargs="-Xmx1900m -XX:MaxMetaspaceSize=512m"
```

产物在 `app/build/outputs/apk/hi/release/`：`app-hi-arm64-v8a-release.apk`、
`app-hi-armeabi-v7a-release.apk`、`app-hi-universal-release.apk`。

**4. 验签与版本核验**

```bash
/home/user/android-sdk/build-tools/34.0.0/aapt2 dump badging app-hi-arm64-v8a-release.apk | head -1
```

```bash
unzip -p app-hi-arm64-v8a-release.apk lib/arm64-v8a/libprlx.so | strings | grep -o "39.7.71" | head -1
```

```bash
/home/user/android-sdk/build-tools/34.0.0/apksigner verify --print-certs app-hi-arm64-v8a-release.apk | grep SHA-256
```

签名固定用项目内 `keystore/debug.keystore`（`android`/`android`），保证覆盖升级不丢 rootfs。
证书 SHA-256：`84e5e6eafea116099ccfe41af44a03590fd43ee4022fcde9bb552eb8ea0cc0ce`

---

## 目录

```
app/src/
  main/kotlin/com/proot/launcher/
    MainActivity.kt        主界面（Compose Material 3）：下载 / 列表 / 运行中窗口 / 外观
    ThemeSettings.kt       主题：模式 + 种子色 → ColorScheme
  main/java/com/proot/launcher/
    TerminalActivity.java  终端窗口：多标签 / 快捷键栏 / 最小化 / 窗口注册表
    TermuxTerminal.java    Termux 终端封装：pty、修饰键、view 可见性
    WebTerminalActivity.java  ttyd web 终端
    ApiServer.java         本地 API + 增强包托管：/api/v1/* 与 /api/* 桥接
    X11Support.java        X11 双模式启动 + XKB + 版本检测
    ProotInstaller.java    proot 命令拼装 + env 注入（PULSE_SERVER / DISPLAY / QEMU）
    SimConfig.java         enhance.conf / realSim / 启动模板
    ContainerService.java  前台服务：容器会话后台保活
    AudioSupport.java      pulseaudio 启停 + TCP 4713
    AudioBridge.java       AudioTrack ↔ FIFO PCM 桥
    AudioService.java      mediaPlayback 前台服务
    QemuSupport.java       qemu-user 跨架构引导
    GpuSupport.java        llvmpipe / Wayland env（无 VirGL）
    TtydService.java       ttyd web 终端服务
  main/java/com/termux/terminal/    Termux terminal-emulator 源码
  main/java/com/termux/view/        Termux terminal-view 源码
  main/jni/                 termux.c + Android.mk
  main/jniLibs/<abi>/       libproot / libproot_loader / libpulseaudio / libtermux / libprlx / qemu + 依赖
  main/assets/qemu/<abi>/lib/   内置 qemu 运行时（arm64 23 个 / arm 22 个）
  main/assets/audio/<abi>/      pulseaudio 17.0 运行时
  main/assets/proot/            proot 静态二进制
  main/assets/termux-exec/      termux-exec（容器内命令包装）
  hi/AndroidManifest.xml    targetSdk 34
  lo/AndroidManifest.xml    targetSdk 28

enhance-src/                增强包（Go）：webdesk 服务、xwin 流、wayvnc、ttyd
  main.go                   路由与启动
  xwin.go / xstream.go      X 窗口枚举、抓图、输入
  wayvnc.go                 合成器 + wayvnc 多输出编排
  wayvnc_stream.go          RFB 客户端与 JPEG 转码
  vnc_client.go             RFB 握手 / 输入
  env.go                    guestEnv：容器命令与 GUI 的环境注入
  ttyd.go                   web 终端（pty + xterm.js）
  noroot.go / shim/         sway 躲 setuid 的 LD_PRELOAD 垫片
  webdesk/                  前端构建产物（go:embed）

manjaro-ui/                 网页桌面前端（Vue 3 + Vite）
keystore/debug.keystore     固定签名（覆盖升级不丢 rootfs）
```

---

## 兼容性

| 项目 | 状态 |
|---|---|
| Android 16（天玑 7300-Ultra） | 已验证：`ubuntu-rootfs-arm64` 与 `ubuntu-amd64` 跨架构正常 |
| Android 12+ | 支持（W^X 限制已通过 nativeLibraryDir 绕过） |
| Android 9-11 | `lo` 变体 |
| arm64-v8a / armeabi-v7a | 两套 qemu 都内置，离线可用 |
| Xvfb / X11 程序 | 可用，Xvfb 改手动启动；无 GPU，软渲染 |
| sway / wayvnc | 可用，headless + pixman；0.5.x 才支持 `-o` 多输出 |
| VirGL / Mesa Zink 硬件加速 | 不支持，纯 llvmpipe 软渲染 |
| Firefox in proot | 需关闭内容沙箱与 GPU 加速（prlx 已自动注入 `MOZ_DISABLE_*`、`LIBGL_ALWAYS_SOFTWARE`） |

---

## 致谢

打包/借鉴了这些开源项目：

- **[Termux](https://github.com/termux/termux-app)** — `terminal-emulator` / `terminal-view` 源码、`assets/audio/` 内 pulseaudio 17.0 与 libpulse（GPLv2/LGPL）
- **[proot](https://github.com/proot/proot)** — 用户空间 chroot（静态编译，GPLv2）
- **[pulseaudio](https://gitlab.freedesktop.org/pulseaudio/pulseaudio)** — 声音服务器（LGPLv2.1）
- **[Termux:X11](https://github.com/termux/termux-x11)** — X server 与 `app_process` 启动方式
- **[sway](https://github.com/swaywm/sway) / [wlroots](https://gitlab.freedesktop.org/wlroots/wlroots)** — Wayland 合成器
- **[wayvnc](https://github.com/any1/wayvnc) / [neatvnc](https://github.com/any1/neatvnc)** — VNC 服务与 RFB 编码
- **[tur-packages](https://github.com/termux-user-repository/tur)** — qemu-user 跨架构包
- **[Tiny Container](https://github.com/Cateners/tiny_container)** — 「运行带有容器检测的二进制」启动命令参考
- **[PCL](https://github.com/Meloong-Git/PCL)** — 蓝色 UI 风格参考
- **[Compose Material 3](https://developer.android.com/jetpack/androidx/releases/compose-material3)** — UI 组件（Apache 2.0）
- **[XZ for Java](https://tukaani.org/xz/java.html)** — tar.xz 解压（公有领域）

rootfs 由用户自行下载（Alpine / Ubuntu / Debian 等），本仓库不附带 rootfs 二进制。

---

## 许可

本项目**自有代码**采用 [MIT License](LICENSE) —— 可自由使用、修改、商用、再分发，只需保留版权声明。

以下第三方组件**不受 MIT 覆盖**，分别遵循其上游许可，分发时请一并遵守：

| 路径 / 组件 | 上游许可 |
|---|---|
| `app/src/main/java/com/termux/terminal/`、`com/termux/view/` | GPLv2（Termux terminal-emulator / terminal-view） |
| `assets/proot/`、`libproot.so` | GPLv2（proot） |
| `assets/audio/`（pulseaudio 17.0）、`libpulseaudio.so` | LGPLv2.1（pulseaudio） |
| `assets/qemu/`、`libqemu_*.so` | GPLv2（QEMU） |

如果你把本项目改成闭源商业发布，需要先自行替换掉上表列出的 GPL 组件（例如改用系统自带 proot 或自行实现），否则整体分发仍需满足 GPL。
