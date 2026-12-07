# Port Linux

Linux 跨平台移植工具集 —— 收集将其他平台（主要是 Windows/macOS）应用移植到 Linux 的一键脚本与教程。

## 项目简介

很多商业闭源应用只提供更新缓慢的 Linux 版本，或其 Linux 版缺少 Windows/macOS 版的最新功能。本项目收录针对这类应用的移植方案：利用 Electron 等跨平台框架的分层特性，从最新版安装包中提取跨平台业务代码，替换到 Linux 原生运行时上，并重新打包为 rpm/deb（或跨发行版 tar.gz）。

每个移植案例以独立子目录形式收录，包含移植脚本、流程文档与所需源包说明。

## 收录案例

| 案例 | 应用 | 源包 / 底座（平台 · 架构） | 移植方式 | 产物 | 文档 |
|---|---|---|---|---|---|
| [`mimo-desktop/`](mimo-desktop/) | Xiaomi MiMo 桌面客户端 | Linux x64 deb（基底，原生层）+ Windows x64 setup.exe（业务层） | Linux deb + Windows exe 分层移植，内置 node-machine-id 登录修复 | rpm / deb | [README](mimo-desktop/README.md) |
| [`devecostudio/`](devecostudio/) | DevEco Studio（HarmonyOS IDE） | macOS DMG（平台无关 Java）+ Linux x64 命令行工具 + IntelliJ IDEA Linux x64 tar.gz | Mac DMG + Linux CLI 工具 + IntelliJ IDEA Linux 组件重组，IDEA 基线自动解析 | 跨发行版 tar.gz | [README](devecostudio/README.md) |
| [`workbuddy/`](workbuddy/) | 腾讯 WorkBuddy（AI Agent 办公工具） | Linux x64 deb/rpm（官方旧版基底）+ macOS x64 zip（新版业务层） | 基底合并：官方 Linux deb 为基底（rpm 兼容），合并 macOS 新版 zip 的 app.asar，复用基底 Electron runtime 与 Linux 原生模块 | deb / rpm | [README](workbuddy/README.md) |
| [`codearts/`](codearts/) | 华为云 CodeArts 桌面智能体 | macOS arm64 zip（业务层）+ 自建 Electron linux-x64 runtime + CodeArts IDE Linux x64 deb（agent-kernel） | macOS zip 解压 app.asar + Electron Linux runtime；agent-kernel 从 CodeArts IDE Linux deb 提取并经 wrapper 协议转接 | deb / rpm (x64) | [README](codearts/README.md) |
| [`deepseek-harness/`](deepseek-harness/) | DeepSeek Harness（DeepSeek 桌面智能体） | macOS arm64 DMG（业务层）+ 自建 Electron linux-x64 runtime + npm linux-x64 原生包 | macOS DMG / Windows exe 三层移植：app.asar 解压目录运行 + 8 类原生包替换（LibreOffice 走 WASM）+ 自建 primary-runtime（Node / pnpm / CPython + wheels） | deb (x64) / rpm | [README](deepseek-harness/README.md) |
| [`open-design/`](open-design/) | Open Design（本地优先设计工作台） | Windows x64 NSIS exe（业务层）+ 自建 Electron 41.3.0 linux-x64 runtime（可选复用 Linux x64 AppImage 运行时） | Windows NSIS 双层 payload 提取官方发布态业务载荷 + 自建 Electron 41.3.0 linux-x64 运行时，原生模块按 Electron headers 重编译 | deb / rpm (x64) | [README](open-design/README.md) |

各案例 README 均配有 SVG 移植流程图（`assets/port-flow.svg`），可先看图了解整体移植思路。

## 目录约定

每个案例子目录建议包含：

```
<app>/
├── port.sh          # 一键移植脚本（自包含全部逻辑，统一命名）
├── README.md        # 移植原理、用法、产物说明
└── assets/
    └── port-flow.svg  # 移植流程图（统一命名，使用 svg-diagram skill 生成）
```

大型源安装包（`.deb` / `.rpm` / `.exe` / `.zip` / `.dmg` / `.AppImage`）不纳入版本控制，由使用者按各案例 README 自行下载。

## Docker 统一构建

仓库根目录提供统一基础环境镜像 [`Dockerfile`](Dockerfile)（基座 `debian:13`，
预装各案例的全部前置依赖，并预配置中国镜像源：apt 清华 TUNA、npm/bun 走
npmmirror、pip 走清华 PyPI；`WORKDIR /src`）。所有案例用法一致：

```bash
docker build -t port-linux-base .
# 非中国网络环境：docker build --build-arg IS_CHINA=0 -t port-linux-base .

# 在 port.sh 脚本及移植包所在路径下执行
cd workbuddy   # 或 mimo-desktop / deepseek-harness / codearts / devecostudio / open-design
docker run --rm -v "$PWD":/src port-linux-base ./port.sh -p deb
```

产物 deb/rpm 落在各案例目录内（如 `workbuddy/build/`），经 `-v "$PWD":/src` 直接回写宿主机。

`devecostudio/port.sh` 已内置 Docker 自举：在案例目录直接执行 `./port.sh ...`
即自动进入 `port-linux-base`（镜像缺失时尝试用仓库根 `Dockerfile` 构建），
无需手动 `docker run`；加 `--local` 可回到宿主直跑。

## 本地直跑依赖

> 移植过程统一在 Docker 容器内执行（优先使用上述 `port-linux-base` 基础镜像），
> 不依赖宿主环境。各案例前置依赖清单见 [`AGENTS.md`](AGENTS.md)，
> 容器内一键构建命令见各案例 README 的「构建」一节。

本地直跑时，各案例脚本大同小异，通常需要（按案例取舍）：

```bash
# Fedora
sudo dnf install unzip p7zip bsdtar jq tar binutils nodejs npm curl python3 rpm-build

# Debian/Ubuntu
sudo apt install unzip p7zip-full bsdtar jq tar binutils nodejs npm curl python3 dpkg-dev
```

- `unzip` / `p7zip` / `bsdtar`：解压 zip / exe / DMG（`bsdtar` 用于必须保留符号链接的场景）
- `node` + `npx`：通过 `asar@3.2.0` 解压 `app.asar`
- `python3`：icns → PNG 图标转换
- `curl` 或 `wget`：下载源包与运行时
- `ar`（`binutils`）：从官方 deb 提取原生二进制
- `dpkg-deb`：打 deb（缺失时降级用 `ar` + `xz` 手工拼装，二者皆缺才跳过 deb）
- `rpmbuild`：打 rpm（缺失则跳过 rpm）

具体以各案例 README 的「依赖」一节为准；容器内构建的前置依赖以 [`AGENTS.md`](AGENTS.md) 为准。

## 许可证

[Apache License 2.0](LICENSE)
