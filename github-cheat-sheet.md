# GitHub Cheat Sheet

Quick reference for uploading and managing your experiment code.

---

## One-time setup

### 1. Install Git

- **Mac**: open Terminal and run `xcode-select --install`
- **Windows**: download from https://git-scm.com/downloads

### 2. Configure your identity

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@wavelet.co"
```

### 3. Clone this repo

```bash
git clone https://github.com/wavelet-neuro/jose-experiments.git
cd jose-experiments
```

> If prompted for credentials, use a **Personal Access Token** (not your password).
> Generate one at: GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic).

---

## Repo structure

Each experiment lives in its own folder:

```
jose-experiments/
├── experiment-001-seizure-detection/
│   ├── main_analysis.py
│   ├── preprocessing.m
│   └── README.md          ← brief description of what this experiment does
├── experiment-002-erp-analysis/
│   ├── run_erp.py
│   └── README.md
├── .gitignore              ← auto-blocks heavy files from being uploaded
└── github-cheat-sheet.md   ← this file
```

**Naming convention**: `experiment-NNN-short-description/`

Each experiment folder should have a short `README.md` describing:
- What the experiment does
- How to run it
- Any dependencies

---

## Daily workflow

### Check what changed

```bash
git status
```

### Upload your changes (the 3-step dance)

```bash
# 1. Stage — tell Git which files to include
git add experiment-001-seizure-detection/

# 2. Commit — save a snapshot with a message
git commit -m "Add initial seizure detection analysis"

# 3. Push — upload to GitHub
git push
```

### Get the latest version (if someone else pushed changes)

```bash
git pull
```

---

## Common scenarios

### "I created a new experiment"

```bash
mkdir experiment-003-my-new-thing
# ... add your .py / .m files inside ...
git add experiment-003-my-new-thing/
git commit -m "Add experiment 003: my new thing"
git push
```

### "I updated an existing experiment"

```bash
git add experiment-001-seizure-detection/
git commit -m "Fix bandpass filter cutoff in preprocessing"
git push
```

### "I want to see what I changed before committing"

```bash
git diff
```

### "I made a mistake and want to undo uncommitted changes"

```bash
# Undo changes to a specific file
git checkout -- path/to/file.py

# Undo ALL uncommitted changes (careful!)
git checkout -- .
```

### "Git won't let me push"

Someone else pushed first. Pull their changes, then push:

```bash
git pull --rebase
git push
```

---

## What gets blocked automatically

The `.gitignore` file prevents heavy files from being uploaded. This includes:

| Blocked | Examples |
|---------|----------|
| Images | `.png`, `.jpg`, `.tiff`, `.svg` |
| Documents | `.pdf`, `.doc`, `.pptx` |
| Data files | `.csv`, `.mat`, `.hdf5`, `.edf`, `.npy`, `.pkl` |
| HTML exports | `.html` |
| Archives | `.zip`, `.tar.gz` |
| Video/audio | `.mp4`, `.wav` |

**If you need to share data or results**, use Google Drive or a shared folder — not Git.

**If you really need a specific file tracked** (e.g., a small CSV config), you can force-add it:

```bash
git add -f path/to/small-config.csv
```

---

## Useful commands reference

| Command | What it does |
|---------|-------------|
| `git status` | Show changed/new/deleted files |
| `git add <path>` | Stage files for commit |
| `git commit -m "message"` | Save a snapshot |
| `git push` | Upload commits to GitHub |
| `git pull` | Download latest from GitHub |
| `git log --oneline` | Show commit history |
| `git diff` | Show uncommitted changes |
| `git clone <url>` | Download a repo for the first time |

---

## Tips

- **Commit often** — small commits with clear messages are better than one giant commit
- **Write meaningful messages** — `"Fix ERP baseline window"` is better than `"update"`
- **Don't commit data** — the gitignore handles this, but double-check with `git status` before pushing
- **Ask for help** — Git can be confusing at first, that's normal
