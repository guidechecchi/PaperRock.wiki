# 🪨 PaperRock Wiki

**Intelligent manager, recovery & automation toolkit for [Paperclip](https://paperclip.ing) + local Ollama.**

PaperRock is a zero-dependency (PowerShell-only) control panel for local Paperclip instances running multi-agent organizations. This wiki is the operational handbook: install, configure, operate, recover, extend.

> 🌍 Languages: [English](https://github.com/guidechecchi/PaperRock#readme) • [Português](https://github.com/guidechecchi/PaperRock/blob/main/README.pt-BR.md) • [中文](https://github.com/guidechecchi/PaperRock/blob/main/README.zh-CN.md)

---

## 🚀 Quick Start

**Windows**

```powershell
chcp 65001
.\PaperRock.bat
```

**Linux**

```bash
./paperrrock.sh   # requires pwsh
```

First run → choose language (en / pt-BR / zh-CN) → menu appears.
See [[Installation]] for full setup and [[Configuration]] for `settings.json`.

---

## 🧭 Map of the Wiki

**Operations**
- [[Daily Operations]] — health check, backups, logs
- [[Recovery Playbook]] — step-by-step when something breaks
- [[Emergency Kit]] — last-resort procedures (locks, stuck processes, reset)

**Internals**
- [[Architecture]] — PaperRock ↔ Paperclip ↔ Ollama data flow
- [[Backup System]] — ZIP + SHA256 manifest + rotation
- [[i18n System]] — 3 languages, key parity, CI validation
- [[Rollback Manager]] — automatic undo for destructive ops

**Extending**
- [[Adding a Module]] — new script + menu entry + i18n keys
- [[Adding a Language]] — new i18n file + picker entry
- [[Coding Standards]] — ASCII-only scripts, strings in i18n

---

## 📦 The 16 Modules

| # | Module | Purpose |
|---|--------|---------|
| 1 | Diagnostic | APIs, adapters, personas, essential files, disk |
| 2 | Recovery | Fix adapters, recreate SOUL/HEARTBEAT, validate |
| 3 | Backup | ZIP + SHA256 manifest, rotation |
| 4 | Restore | Integrity check + safety pre-backup |
| 5 | Personas | List/create/edit agent personas |
| 6 | Agents | CRUD + bulk adapter fix via Paperclip API |
| 7 | Ollama | Pull/remove models, VRAM-aware recommendation |
| 8 | Heartbeats | HEARTBEAT.md + Task Scheduler / cron |
| 9 | Soul Creator | Generate SOUL.md for every agent |
| 10 | Cleanup | Orphan workspaces, old logs |
| 11 | Health Check | 5-point score (PC API, OL API, disk, agents, personas) |
| 12 | Emergency | Kill processes, clear PG locks, full reset |
| 13 | Logs | Tail/filter/clear paperrrock.log |
| 14 | Settings | Edit settings.json via CLI |
| 15 | Dry-Run | Simulate backup/recovery without changes |
| 16 | HTML Report | Visual snapshot in reports/ |

---

## 🆘 Troubleshooting (top 5)

| Symptom | Fix |
|---------|-----|
| Menu shows `???` / mojibake | Save scripts as UTF-8 **with BOM**; rerun installer parts |
| `Process adapter missing command` in Paperclip | Agent adapter ≠ `ollama_tools` → Module 6, option 1 |
| `file_not_readable` on workspace_read_file | File over size limit or wrong workspaceDir → [[Recovery Playbook]] |
| Push rejected (non-fast-forward) | `git pull --rebase`, or force-push only on fresh repos |
| Ollama offline | Start `ollama serve`, then run Module 1 |

Full list: [[Troubleshooting]]

---

## 🤝 Contributing

1. Fork → branch (`feat/...`, `fix/...`)
2. Keep `.ps1` / `.bat` **ASCII-only**
3. New strings → update **all 3** i18n files (CI enforces parity)
4. PR with OS + PowerShell version + Module 1 output

Details: [[Coding Standards]] • [CONTRIBUTING.md](https://github.com/guidechecchi/PaperRock/blob/main/CONTRIBUTING.md)

---

**PaperRock v2.0** • MIT • Made with 🪨 for the Paperclip community