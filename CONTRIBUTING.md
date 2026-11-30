# Contributing

These instructions are for people making changes to the repository. They use Windows
PowerShell. For installing `uv` or resolving setup problems, see the
[Getting started section](README.md#getting-started-windows) in the README.

## 1. Create a local copy

For development, **clone** the repository instead of downloading its ZIP file. A clone
includes the Git history and lets you create branches and submit pull requests.

Open PowerShell and run:

```powershell
git clone https://github.com/JohnRushKucharski/great-lakes.git
cd great-lakes
```

If PowerShell says `git` is not recognized, install
[Git for Windows](https://git-scm.com/download/win), close and reopen PowerShell, then
repeat these commands. If you already downloaded the repository as a ZIP, clone it into a
new folder for development; the ZIP copy does not contain Git history.

## 2. Set up and check the Python environment

Run these commands from the repository folder (the one containing `pyproject.toml`):

```powershell
uv sync --group test --group dev
uv run python --version
uv run python -c "import sys; print(sys.executable)"
```

The first command creates or updates the repository's private `.venv` environment and
installs the locked project, test, and development dependencies. The Python version
should be 3.12 or later. The last command should print a path inside this repository's
`.venv` folder, such as `...\great-lakes\.venv\Scripts\python.exe`. You do not need to
activate the environment manually: prefix Python commands with `uv run`.

If `uv` is not recognized, or a command reports that it cannot find `pyproject.toml`,
follow the matching fix in the README's
[setup troubleshooting](README.md#getting-started-windows).

## 3. Create or join a branch

Start new work from an up-to-date `main` branch:

```powershell
git switch main
git pull --ff-only origin main
git switch -c my-change
```

Replace `my-change` with a short name for your work, using lowercase words separated by
hyphens. The new branch keeps your changes separate from `main`.

To join an existing branch published on `origin`, fetch the latest branch list and switch
to that branch. Replace `feature-name` with its actual name:

```powershell
git fetch origin
git switch --track origin/feature-name
```

If you already have a local copy of that branch, use `git switch feature-name` instead.
Check the current branch at any time with `git status --short --branch`.

## 4. Make changes and run checks

Add or update a focused test before changing code, then make the change and run the test.
Before sharing the branch, run all checks used by continuous integration from the
repository root:

```powershell
uv run ruff check .
uv run pytest
uv run mypy -p great_lakes
```

All three commands must pass. If `uv run` reports **“Failed to canonicalize script
path”**, run the tools through the local environment instead:

```powershell
.\.venv\Scripts\python.exe -m ruff check .
.\.venv\Scripts\python.exe -m pytest
.\.venv\Scripts\python.exe -m mypy -p great_lakes
```

Keep `data/raw/` unchanged. Do not include generated outputs or ZIP files in your changes.
Check `git status` and review `git diff` before staging files.

## 5. Push your branch and open a pull request

This repository's working rules require approval from the project owner before each
commit and push. After getting approval, stage only the files for your change, review what
is staged, commit, and push the branch. Replace the example paths and branch name with
yours:

```powershell
git add path/to/changed_file.py path/to/test_file.py
git diff --cached
git commit -m "Describe the change"
git push -u origin my-change
```

On GitHub, open the repository's
[Pull requests page](https://github.com/JohnRushKucharski/great-lakes/pulls), choose
**New pull request**, set the base to `main` and compare it with your branch, then create
the pull request. Describe the change and the checks you ran. Wait for the automated
checks and project review before merging. These steps assume you can push to `origin`; if
you do not have permission, ask the project owner whether to grant access or use a fork.
