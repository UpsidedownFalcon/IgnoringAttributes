# IgnoringAttributes

Starter `.gitignore` and `.gitattributes` files for a new Git project. They keep clutter out of the project and give text files the same line endings on every computer. They also send large files to Git LFS (Large File Storage), so the history stays small.

- **Ignores:** KiCad backups and caches, VS Code local settings, Python caches and virtual environments, macOS, Windows and Linux clutter
- **Line endings:** LF on every operating system
- **Git LFS:** 34 file types: images, PDF, CSV, data and model files, 3D models, archives, video, audio
- **Needs:** Git, and Git LFS on each contributor's computer
- **Not included:** rules for firmware build output or native CAD files
- **Licence:** MIT

| Section | Contents |
| --- | --- |
| [Use it](#use-it) | start a new project; add to an existing project; set up Git LFS |
| [What the files do](#what-the-files-do) | what is ignored; what is not; line endings; file types in Git LFS |
| [Add your own rules](#add-your-own-rules) | where project rules go; keep one CSV out of Git LFS; send a folder to Git LFS |
| [Related](#related) | upstream templates; Git and Git LFS references |

## Use it

> [!WARNING]
> Each contributor must do step 2. Without it, Git commits the Git LFS file types as normal files and gives no message. `git lfs fsck --pointers` lists such files.

1. Put both files in the root of the project.
   - New project: on the GitHub page of this repository, select **Use this template**. The new project also gets this README and the licence file: replace them.
   - Existing project: run these two commands in its root. **They replace a `.gitattributes` or `.gitignore` that is already there.**

     ```bash
     curl -fsSLO https://raw.githubusercontent.com/UpsidedownFalcon/IgnoringAttributes/HEAD/.gitattributes
     curl -fsSLO https://raw.githubusercontent.com/UpsidedownFalcon/IgnoringAttributes/HEAD/.gitignore
     ```

2. Run `git lfs install`, once per user account on each computer.
3. Commit both files.
4. Project that already has commits: run `git add --renormalize .`, then commit. Committed files then move to Git LFS and to LF line endings. Earlier commits keep the full files.

## What the files do

### `.gitignore`

Git does not track these:

| Group | Ignored |
| --- | --- |
| KiCad | Backups, autosaves, caches, lock files, local history, netlists, autorouter files, local project settings |
| VS Code | The `.vscode` folder, except shared settings, tasks, launch, extension and snippet files. Built extensions (`.vsix`). |
| Python | Bytecode, packaging metadata, tool caches, notebook checkpoints, virtual environments |
| macOS, Windows, Linux | Files the operating system makes, such as `.DS_Store`, `Thumbs.db`, `.Trash-*` |

The patterns are in `.gitignore`, under the same group names. They come from the github/gitignore templates. The KiCad group leaves out the template's `*.xml` and `*.csv` rules, so Git tracks those files.

> [!WARNING]
> - `.env` is not ignored. Git commits a `.env` file, with the secrets in it.
> - The KiCad patterns apply to every file in the project. Git ignores each name that contains `-cache` or `-bak`, starts with `~`, or ends in `.net`, `.tmp`, `.bak` or `~`.

Python build folders such as `build/` and `dist/`, and `*.log` files, are not ignored either: the Python block of `.gitignore` has the full list. The VS Code rules cover the `.vscode` folder in the project root only.

### `.gitattributes`

**Line endings.** Git stores text files with LF and checks them out with LF on every operating system. `.bat` and `.cmd` files are checked out with CRLF. Git decides which files are text.

**Git LFS.** Files of these types go to Git LFS, in any folder and in any letter case (`.png`, `.PNG`). Every other type stays in normal Git.

| Group | Extensions |
| --- | --- |
| Images, PDF | `.png` `.jpg` `.jpeg` `.gif` `.bmp` `.tif` `.tiff` `.webp` `.pdf` |
| Tabular data | `.csv` |
| Numeric data, machine learning | `.npz` `.npy` `.parquet` `.h5` `.hdf5` `.mat` `.pkl` `.pt` `.pth` `.onnx` `.tflite` |
| 3D models | `.step` `.stp` `.stl` `.3mf` `.wrl` `.obj` |
| Archives | `.zip` `.7z` `.tar.gz` `.tgz` |
| Video, audio | `.mp4` `.mov` `.wav` |

> [!WARNING]
> Every `.csv` file is in Git LFS, whatever its size. `git diff` and GitHub show no line changes for it. "Add your own rules" shows how to keep one CSV as text.

`.obj` also matches compiled object files from Windows builds. On GitHub, Git LFS storage and bandwidth count against the account that owns the project: [Git LFS billing](https://docs.github.com/en/billing/concepts/product-billing/git-lfs).

## Add your own rules

Each file ends with a "Repo-specific rules" block. Add the project's rules below it. In `.gitattributes` a later line wins, so a rule there overrides the template.

| To | Add to `.gitattributes` (example paths) |
| --- | --- |
| Keep one CSV as normal text, with line diffs | `docs/pinmap.csv !filter !diff !merge text` |
| Send a whole folder to Git LFS | `sims/out/** filter=lfs diff=lfs merge=lfs -text` |

## Related

- [github/gitignore](https://github.com/github/gitignore): the templates `.gitignore` is taken from.
- [gitattributes](https://git-scm.com/docs/gitattributes) and [gitignore](https://git-scm.com/docs/gitignore): pattern and attribute reference.
- [Git LFS](https://git-lfs.com): download and install.

---

**Commit:** `a331cd7`, checked 2026-12-16. Not checked: the `curl` commands (not run), the upstream templates (not compared).
