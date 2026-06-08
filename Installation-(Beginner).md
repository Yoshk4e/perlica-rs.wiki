# Perlica RS - Complete Installation Guide
> 中国用户请参阅[此处](https://github.com/Yoshk4e/perlica-rs/wiki/Installation-(Beginner)-CN)
### *For people who have never touched a terminal in their life*

> ️ **Heads up:** This server is under active development. Some things might be broken. That's normal. Join the [Discord](https://discord.gg/BE7CwcesZp) if you get stuck.

---

## Table of Contents

1. [What Even Is This?](#1-what-even-is-this)
2. [What You'll Need](#2-what-youll-need)
3. [Step 1 - Open a Terminal](#3-step-1--open-a-terminal)
4. [Step 2 - Install Git](#4-step-2--install-git)
5. [Step 3 - Install Rust](#5-step-3--install-rust)
6. [Step 4 - Download Perlica RS](#6-step-4--download-perlica-rs)
7. [Step 5 - Build the Server](#7-step-5--build-the-server)
8. [Step 6 - Run the Server](#8-step-6--run-the-server)
9. [Step 7 - Connect with the Client](#9-step-7--connect-with-the-client)
10. [FAQ](#10-faq)

---

## 1. What Even Is This?

**Perlica RS** is a private server emulator - basically a fake version of the official game server that runs entirely on your own computer. Instead of connecting to the real game servers, your game client connects to this instead.

It's written in **Rust**, which is a programming language. You don't need to know Rust at all - you just need to install the tools that let you *build* it from its source code.

---

## 2. What You'll Need

Before you start, make sure you have:

- A computer running **Windows 10/11**, **macOS 12+**, or **Linux** (Ubuntu, Fedora, Arch, etc.)
- At least **2 GB of free disk space** (building Rust projects downloads a lot of stuff)
- A stable internet connection
- About **20–30 minutes** of patience (the first build takes a while)

---

## 3. Step 1 - Open a Terminal

The terminal is a text-based window where you type commands. You'll use it for everything in this guide.

### Windows
Press **Windows key + R**, type `cmd`, and press Enter. A black window will appear - that's the Command Prompt.

### Mac
Press **Cmd + Space**, type `Terminal`, and press Enter. A white (or black) window will appear.

### Linux
Press **Ctrl + Alt + T**, or search for "Terminal" in your app launcher.

---

## 4. Step 2 - Install Git

**"What is Git?"** Git is a tool for downloading code from the internet. Think of it like a fancy download manager specifically for code. We need it to grab the Perlica RS files.

### Windows

1. Go to **https://git-scm.com/download/win** - the download starts automatically.
2. Open the downloaded `.exe` file and keep clicking **"Next"** - defaults are fine.
3. Click **"Install"**, wait, then click **"Finish"**.
4. Close your Command Prompt and open a new one (this is important).
5. Type `git --version` and press Enter - you should see `git version 2.x.x`.

### Mac

Mac either already has Git, or will prompt you to install it automatically.

1. Open Terminal and type:
```
git --version
```
2. If Git is already installed, you'll see a version number. Done! 
3. If it's not installed, macOS will pop up a window asking if you want to install the **Xcode Command Line Tools**. Click **"Install"** and wait for it to finish (this takes a few minutes).

4. Once done, type `git --version` again to confirm. 

### Linux

Open a terminal and run the command for your distro:

**Ubuntu / Debian / Linux Mint:**
```
sudo apt install git
```

**Fedora / RHEL:**
```
sudo dnf install git
```

**Arch / Manjaro:**
```
sudo pacman -S git
```

Type your password when asked (you won't see it being typed - that's normal). Then confirm with `git --version`. 

---

## 5. Step 3 - Install Rust

**"What is Rust?"** Rust is the programming language that Perlica RS is written in. You need to install it so your computer can *compile* (translate) the code into a program it can actually run.

### Windows

1. Go to **https://rustup.rs**
2. Click **"DOWNLOAD RUSTUP-INIT.EXE (64-BIT)"**.
3. Run the downloaded file. A Command Prompt window opens.
4. You may be asked to install **Visual Studio C++ Build Tools** first - if so, follow the on-screen instructions and let it install. Then run the Rustup file again.
5. When you see numbered options, **type `1` and press Enter** to do the default installation.
6. Wait for it to finish. When it says **"Rust is installed and is in your PATH!"**, close the window.
7. Open a **brand new** Command Prompt (the old one won't work).
8. Type `rustc --version` - you should see a version number. 

### Mac & Linux

Both platforms use the same one-liner. Open Terminal and run:

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

When prompted, **type `1` and press Enter** to proceed with the default installation.

Once it finishes, **close and reopen your terminal**, then run:
```
rustc --version
```
You should see a version number. 

> ️ **Mac users:** If you get an error about missing build tools, run `xcode-select --install` and try again.

---

## 6. Step 4 - Download Perlica RS

Now we'll download the server code using Git.

> **"What does 'clone' mean?"** In Git, "cloning" just means downloading a complete copy of the code to your computer.

### Windows

1. In Command Prompt, go to a folder where you want to put the files. A simple spot:
```
cd C:\
```
*(Avoid paths with spaces - don't use `C:\My Games\` - use `C:\perlica\` or similar)*

2. Run:
```
git clone https://github.com/Yoshk4e/perlica-rs.git
cd perlica-rs
```

### Mac

1. In Terminal, navigate to your home folder or wherever you want the files:
```
cd ~/Documents
```

2. Run:
```
git clone https://github.com/Yoshk4e/perlica-rs.git
cd perlica-rs
```

### Linux

1. In Terminal, pick a location:
```
cd ~/
```

2. Run:
```
git clone https://github.com/Yoshk4e/perlica-rs.git
cd perlica-rs
```

---

## 7. Step 5 - Build the Server

This is the part that takes the longest. You're telling Rust to compile all the code into actual runnable programs.

> ⏱️ **Expect 10–25 minutes** the first time. Your CPU will be busy - that's normal. It only takes this long once.

Make sure you're inside the `perlica-rs` folder (your terminal prompt should show it in the path).

Run these three commands **one at a time**, waiting for each to finish:

```
cargo build --bin perlica-config-server --release
cargo build --bin perlica-game-server --release
cargo build --bin perlica-muip-server --release
```

After each one finishes you'll see:
```
Finished `release` profile [optimized] target(s) in Xm Xs
```
That means it worked. 

> **If you see errors**, check the [FAQ](#10-faq) section.

---

## 8. Step 6 - Run the Server

You need **three terminal windows** open at the same time, one for each server.

### 8.1 Configure the server *(optional on first run)*

The server creates a `Config.toml` file automatically on first run. You don't need to touch it to get started. If you want to customize things later, open it in any text editor.

| Setting | What it does |
|---|---|
| `[server] port` | Port the game server listens on (default: `1337`) |
| `[world_state]` | Your starting position and level |
| `[default_team]` | Which 4 characters you start with |
| `[muip] token` | Password for the web admin panel - **change this!** |

### 8.2 Open three terminal windows

- **Windows:** Open Command Prompt three times from the Start menu.
- **Mac:** Open Terminal, then press **Cmd + T** twice to get two more tabs, then drag them out into separate windows.
- **Linux:** Open your terminal emulator three times, or use tabs.

In **each window**, navigate to your `perlica-rs` folder:

| OS | Command |
|---|---|
| Windows | `cd C:\perlica-rs` |
| Mac | `cd ~/Documents/perlica-rs` |
| Linux | `cd ~/perlica-rs` |

*(Adjust the path to wherever you cloned it)*

### 8.3 Start each server

#### Windows

**Window 1:**
```
.\target\release\perlica-config-server.exe
```
**Window 2:**
```
.\target\release\perlica-game-server.exe
```
**Window 3:**
```
.\target\release\perlica-muip-server.exe
```

#### Mac & Linux

**Window 1:**
```
./target/release/perlica-config-server
```
**Window 2:**
```
./target/release/perlica-game-server
```
**Window 3:**
```
./target/release/perlica-muip-server
```

All three windows should show log messages and **stay open**. If one closes immediately, check the [FAQ](#10-faq).

### 8.4 Verify everything is running

- Config server -> port `21041`
- Game server -> port `1337`
- Admin panel -> open **http://127.0.0.1:8080** in your browser


---

## 9. Step 7 - Connect with the Client

The game client is hardcoded to connect to official servers. You need a patch to redirect it to yours.

1. Download the patch from: **https://github.com/Yoshk4e/beyond-patch-universal**
2. Follow that repo's instructions to apply it to your game client.
3. Make sure all three server windows are still running.
4. Launch the patched game client and log in (you should see a chinese widget pop up) - any UID works.

---

### GM Commands (only the tp works all others are broken)

Use the admin panel at **http://127.0.0.1:8080** to run commands:

| Command | What it does |
|---|---|
| `help` | Lists all commands |
| `heal all` | Fully heals all characters |
| `level 50` | Sets your player level (1–100) |
| `tp map01_lv001 469 107 217` | Teleports you to a location |
| `give weapon <template>` | Gives you a weapon |

---

## 10. FAQ

### "I get an error about missing Visual C++ Build Tools" *(Windows only)*

Rust on Windows needs Microsoft's C++ tools. Fix it:
1. Go to **https://visualstudio.microsoft.com/visual-cpp-build-tools/**
2. Download and run the installer.
3. Check **"Desktop development with C++"** and install.
4. Reopen Command Prompt and try building again.

---

### "I get an error about missing Xcode tools" *(Mac only)*

Run this in Terminal and wait for it to complete:
```
xcode-select --install
```
Then try the failed step again.

---

### "Permission denied when running the server" *(Mac/Linux only)*

You need to mark the binaries as executable. Run:
```
chmod +x ./target/release/perlica-config-server
chmod +x ./target/release/perlica-game-server
chmod +x ./target/release/perlica-muip-server
```
Then try running them again.

---

### "macOS says the app can't be opened because it's from an unidentified developer"

Right-click the binary in Finder -> **Open** -> **Open** again in the popup. You only need to do this once per binary.

Alternatively, run this to remove the quarantine flag:
```
xattr -dr com.apple.quarantine ./target/release/perlica-*
```

---

### "The build is stuck or seems frozen"

It's not - Rust compilation is just slow the first time. Look for CPU activity in Activity Monitor (Mac), Task Manager (Windows), or `htop` (Linux). Give it up to 30 minutes.

---

### "One of the server windows closes immediately"

The server crashed on startup. Look for the error message right before it closed. Common causes:
- **Port already in use:** Something else is on port `1337` or `21041`. Restart your computer or check `Config.toml` to change ports.
- **Missing assets:** Run the server from inside the `perlica-rs` folder, not from somewhere else.
- **Config typo:** Delete `Config.toml` and let it regenerate automatically.

---

### "The game client can't connect"

- All three server windows must be open and running.
- The client patch must be applied correctly.
- Game server must be on port `1337` (check `Config.toml`).

---

### "I get a 'nightly toolchain' error during the build"

Run this to install the exact toolchain the project needs:
```
rustup toolchain install nightly-2026-04-20
```
Then try building again.

---

### "Windows Defender deleted or quarantined the client patch"

This is expected and not a sign the patch is actually malicious. The patch works by injecting into the game process and rewriting the server address it connects to - which looks suspicious to antivirus software even though it's completely intentional.

To fix it:

1. Open **Windows Security** -> **Virus & threat protection** -> **Protection history**.
2. Find the quarantined item and click **"Restore"**.

To stop Defender from removing it again:

1. Go to **Windows Security** -> **Virus & threat protection** -> **Virus & threat protection settings**.
2. Scroll down to **Exclusions** and click **"Add or remove exclusions"**.
3. Click **"Add an exclusion"** -> **"Folder"** and select the folder where the patch lives.

This tells Defender to leave that folder alone. You'll need to do this once, and the patch will work from then on.

---

### "How do I update to the latest version?"

```
git pull
cargo build --bin perlica-config-server --release
cargo build --bin perlica-game-server --release
cargo build --bin perlica-muip-server --release
```

---

### "Where do I get more help?"

- **Discord:** https://discord.gg/BE7CwcesZp <- best place
- **GitHub Issues:** https://github.com/Yoshk4e/perlica-rs/issues

---

*Guide written for Perlica RS v0.2.0 - things may have changed. Check Discord for the latest.*
