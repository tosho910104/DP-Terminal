# DP Terminal

**DP Terminal** is a modern, native Windows x64 terminal and administrative engineering workbench built on **.NET 10, WPF, ConPTY, xterm.js, and Monaco**. Designed as a unified alternative to fragmented command-line tools, it brings local shells, multi-engine SQL administration, remote infrastructure, interactive notebooks, automation workflows, and optional offline AI together in one dark-mode workspace.

<p align="center">
  <img src="Images/terminal.png" alt="DP Terminal Workspace" width="900" />
</p>

---

## ✨ Top 5 Standout Features

1. **Smart Terminal & Rich Output Engine**  
   Runs real native sessions (PowerShell 5.1/7, CMD, WSL, Git Bash, Python, Node.js) via ConPTY with authenticated command boundaries, sticky block headers, inline **Command Navigator**, and **X-Ray** static AST/impact inspection. Structured outputs (`Get-Service`, `Get-Process`, `ping -t`, JSON, CSV, XML) automatically transform into filterable virtual grids and interactive **Apache ECharts** visualizations.

2. **Universal Error Decoder & Smart Recovery**  
   Built-in offline diagnostic engine backed by a catalog of **9,900+ error signatures across 27 domains** (HRESULT/Win32, PowerShell, CMD, SQL, networking). Automatically explains failed command blocks, suggests metadata-validated parameter/typo fixes, and lets you review changes before running.

3. **Unified Engineering & Operations Studios**  
   * **Engineering:** Full IDE experience with Monaco syntax intelligence, AST outline, real PowerShell runspace debugger, line/function profiler, Pester test runner, and a visual **Custom Command Builder** that exposes saved commands directly inside your PowerShell sessions.  
   * **Operations:** Interactive executable **Notebooks** (`.dpnb`) and a drag-and-drop **Visual Workflow Designer** (90+ executable blocks) with Windows Task Scheduler integration.

4. **Multi-Engine SQL & Infrastructure Workspaces**  
   * **SQL Studio:** Connects to SQL Server, PostgreSQL, MySQL/MariaDB, and SQLite with virtualized results grids, visual Table Designer, Data Editor, Execution Plans, and ER Diagrams.  
   * **Infrastructure Studio:** Manage SSH, WinRM, SFTP file transfers, SSH port-forwarding tunnels, and Android devices (ADB Shell, Logcat, App Manager, Scrcpy) from a single explorer.

5. **Super Clipboard, Time Travel & Optional Local AI**  
   * **Super Clipboard (`Ctrl+Shift+V`):** Offline recognition of 20+ technical data formats (IPs, paths, hashes, URLs) with 26 safe transformations and contextual quick actions.  
   * **Time Travel & Local AI:** Reconstruct and diff historical session states, or enable the built-in offline **llama.cpp (GGUF)** assistant for context-aware explanations and diff-reviewed code suggestions—disabled by default with zero cloud dependency.

---

## 🛡️ Security-First Architecture

* **Local-First & Zero Telemetry:** No forced cloud accounts, external CDNs, or background telemetry. External AI and internet access can be globally blocked or switched to **Air-Gapped / Strict** policies.
* **Credential Protection:** Passwords, API keys, and connection secrets are encrypted at rest via **Windows DPAPI (`CurrentUser`)** and masked before persistence, exports, or AI context previews.
* **Execution Guardrails:** AST-based **Risk Analyzer** flags destructive shell/SQL operations, **Smart Paste** intercepts unsafe multiline/control characters, and native authorization gates prevent silent script or remote execution.
* **Portable & Verifiable:** Runs as a portable folder-based Windows x64 application backed by a central SQLite database (`DPTerminal.db`), CycloneDX SBOM, and SHA-256 release manifests.

---

## ⌨️ Essential Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + K` | Open **Universal Quick Actions** & Command Palette |
| `Ctrl + Shift + V` | Open **Terminal Super Clipboard** |
| `Ctrl + Shift + T` | New Terminal Tab |
| `Ctrl + Shift + D` | Split Pane (with profile picker) |
| `Ctrl + Shift + H` | Search retained terminal output |
| `Ctrl + Shift + Space` | Open inline **Command Composer** |
| `F11` | Toggle Fullscreen |

---

## 💻 System Requirements

* **OS:** Windows 10 (1809+) or Windows 11 (x64)
* **Runtimes:** [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/) & [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
* **Optional Tools:** PowerShell 7, Git, OpenSSH, Clink, ADB / Scrcpy, or local `.gguf` models (detected automatically if installed; never forced)

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) and `ThirdParty/` notices for details on bundled open-source components.
