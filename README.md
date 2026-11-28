<div align="center">

# 🌌 NebulzOS

**A simulated operating system and terminal environment in Python featuring a VFS, hardware monitor, built-in apps, and an AI assistant (`Nebulz-AI`).**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-0078D6?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-v0.4--dev-8A2BE2?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Gemini%20API%20%2B%20Local-FF6F00?style=for-the-badge)

```text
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
✨ FeaturesVirtual Filesystem (VFS): navigate and manage in-memory directories and files (ls, cd, pwd, mkdir, rm, cat, echo with > redirection).nebfetch: system overview with an ASCII logo, uptime, shell, hardware info, AI status, and installed apps.Real-Time Hardware Monitoring: support for Linux (/proc/cpuinfo, /proc/meminfo, shutil.disk_usage) and Windows (GlobalMemoryStatusEx via ctypes, shutil.disk_usage).Process Management: list processes (ps) and track states while running built-in apps or the AI chat.Built-In Applications (apps):notepad — lightweight text editor inside the VFS (:salvar / :cancelar).calc — terminal math expression calculator.sysmon — CPU, memory, disk, uptime, and process monitor.tarefas — quick task manager (add / done).Nebulz-AI (ai / ai chat):Interactive chat with conversation history and current system context.Run shell commands or read/create VFS files using natural language.Gemini API integration (configurable model, defaulting to gemini-2.5-flash) with a local core fallback and API error diagnostics.🚀 Getting Started1. Clone the repository and enter the project folderBashgit clone [https://github.com/YOUR-USERNAME/nebulzos.git](https://github.com/YOUR-USERNAME/nebulzos.git)
cd nebulzos
2. Run nebulzos.pyBashpython nebulzos.py
3. (Optional) Enable the Gemini APISet the GEMINI_API_KEY environment variable before running the script:Linux (bash / zsh):Bashexport GEMINI_API_KEY="YOUR_API_KEY"
python nebulzos.py
PowerShell (Windows):PowerShell$env:GEMINI_API_KEY="YOUR_API_KEY"
python nebulzos.py
CMD (Windows):DOSset GEMINI_API_KEY=YOUR_API_KEY
python nebulzos.py
Optional environment variables: GEMINI_API_KEY and NEBULZ_AI_MODEL (defaults to gemini-2.5-flash).💻 Main CommandsCommandDescriptionnebfetchDisplays the visual system and hardware summaryapps [name]Lists or launches an app (notepad, calc, sysmon, tarefas)ai <message>Sends a prompt or quick action to nebulz-aiai chatEnters an interactive chat session with the AIls [dir] / cd [dir] / pwdLists entries, changes directory, or prints the working directorymkdir <dir> / rm [-r] <target>Creates directories or removes files and folders from the VFScat <file> / echo <text> [> file]Reads files or prints/writes textps / uname [-a] / clear / haltShows processes, system info, clears the screen, or shuts down🗺️ Roadmap[ ] Persist VFS state and tasks to a .json file[ ] Add more built-in apps under apps[ ] Improve command parsing and shell redirections📄 LicenseExperimental project built for learning and Python prototyping.
