# Perlica RS - 完整安装指南
### *专为从未接触过终端的用户设计*

> ️ **注意**：**该服务器目前处于积极开发阶段。部分功能可能无法正常工作，这是正常现象。如果遇到问题，请加入 [Discord](https://discord.gg/BE7CwcesZp)。**

---

## 目录

1. [这到底是什么？](#1-what-even-is-this)
2. [所需准备](#2-所需准备)
3. [步骤 1 - 打开终端](#3-步骤1--打开终端)
4. [步骤 2 - 安装 Git](#4-步骤2--安装Git)
5. [步骤 3 - 安装 Rust](#5-步骤3--安装Rust)
6. [第 4 步 - 下载 Perlica RS](#6-step-4--download-perlica-rs)
7. [第 5 步 - 构建服务器](#7-step-5--build-the-server)
8. [第 6 步 - 运行服务器](#8-step-6--run-the-server)
9. [第 7 步 - 连接客户端](#9-step-7--connect-with-the-client)
10. [常见问题](#10-faq)

---

## 1. 这到底是什么？

**Perlica RS** 是一个私有服务器模拟器——基本上是官方游戏服务器的仿制版本，完全运行在您自己的计算机上。您的游戏客户端不再连接到真实的游戏服务器，而是连接到这个模拟器。

它使用 **Rust** 语言编写，这是一种编程语言。你完全不需要了解 Rust——你只需要安装能够让你从源代码*构建*它的工具即可。

---

## 2. 你需要准备什么

开始之前，请确保你拥有：

- 运行 **Windows 10/11**、**macOS 12+** 或 **Linux**（Ubuntu、Fedora、Arch 等）的计算机
- 至少 **2 GB 的可用磁盘空间**（构建 Rust 项目会下载大量文件）
- 稳定的网络连接
- 约 **20–30 分钟** 的耐心（首次构建需要一段时间）

---

## 3. 步骤 1 - 打开终端

终端是一个基于文本的窗口，用于输入命令。本指南中的所有操作都将通过它完成。

### Windows
按下 **Windows 键 + R**，输入 `cmd`，然后按 Enter。将出现一个黑色窗口——那就是命令提示符。

### Mac
按下 **Cmd + Space**，输入 `Terminal`，然后按 Enter。将出现一个白色（或黑色）窗口。

### Linux
按下 **Ctrl + Alt + T**，或在应用程序启动器中搜索"Terminal"。

---

## 4. 步骤 2 - 安装 Git

**"什么是 Git？"** Git 是一款用于从互联网下载代码的工具。你可以把它看作是专门用于代码的高级下载管理器。我们需要它来获取 Perlica RS 的文件。

### Windows

1. 访问 **https://git-scm.com/download/win** —— 下载将自动开始。
2. 打开下载的 `.exe` 文件，连续点击 **"下一步"** ——默认设置即可。
3. 点击 **"安装"**，稍等片刻，然后点击 **"完成"**。
4. 关闭当前命令提示符窗口并打开一个新的（这一点很重要）。
5. 输入 `git --version` 并按回车键——您应该会看到 `git version 2.x.x`。

### Mac

Mac 系统要么已经预装了 Git，要么会自动提示您安装。

1. 打开终端并输入：
```
git --version
```
2. 若 Git 已安装，您将看到版本号。完成！
3. 若未安装，macOS 会弹出窗口询问是否安装 **Xcode 命令行工具**。点击 **"安装"** 并等待完成（此过程需几分钟）。

4. 安装完成后，再次输入 `git --version` 进行确认。

### Linux

打开终端并运行适用于您发行版的命令：

**Ubuntu / Debian / Linux Mint：**
```
sudo apt install git
```

**Fedora / RHEL：**
```
sudo dnf install git
```

**Arch / Manjaro：**
```
sudo pacman -S git
```

系统提示时输入密码（输入时不会显示字符，这是正常现象）。然后通过 `git --version` 确认安装成功。

---

## 5. 步骤 3 - 安装 Rust

**"什么是 Rust？"** Rust 是 Perlica RS 所使用的编程语言。您需要安装它，以便计算机能够将代码*编译*（转换）成可实际运行的程序。

### Windows

1. 访问 **https://rustup.rs**
2. 点击 **"DOWNLOAD RUSTUP-INIT.EXE (64-BIT)"**。
3. 运行下载的文件。此时会打开一个命令提示符窗口。
4. 系统可能会要求您先安装 **Visual Studio C++ 构建工具**——如果是这样，请按照屏幕上的指示进行安装。然后再次运行 Rustup 文件。
5. 当看到带编号的选项时，**输入 `1` 并按回车键** 进行默认安装。
6. 等待安装完成。当提示 **"Rust 已安装并已加入 PATH 环境变量！"** 时，关闭窗口。
7. 打开一个 **全新** 的命令提示符窗口（旧窗口将无法使用）。
8. 输入 `rustc --version` —— 此时应显示版本号。

### Mac & Linux

这两个平台使用相同的单行命令。打开终端并运行：

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

出现提示时，**输入 `1` 并按回车键** 以继续默认安装。

安装完成后，**关闭并重新打开终端**，然后运行：
```
rustc --version
```
您应该会看到版本号。

> ️ **Mac 用户：** 如果出现缺少构建工具的错误，请运行 `xcode-select --install` 并重试。

### 中国大陆用户：配置 Rust 镜像源

如果您在中国大陆，由于网络原因，Rustup 安装和 Cargo 下载依赖可能会非常缓慢甚至失败。您需要配置国内镜像源来解决此问题。

#### 配置 Rustup 镜像（安装 Rust 前）

在运行 Rustup 安装命令**之前**，先设置环境变量以使用国内镜像。选择以下任一镜像：

**RsProxy（字节跳动）：**

**Windows（命令提示符）：**
```
set RUSTUP_DIST_SERVER=https://rsproxy.cn
set RUSTUP_UPDATE_ROOT=https://rsproxy.cn/rustup
```

**Mac / Linux：**
```
export RUSTUP_DIST_SERVER=https://rsproxy.cn
export RUSTUP_UPDATE_ROOT=https://rsproxy.cn/rustup
```

**清华大学镜像：**

**Windows（命令提示符）：**
```
set RUSTUP_DIST_SERVER=https://mirrors.tuna.tsinghua.edu.cn/rustup
set RUSTUP_UPDATE_ROOT=https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup
```

**Mac / Linux：**
```
export RUSTUP_DIST_SERVER=https://mirrors.tuna.tsinghua.edu.cn/rustup
export RUSTUP_UPDATE_ROOT=https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup
```

设置完环境变量后，再按照上方 Windows 或 Mac & Linux 的步骤安装 Rust 即可。

>  **提示：** 上述环境变量仅对当前终端窗口有效。如需永久生效，Windows 请在"系统属性 -> 环境变量"中添加用户变量；Mac / Linux 请将 `export` 命令添加到您的 `~/.bashrc` 或 `~/.zshrc` 文件中。

#### 配置 Cargo 镜像（构建服务器前）

Cargo 是 Rust 的包管理器，构建项目时会从 crates.io 下载依赖包。在国内，您需要配置 Cargo 使用国内镜像源，否则下载会非常缓慢。

Rust 安装完成后，找到或创建 Cargo 的配置文件。文件路径为：

- **Windows：** `C:\Users\你的用户名\.cargo\config.toml`
- **Mac / Linux：** `~/.cargo/config.toml`

用任意文本编辑器打开（若不存在则新建）该文件，添加以下内容（选择其中一个镜像即可）：

**阿里云：**
```toml
[source.crates-io]
replace-with = 'aliyun'

[source.aliyun]
registry = "sparse+https://mirrors.aliyun.com/crates.io-index/"
```

**中国科学技术大学：**
```toml
[source.crates-io]
replace-with = 'ustc'

[source.ustc]
registry = "https://mirrors.ustc.edu.cn/crates.io-index"
```

**上海交通大学：**
```toml
[source.crates-io]
replace-with = 'sjtu'

[source.sjtu]
registry = "https://mirrors.sjtug.sjtu.edu.cn/git/crates.io-index/"
```

**清华大学：**
```toml
[source.crates-io]
replace-with = 'tuna'

[source.tuna]
registry = "https://mirrors.tuna.tsinghua.edu.cn/git/crates.io-index.git"
```

**RsProxy（字节跳动）：**
```toml
[source.crates-io]
replace-with = 'rsproxy'

[source.rsproxy]
registry = "https://rsproxy.cn/crates.io-index"
```

> **提示：** `replace-with` 的值必须与下方 `[source.xxx]` 中的 `xxx` 一致。只需选择一个镜像源添加即可，无需全部添加。

配置完成后，后续执行 `cargo build` 命令时将会自动使用国内镜像源下载依赖包。

---

## 6. 第 4 步 - 下载 Perlica RS

现在我们将使用 Git 下载服务器代码。

> **"克隆"是什么意思？** 在 Git 中，"克隆"只是指将代码的完整副本下载到你的计算机上。

### Windows

1. 在命令提示符中，进入您想要存放文件的文件夹。一个简单的路径：
```
cd C:\
```
*（避免使用包含空格的路径——不要使用 `C:\My Games\`——请使用 `C:\perlica\` 或类似路径）*

2. 运行：
```
git clone https://github.com/Yoshk4e/perlica-rs.git
cd perlica-rs
```

### Mac

1. 在终端中，导航至您的主目录或您希望存放文件的位置：
```
cd ~/Documents
```

2. 运行：
```
git clone https://github.com/Yoshk4e/perlica-rs.git
cd perlica-rs
```

### Linux

1. 在终端中，选择一个位置：
```
cd ~/
```

2. 运行：
```
git clone https://github.com/Yoshk4e/perlica-rs.git
cd perlica-rs
```

---

## 7. 步骤 5 - 构建服务器

这是耗时最长的部分。您将指示 Rust 将所有代码编译成实际可运行的程序。

> ⏱️ **首次运行预计需要 10–25 分钟**。您的 CPU 会处于繁忙状态——这是正常的。仅首次需要这么长时间。

请确保您位于 `perlica-rs` 文件夹内（终端提示符应显示该路径）。

依次运行以下三条命令，并等待每条命令执行完毕：

```
cargo build --bin perlica-config-server --release
cargo build --bin perlica-game-server --release
cargo build --bin perlica-muip-server --release
```

每条命令执行完毕后，你会看到：
```
Finished `release` profile [optimized] target(s) in Xm Xs
```
这表示操作成功。

> **若出现错误**，请查阅[常见问题解答](#10-faq)部分。

---

## 8. 第 6 步 - 运行服务器

您需要同时打开三个终端窗口，每个服务器对应一个窗口。

### 8.1 *配置服务器* *（首次运行时可选）*

服务器在首次运行时会自动生成一个 `Config.toml` 文件。您无需修改该文件即可开始使用。如果您想在以后进行自定义设置，请使用任意文本编辑器打开该文件。

| 设置项 | 作用 |
|---|---|
| `[server] port` | 游戏服务器监听的端口（默认：`1337`） |
| `[world_state]` | 您的起始位置和等级 |
| `[default_team]` | 初始使用的 4 个角色 |
| `[muip] token` | Web 管理面板的密码 - **请务必修改！** |

### 8.2 打开三个终端窗口

- **Windows：** 从"开始"菜单中三次打开命令提示符。
- **Mac：** 打开终端，然后按两次 **Cmd + T** 打开两个新标签页，再将它们拖出为独立窗口。
- **Linux：** 打开终端模拟器三次，或使用标签页。

在每个窗口中，导航至您的 `perlica-rs` 文件夹：

| 操作系统 | 命令 |
|---|---|
| Windows | `cd C:\perlica-rs` |
| Mac | `cd ~/Documents/perlica-rs` |
| Linux | `cd ~/perlica-rs` |

*（请根据您克隆的位置调整路径）*

### 8.3 启动各服务器

#### Windows

**窗口 1：**
```
.\target\release\perlica-config-server.exe
```
**窗口 2：**
```
.\target\release\perlica-game-server.exe
```
**窗口 3：**
```
.\target\release\perlica-muip-server.exe
```

#### Mac & Linux

**窗口 1：**
```
./target/release/perlica-config-server
```
**窗口 2：**
```
./target/release/perlica-game-server
```
**窗口 3：**
```
./target/release/perlica-muip-server
```

三个窗口均应显示日志信息并 **保持打开状态**。若其中一个窗口立即关闭，请查阅[常见问题解答](#10-faq)。

### 8.4 验证所有组件是否正在运行

- 配置服务器 -> 端口 `21041`
- 游戏服务器 -> 端口 `1337`
- 管理面板 -> 在浏览器中打开 **http://127.0.0.1:8080**


---

## 9. 第 7 步 - 连接客户端

游戏客户端默认硬编码连接至官方服务器。您需要一个补丁将其重定向至您的服务器。

1. 从以下链接下载补丁：**https://github.com/Yoshk4e/beyond-patch-universal**
2. 按照该仓库的说明将其应用到您的游戏客户端。
3. 确保三个服务器窗口仍在运行。
4. 启动已打补丁的游戏客户端并登录（您应会看到一个中文小工具弹出）——任意 UID 均可。

---

### GM 命令（管理员作弊码）

使用 **http://127.0.0.1:8080** 上的管理员面板运行命令：

| 命令 | 功能 |
|---|---|
| `help` | 列出所有命令 |
| `heal all` | 完全恢复所有角色生命值 |
| `level 50` | 设置玩家等级（1–100） |
| `tp map01_lv001 469 107 217` | 将你传送至指定位置 |
| `give weapon <template>` | 给你一把武器 |

---

## 10. 常见问题

### "出现缺少 Visual C++ 构建工具的错误"*（仅限 Windows）*

Windows 上的 Rust 需要 Microsoft 的 C++ 工具。解决方法：
1. 访问 **https://visualstudio.microsoft.com/visual-cpp-build-tools/**
2. 下载并运行安装程序。
3. 勾选 **"使用 C++ 进行桌面开发"** 并安装。
4. 重新打开命令提示符并尝试再次构建。

---

### "出现缺少 Xcode 工具的错误"*（仅限 Mac）*

在终端中运行以下命令并等待其完成：
```
xcode-select --install
```
然后再次尝试之前失败的步骤。

---

### "运行服务器时权限被拒绝"*（仅限 Mac/Linux）*

您需要将二进制文件标记为可执行。运行：
```
chmod +x ./target/release/perlica-config-server
chmod +x ./target/release/perlica-game-server
chmod +x ./target/release/perlica-muip-server
```
然后再次尝试运行它们。

---

### "macOS 提示无法打开该应用，因为它来自未识别的开发者"

在 Finder 中右键点击二进制文件 -> **打开** -> 在弹出菜单中再次选择 **"打开"**。每个二进制文件只需执行一次。

或者，运行以下命令移除隔离标记：
```
xattr -dr com.apple.quarantine ./target/release/perlica-*
```

---

### "构建卡住了或似乎冻结了"

其实并没有——Rust 编译在第一次时速度较慢。请在"活动监视器"（Mac）、"任务管理器"（Windows）或 `htop`（Linux）中查看 CPU 活动。请耐心等待，最多可能需要 30 分钟。

---

### "其中一个服务器窗口立即关闭"

服务器在启动时崩溃。请查看其关闭前的错误信息。常见原因：
- **端口已被占用：** 端口 `1337` 或 `21041` 已被其他程序占用。请重启计算机或检查 `Config.toml` 以更改端口。
- **资源缺失：** 请在 `perlica-rs` 文件夹内运行服务器，而非其他位置。
- **配置文件拼写错误：** 删除 `Config.toml` 文件，让系统自动重新生成。

---

### "游戏客户端无法连接"

- 三个服务器窗口必须全部打开并正在运行。
- 客户端补丁必须正确应用。
- 游戏服务器必须运行在 `1337` 端口（请检查 `Config.toml`）。

---

### "构建时出现'nightly 工具链'错误"

运行以下命令以安装项目所需的精确工具链：
```
rustup toolchain install nightly-2026-04-20
```
然后尝试重新构建。

---

### "Windows Defender 删除了客户端补丁或将其隔离"

这是预期的行为，并不意味着补丁本身具有恶意。该补丁通过注入游戏进程并重写其连接的服务器地址来发挥作用——尽管这是完全有意为之，但在杀毒软件看来仍会显得可疑。

解决方法：

1. 打开 **Windows 安全中心** -> **病毒和威胁防护** -> **防护历史记录**。
2. 找到被隔离的项目并点击 **"还原"**。

防止 Defender 再次删除该补丁：

1. 进入 **Windows 安全** -> **病毒和威胁防护** -> **病毒和威胁防护设置**。
2. 滚动至 **"排除项"**，点击 **"添加或删除排除项"**。
3. 点击 **"添加排除项"** -> **"文件夹"**，并选择补丁所在的文件夹。

这将指示 Defender 不再对该文件夹进行处理。您只需执行一次此操作，此后补丁即可正常运行。

---

### "如何更新到最新版本？"

```
git pull
cargo build --bin perlica-config-server --release
cargo build --bin perlica-game-server --release
cargo build --bin perlica-muip-server --release
```

---

### "哪里可以获得更多帮助？"

- **Discord：** https://discord.gg/BE7CwcesZp <- 最佳渠道
- **GitHub Issues：** https://github.com/Yoshk4e/perlica-rs/issues

---

*本指南针对 Perlica RS v0.2.0 编写——相关内容可能已发生变更。请查看 Discord 以获取最新信息。*
