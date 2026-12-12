# IgnoringAttributes

Two starter files that set up a new Git project to ignore clutter, keep line endings consistent and store large files outside the main history.

## At a glance

| Item | Value |
| --- | --- |
| Does | Sets ignore rules, LF line endings and automatic Git LFS (Large File Storage) for a project |
| Ignore rules for | KiCad, VS Code, Python, macOS, Windows, Linux |
| Git LFS file types | 34 extensions: images, PDF, CSV, numeric data, machine-learning models, 3D and CAD, archives, video, audio |
| Git LFS matching | Any folder depth, any letter case |
| Needs | Git and Git LFS on each contributor's computer. Tested: Git 2.43.0, Git LFS 3.8.1, Linux. |
| In this repo | `.gitattributes`, `.gitignore` |
| Not included | Rules for firmware build output, native CAD file types, Git LFS selection by file size, a licence |

## Use it

| Route | Do | Needs |
| --- | --- | --- |
| Copy | Clone or download this repository. Copy `.gitattributes` and `.gitignore` to the project root. | Nothing |
| curl | In the project root, run the two commands below this table. | This repository public |
| Template | On the GitHub page of this repository, click "Use this template". The new repository starts with both files in one commit, and a copy of this README: replace it. | This repository marked as a template by its owner |

```bash
curl -fsSLO https://raw.githubusercontent.com/UpsidedownFalcon/IgnoringAttributes/HEAD/.gitattributes
curl -fsSLO https://raw.githubusercontent.com/UpsidedownFalcon/IgnoringAttributes/HEAD/.gitignore
```

> [!CAUTION]
> The copy and curl routes replace a `.gitattributes` or `.gitignore` that the project already has, without asking.

1. Put both files in the project root by one route of the table.

> [!WARNING]
> Without step 2, Git commits the Git LFS file types as normal files and prints no message. `git lfs fsck --pointers` lists such files.

2. Run `git lfs install`. Each contributor does this once per user account.
3. Copy and curl routes: run `git add .gitattributes .gitignore`, then commit.
4. Project with earlier commits: run `git add --renormalize .`, then commit.
5. Add the project's own rules at the bottom of each file: see "Repo-specific rules".

Step 4 moves committed files of the Git LFS file types into Git LFS and sets LF line endings. Earlier commits keep the full files.

## How it fits

```mermaid
flowchart LR
    UP["github/gitignore<br/>templates"]
    subgraph IA["IgnoringAttributes"]
        GI[".gitignore"]
        GA[".gitattributes"]
    end
    ROOT["Project root"]
    GIT["Git"]
    LFS["Git LFS"]
    HOST["Git host"]
    UP -->|"rules copied from"| GI
    GI -->|"copy, curl or template"| ROOT
    GA -->|"copy, curl or template"| ROOT
    ROOT -->|"ignore rules, line endings"| GIT
    ROOT -->|"Git LFS file types"| LFS
    LFS -->|"large files"| HOST
```

| Unit | What it is | Relation | Hazards, warnings | Described in |
| --- | --- | --- | --- | --- |
| `.gitattributes` | Line-ending rules and Git LFS rules | Read by Git and Git LFS in the project | Contributors: 1 warning (Git LFS not set up) | "Use it", "Line endings", "Git LFS file types" |
| `.gitignore` | Names Git does not track | Read by Git in the project. Made from the github/gitignore templates. | Users: 1 warning (broad patterns, files not ignored) | "Ignored files" |

## Boundary

| Interface | Direction | Carries | Specification | Connects to | Source |
| --- | --- | --- | --- | --- | --- |
| Line endings | Out | End-of-line rules | "Line endings" | Git in the project | `.gitattributes` |
| Git LFS file types | Out | Which files go to Git LFS | "Git LFS file types" | Git LFS in the project | `.gitattributes` |
| Ignored files | Out | Names Git does not track | "Ignored files" | Git in the project | `.gitignore` |
| Repo-specific rules | In | The project's own rules | "Repo-specific rules" | Project owner | `.gitattributes`, `.gitignore` |

### Line endings

LF is line feed. CRLF is carriage return and line feed.

| Files | Stored in Git | In the working folder |
| --- | --- | --- |
| Text, as Git detects it | LF | LF |
| `.bat`, `.cmd` | LF | CRLF |
| Binary, as Git detects it | Unchanged | Unchanged |
| Git LFS file types | Unchanged | Unchanged |

Source: `.gitattributes`.

### Git LFS file types

| Group | Extensions |
| --- | --- |
| Images, PDF | `.png` `.jpg` `.jpeg` `.gif` `.bmp` `.tif` `.tiff` `.webp` `.pdf` |
| Tabular data | `.csv` |
| Numeric data, machine learning | `.npz` `.npy` `.parquet` `.h5` `.hdf5` `.mat` `.pkl` `.pt` `.pth` `.onnx` `.tflite` |
| 3D, CAD | `.step` `.stp` `.stl` `.3mf` `.wrl` `.obj` |
| Archives | `.zip` `.7z` `.tar.gz` `.tgz` |
| Video, audio | `.mp4` `.mov` `.wav` |

- A rule matches the file name in any folder and in any letter case: `.PNG`, `.Csv`.
- **Every `.csv` is in Git LFS. `git diff` shows the Git LFS pointer, not the changed lines.**
- `.obj` is also the extension of compiled object files on Windows.
- A file type not in the table stays in normal Git.

Source: `.gitattributes`.

### Ignored files

| Group | Patterns | Made from |
| --- | --- | --- |
| KiCad | `*.000` `*.bak` `*.bck` `*.kicad_pcb-bak` `*.kicad_sch-bak` `*-backups` `*-cache*` `*-bak` `*-bak*` `*~` `~*` `_autosave-*` `\#auto_saved_files\#` `\#auto_saved_files#` `*.tmp` `*-save.pro` `*-save.kicad_pcb` `fp-info-cache` `~*.lck` `*.net` `*.dsn` `*.ses` `**/*-backups/*.zip` `.history` `*.kicad_prl` | `KiCad.gitignore`, without its `*.xml` and `*.csv` rules |
| VS Code | `.vscode/*` except `settings.json`, `tasks.json`, `launch.json`, `extensions.json`, `*.code-snippets`. `*.vsix`. `*.code-workspace` stays tracked. | `Global/VisualStudioCode.gitignore`, complete |
| Python | `__pycache__/` `*.py[codz]` `*$py.class` `*.egg-info/` `.eggs/` `.pytest_cache/` `.mypy_cache/` `.ruff_cache/` `.ipynb_checkpoints` `.venv` `venv/` | `Python.gitignore`, a subset |
| macOS | `.DS_Store` `.AppleDouble` `.LSOverride` `__MACOSX/` `._*` `.DocumentRevisions-V100` `.fseventsd` `.Spotlight-V100` `.TemporaryItems` `.Trashes` `.VolumeIcon.icns` `.apdisk` | `Global/macOS.gitignore`, a subset |
| Windows | `Thumbs.db` `Thumbs.db:encryptable` `ehthumbs.db` `ehthumbs_vista.db` `[Dd]esktop.ini` `$RECYCLE.BIN/` `*.stackdump` `*.lnk` | `Global/Windows.gitignore`, a subset |
| Linux | `.fuse_hidden*` `.directory` `.Trash-*` `.nfs*` | `Global/Linux.gitignore`, a subset |

The "Made from" files are in the github/gitignore repository: see "Related".

> [!WARNING]
> - KiCad row: the patterns apply to every file in the project. Git ignores a name that contains `-cache` or `-bak`, starts with `~`, or ends in `.net`, `.tmp`, `.bak` or `~`.
> - VS Code row: `.vscode/*` covers the `.vscode` folder in the project root only. A `.vscode` folder in a subfolder is tracked.
> - Python row: `.env` is not ignored, so Git commits a `.env` file with secrets. Also not ignored: `build/`, `dist/`, `lib/`, `parts/`, `var/`, `downloads/`, `target/`, `env/`, `*.log`, `*.spec`, `*.so`.

Source: `.gitignore`.

### Repo-specific rules

Each file ends with a "Repo-specific rules" section. In `.gitattributes`, a later line overrides an earlier line, so a rule in that section wins.

| To | Add to `.gitattributes` |
| --- | --- |
| Keep one CSV as normal text with line diffs | `docs/pinmap.csv !filter !diff !merge text` |
| Send a whole folder to Git LFS | `sims/out/** filter=lfs diff=lfs merge=lfs -text` |

The paths are examples.

Source: `.gitattributes`.

### Rules for the project

| Rule |
| --- |
| Each contributor has Git LFS installed and has run `git lfs install`. |
| The Git host of the project stores Git LFS files. On GitHub they count against the Git LFS storage and bandwidth of the account that owns the project: [Git LFS billing](https://docs.github.com/en/billing/concepts/product-billing/git-lfs). |

## Inside

| Path | Content |
| --- | --- |
| `.gitattributes` | Line endings, then Git LFS rules by group, then the repo-specific section |
| `.gitignore` | KiCad, VS Code, Python, macOS, Windows, Linux, then the repo-specific section |

Decisions and constraints:

- All `.csv` files go to Git LFS. Git attributes cannot select files by size.
- Each extension in `.gitattributes` is written per letter, `[pP][nN][gG]`, so it matches any letter case on Linux.
- No `binary` rules. The Git LFS rules carry `-text`.
- The KiCad section is the upstream template without `*.xml` and `*.csv`, so Git tracks those files.
- The Python section holds caches, virtual environments and notebook checkpoints only.
- Project rules go at the bottom of each file.

## Related

- [github/gitignore](https://github.com/github/gitignore): the templates `.gitignore` is made from.
- [gitattributes](https://git-scm.com/docs/gitattributes) and [gitignore](https://git-scm.com/docs/gitignore): pattern and attribute reference.
- [Git LFS](https://git-lfs.com): download and install.
