# 🌌 NebulzOS ✨

A simulated operating system and terminal environment in Python featuring a Virtual Filesystem (VFS), hardware monitoring, built-in apps, and an AI assistant (`Nebulz-AI`).

```
          .:::::::::.        *  .
       .:::::::.::::::.:::..  +
     .:::::.::::::::::::.:::. .
    .::::.::::::::::::::::::.
    :::::.::::::::.::::::::::. *
    :::::.::::::::.::::::::::.
    `::::`::::::::::::::::::'  .
     `:::::`::::::::::::':::' +
       `:::::::`::::::':::''
          `:::::::::'  *    .


```

## ✨ Features

* 🗂️ **Virtual Filesystem (`VFS`)**: Navigate and manage in-memory directories and files (`ls`, `cd`, `pwd`, `mkdir`, `rm`, `cat`, `echo` with `>` redirection).

* 🖥️ **`nebfetch`**: Visual system overview with an ASCII logo, uptime, shell, hardware summary, AI status, and installed apps.

* ⚙️ **Cross-Platform Hardware Info**: Reads CPU, RAM, and disk metrics across Linux (`/proc/cpuinfo`, `/proc/meminfo`, `shutil.disk_usage`) and Windows (`GlobalMemoryStatusEx` via `ctypes`, `shutil.disk_usage`).

* 🔄 **Process Tracking**: Inspect active and finished processes (`ps`) across system components, built-in apps, and AI chat sessions.

* 🧩 **Built-In Applications (`apps`)**:

  * 📝 `notepad` — Lightweight text editor backed by the VFS (`:salvar` / `:cancelar`).

  * 🧮 `calc` — Interactive and one-line math expression calculator.

  * 📊 `sysmon` — Hardware summary, uptime, and process list monitor.

  * ✅ `tarefas` — Quick task list manager (`add` / `done`).

* 🤖 **Nebulz-AI (`ai` / `ai chat`)**:

  * 💬 Interactive chat loop with conversation history and live system context.

  * ⚡ Natural-language triggers to run shell commands or read/create files inside the VFS.

  * ✨ **Gemini API** integration (configurable via `NEBULZ_AI_MODEL`, defaulting to `gemini-2.5-flash`) with local core fallback and error reporting.

## 🚀 Getting Started

### 1. 📥 Clone the repository and enter the project directory

```
git clone https://github.com/MoonzUw/nebulzos.git
cd nebulzos


```

### 2. ▶️ Run `nebulzos.py`

```
python nebulzos.py


```

### 3. 🔑 (Optional) Enable the Gemini API

Set `GEMINI_API_KEY` in your terminal session before starting `nebulzos.py`:

* 🐧 **Linux (`bash` / `zsh`)**:

```
export GEMINI_API_KEY="YOUR_API_KEY"
python nebulzos.py


```

* 🪟 **PowerShell (Windows)**:

```
$env:GEMINI_API_KEY="YOUR_API_KEY"
python nebulzos.py


```

* 💻 **CMD (Windows)**:

```
set GEMINI_API_KEY=YOUR_API_KEY
python nebulzos.py


```

> 🔐 **Environment Variables:** `GEMINI_API_KEY` (optional, enables external generative responses) and `NEBULZ_AI_MODEL` (optional, defaults to `gemini-2.5-flash`).

## 💻 Commands

| Command | Description | 
| ----- | ----- | 
| 🖥️ `nebfetch` | Displays the ASCII art, system metrics, AI status, and installed app count | 
| 🧩 `apps [name]` | Lists available apps or launches one (`notepad`, `calc`, `sysmon`, `tarefas`) | 
| 🤖 `ai <message>` | Sends a single prompt or action to `nebulz-ai` | 
| 💬 `ai chat` | Starts an interactive chat session with `nebulz-ai` | 
| 📁 `ls [dir]` / `cd [dir]` / `pwd` | Lists directory contents, changes working directory, or prints current path | 
| 🛠️ `mkdir <dir>` / `rm [-r] <target>` | Creates directories or removes files/folders from the VFS | 
| 📄 `cat <file>` / `echo <text> [> file]` | Prints file contents or writes/displays text | 
| 🔄 `ps` / `uname [-a]` / `clear` / `halt` | Lists processes, shows system info, clears the screen, or exits | 

## 🗺️ Roadmap

* 💾 \[ \] JSON persistence for VFS state and tasks

* 🧩 \[ \] Additional built-in apps under `apps`

* ⌨️ \[ \] Richer command parsing and shell features

## ☕ Support

Enjoying **NebulzOS**? You can support the project on Ko-fi:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20on%20Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/moonzuw)

👉 [https://ko-fi.com/moonzuw](https://ko-fi.com/moonzuw)

## 📜 License

🧪 Experimental Python project built for learning and prototyping.