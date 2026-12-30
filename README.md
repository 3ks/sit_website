<div align="center">

<img src="assets/icon.png" width="96" alt="SIT icon">

# SIT

**Your code, servers and coding agents in one window. And in your pocket.**

SIT puts Git, files, terminals and chats with coding agents side by side, for the folder on your laptop and the one on a
server far away. Close the lid and the agents work on. Pick up your phone and everything is where you left it.

[**Download**](https://github.com/3ks/sit/releases/latest) ·
[Website](https://3ks.github.io/sit_website/) ·
[All releases](https://github.com/3ks/sit/releases)

Windows 10/11 · macOS (Apple silicon, Intel) · Linux and phones in the browser · works on Linux, macOS and Windows machines over SSH

</div>

<p align="center"><img src="media/chat.png" alt="A chat with Claude Code in SIT, waiting for a command to be allowed" width="100%"></p>

## Why SIT

- **Agents you can steer.** Chat with Claude Code, Codex and others in any folder. See each step, answer in place, read the
  diff under the answer, and undo a turn if it went wrong.
- **Every machine alike.** Open a folder where it lives. SIT connects over SSH (your `~/.ssh/config`, including `ProxyJump`
  and `Include`), places a small helper in `~/.sit` without root, and runs Git, terminals and agents there. Nothing to
  clone, nothing to sync, and the server doesn't need internet access.
- **On any screen.** Scan a code and the whole of SIT is on your phone, laid out for your thumb. Tablets and browsers work too.
- **Small and fast.** A native app on the system WebView, not a bundled browser. The installer stays under 20 MB.

## Features

### Chat with coding agents

- Runs the agent you have installed, signed in with your own account: Claude Code, Codex, Google Antigravity, Gemini CLI,
  OpenCode, GitHub Copilot CLI, Cursor CLI, Qwen Code, or your own program that works like Claude Code or speaks
  [ACP](https://agentclientprotocol.com). SIT never sees its credentials.
- Allow or deny commands, answer questions and approve plans in the chat.
- The changes of every turn under its answer, with comments on lines and undo.
- Model, thinking effort and permission mode per chat; context and account limits in view.
- Chats go on after you close SIT. Sessions started in a terminal can be continued.
- On Windows, chats run in WSL or on a server.

### On your phone

<img src="media/phone.png" align="right" width="230" alt="SIT on a phone: what needs you, what is at work, and what is done">

- Nothing to install: allow phone access in SIT and scan the code with the camera.
- What waits for you comes first, from all your servers in one list.
- Read diffs, stage, commit and push; use files, cards, SFTP and the monitor.
- A terminal that scrolls with your finger, even in Claude Code and vim.
- Notifications on the lock screen when an agent asks or is done (needs HTTPS).
- Each device is paired with a one-time code. SIT runs on your machine, with no cloud in between.

<br clear="right">

### Git

- **Commit graph** in a metro-map style that stays fast in very large repositories.
- **Stage precisely** by file, by hunk or by selected lines.
- **Resolve conflicts in place** with a three-way merge editor.
- **Worktrees** to create, switch and remove from the title bar, each with its own terminals and chats.
- **File history** that follows renames, **blame**, and the history of just the lines you selected.

<p align="center"><img src="media/graph-dark.png" alt="The commit graph with branches, tags and worktrees" width="100%"></p>
<p align="center"><img src="media/diff.png" alt="Side-by-side diff of a changed file" width="100%"></p>

### Files and editor

- Language servers for Go, TypeScript, Python, Rust, C/C++, Shell, YAML, JSON, CSS and HTML, running where the code lives
  and installed in one click.
- Navigation as in IntelliJ IDEA, find and replace in files, and edits that save themselves.
- Images and HTML pages open as what they are, on servers too.
- SFTP between any two machines, and drag and drop to and from the desktop.

### Terminal

- Terminals for every worktree, local or remote, backed by a bundled **tmux**: sessions survive a disconnect, a restart or a
  switch to another computer.
- Split panes, your choice of shell, and a notification when a long command finishes.
- Paste a screenshot or any file: SIT saves it on that machine and types the path for you.

### Task cards

- A board with your own lists and labels, kept as Markdown files on the machine of your choice.
- Paste screenshots and files into a card, merge cards, and start a chat with one.

### And more

- A monitor for CPU, memory, load, network, disks and processes, with history.
- Ten styles, light and dark, and window opacity.
- Six languages: English, 简体中文, 繁體中文, 日本語, Français, Español.

<p align="center"><img src="media/graph-light.png" alt="SIT in the light theme" width="100%"></p>

## Install

Download the latest version from [Releases](https://github.com/3ks/sit/releases/latest).

| Platform | File |
|---|---|
| Windows 10/11 (x64) | `SIT-<version>-windows-amd64-setup.exe` (installs per user, no admin rights), or the portable `.zip` |
| macOS, Apple silicon | `SIT-<version>-darwin-arm64.dmg` |
| macOS, Intel | `SIT-<version>-darwin-amd64.dmg` |
| Linux, in the browser | `sit-<version>-linux-amd64.tar.gz` or `-arm64.tar.gz`: unpack, run `./sit serve --lan`, scan the code |

The builds are not code-signed yet, so the first launch needs one extra step:

- **Windows**: when SmartScreen says "Windows protected your PC", click **More info → Run anyway**.
- **macOS 15 and later**: open SIT once and dismiss the warning, then go to **System Settings → Privacy & Security**
  and click **Open Anyway**. On macOS 14 and earlier, Control-click the app and choose **Open**.
  If macOS says the app is damaged, run `xattr -dr com.apple.quarantine /Applications/SIT.app`.

**Remote machines** need only SSH access and `git`. SIT installs its helper, `sit-agent`, into `~/.sit` on first connect; if that
machine's platform isn't bundled in the installer, SIT downloads the matching `sit-agent-*` package from the release,
checks its SHA-256 against the value built into the app, and copies it over SSH.

Every release lists the SHA-256 of each file in `SHA256SUMS`.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/3ks/sit/issues).

---

<details>
<summary>About this repository</summary>

This repository is the SIT website. The application and its releases are at [3ks/sit](https://github.com/3ks/sit);
versions up to 0.5.6 were released here.

The site is plain static HTML served by GitHub Pages from `main` (no build step). Preview it locally with
`python3 -m http.server 8000`.

| Path | What it holds |
|---|---|
| `index.html` | The page. All English text lives here. |
| `assets/site.css` | Styles. The colour tokens and style families mirror the app's themes. |
| `assets/site.js` | Language, light/dark and style pickers, interactive demos, release links. |
| `assets/i18n/<lang>.js` | One dictionary per language; a key missing from one falls back to English. |
| `assets/logo.svg`, `assets/icon.png` | Favicon and app icon. |
| `media/` | Screenshots used in this README. |

The download buttons link to `releases/latest` of `3ks/sit`, and on load the page asks the GitHub API for the
latest release to point each button at its file and show the version and size (`REPO` in `assets/site.js`).

</details>
