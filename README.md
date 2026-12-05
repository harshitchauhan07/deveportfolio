# DeveloperPortfolio

A hands-on project covering **Linux basics, shell scripting, the GitHub API, and a personal developer portfolio** — built as part of my BCA (Data Science / AI) coursework at K.R. Mangalam University.

**Author:** Harshit Chauhan
**GitHub:** [@harshitchauhan07](https://github.com/harshitchauhan07)
**Live Portfolio:** [harshitchauhan07.github.io/DeveloperPortfolio](https://harshitchauhan07.github.io/DeveloperPortfolio)

---

## 📁 Repository Structure

```
DeveloperPortfolio/
├── Linux/            # Linux commands & system profile
├── ShellScripts/     # sysinfo.sh, backup.sh
├── API/              # GitHub API + jq
├── Portfolio/        # Resume, roadmap, GitHub Pages site
└── README.md
```

---

## 🐧 1. Linux

Practice of core Linux commands and a system profile of my machine.

- File & directory management (`ls`, `cd`, `mkdir`, `cp`, `mv`, `rm`)
- Permissions and ownership (`chmod`, `chown`)
- System info commands (`uname`, `whoami`, `df`, `free`, `uptime`)
- Screenshots of command outputs are in `Linux/screenshots/`

<!-- Add screenshot: ![Linux commands](Linux/screenshots/commands.png) -->

---

## 🛠️ 2. Shell Scripts

| Script | What it does |
|--------|--------------|
| `sysinfo.sh` | Prints system details: user, OS, uptime, disk and memory usage |
| `backup.sh` | Creates a backup of a chosen folder |

**How to run:**

```bash
cd ShellScripts
chmod +x sysinfo.sh backup.sh
./sysinfo.sh
./backup.sh
```

<!-- Add screenshot: ![sysinfo output](ShellScripts/screenshots/sysinfo.png) -->
<!-- Add screenshot: ![backup output](ShellScripts/screenshots/backup.png) -->

---

## 🌐 3. GitHub API + jq

Fetching GitHub data using `curl` and parsing the JSON with `jq`.

```bash
curl -s https://api.github.com/users/harshitchauhan07 | jq '{name, public_repos, followers}'
```

- Script/commands are in the `API/` folder
- Output screenshots are in `API/screenshots/`

<!-- Add screenshot: ![API output](API/screenshots/api.png) -->

---

## 💼 4. Portfolio

- **Resume** — `Portfolio/resume`
- **Career Roadmap** — my learning and career plan
- **GitHub Pages** — portfolio hosted live at the link above

<!-- Add screenshot: ![Portfolio live](Portfolio/screenshots/portfolio.png) -->

---

## 🧰 Tools & Technologies

`Linux` · `Bash` · `Git & GitHub` · `GitHub API` · `jq` · `curl` · `GitHub Pages`

---

## 🚀 Getting Started

```bash
git clone https://github.com/harshitchauhan07/DeveloperPortfolio.git
cd DeveloperPortfolio
```

---


- GitHub: [@harshitchauhan07](https://github.com/harshitchauhan07)
- LinkedIn: [harshitchauhan](https://linkedin.com/in/harshitchauhan)
- Email: harshitchauhan1120@gmail.com
