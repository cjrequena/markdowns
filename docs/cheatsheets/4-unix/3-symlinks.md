---
layout: default
title: symlinks
parent: unix
grand_parent: cheatsheets
permalink: /docs/unix/symlinks
nav_order: 3
---

# Symbolic Links (Symlinks) Cheat Sheet
{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

### Symlinks

A **symbolic link** (symlink, soft link) is a special file that contains a **path** to another file or directory. The OS transparently follows that path when the link is accessed. Symlinks are created with `ln -s` and are used everywhere: dotfiles, version switching, release deployments, tool shims, config enablement, and more.

```bash
ln -s <target> <link_name>      # link_name -> target
```

> Mnemonic: **`ln -s` works like `cp`** — source (what exists) first, destination (what you create) second.

---

### 1. Links Explained

#### Inodes in one paragraph

On Unix filesystems, a file's data and metadata (owner, mode, timestamps, size) live in an **inode**. A **directory entry** is just a *name → inode number* mapping. A "file name" is therefore a link to an inode.

#### Hard link vs Symbolic link

| Hard link (`ln`)                                       | Symbolic link (`ln -s`)                                |
|--------------------------------------------------------|--------------------------------------------------------|
| Another name for the **same inode**                    | A **separate inode** whose content is a path string    |
| Cannot cross filesystems / partitions                  | Can point anywhere, including other filesystems        |
| Cannot link directories (normally)                     | Can link directories                                   |
| Target can't "break": data lives until last link gone  | Becomes **dangling** (broken) if target is removed     |
| Indistinguishable from the original                    | Shown as `l` in `ls -l`, with `link -> target`         |
| Same permissions/owner as original (same inode)        | Link's own mode is `lrwxrwxrwx`; target's mode applies |
| Increments link count (`ls -l` 2nd column)             | Does not change target's link count                    |
| Size = file size                                       | Size = length of the target path string                |
| Survives renaming/moving the original                  | Breaks if target is renamed/moved                      |

```text
Hard link:   name_a ──┐
                      ├──► inode 1234 ──► data
             name_b ──┘

Symlink:     link ──► inode 5678 ("../real/file") ──resolve──► real/file ──► inode 1234 ──► data
```

---

### 2. `ln` Syntax and Options

```bash
ln [options] TARGET LINK_NAME         # create LINK_NAME pointing to TARGET
ln [options] TARGET                   # create link in current dir with TARGET's basename
ln [options] TARGET... DIRECTORY      # create links inside DIRECTORY
ln [options] -t DIRECTORY TARGET...   # GNU: same, directory first
```

| Option          | Meaning                                                                               |
|-----------------|---------------------------------------------------------------------------------------|
| `-s`            | Create a **symbolic** link (without it, `ln` makes a hard link)                       |
| `-f`            | **Force**: remove existing destination file first                                     |
| `-n`            | Treat an existing destination that is a symlink to a dir as a **file** (don't descend into it) |
| `-h`            | BSD/macOS synonym of `-n`                                                             |
| `-i`            | Prompt before overwriting                                                             |
| `-v`            | Verbose: print each link created                                                      |
| `-r`            | GNU only: make target path **relative** to the link's location                         |
| `-T`            | GNU only: always treat LINK_NAME as a file, never a directory                          |
| `-t DIR`        | GNU only: specify the target directory first                                          |
| `-b`            | GNU only: back up existing destination (`--suffix=SUF` to change `~`)                  |
| `-L` / `-P`     | For **hard** links to a symlink: link to the referent (`-L`) or the symlink itself (`-P`) |
| `-F`            | BSD/macOS: if destination is a directory, remove it (with `-f`/`-i`)                    |

#### GNU (Linux) vs BSD (macOS)

| Feature                         | GNU coreutils (Linux)       | BSD / macOS                        |
|---------------------------------|-----------------------------|------------------------------------|
| Relative link                   | `ln -sr`                    | not available — compute manually   |
| Don't follow existing dir link  | `-n` / `--no-dereference`   | `-n` or `-h`                       |
| Treat dest as file              | `-T`                        | not available (use `-n`)           |
| Canonicalize path               | `readlink -f`, `realpath`   | `readlink -f` (macOS 12.3+), `realpath` (macOS 13+) |
| Relative path helper            | `realpath --relative-to=`   | not available                      |
| Atomic rename over link         | `mv -T`                     | `mv -h`                            |
| Show link target with `stat`    | `stat -c '%N' link`         | `stat -f '%N -> %Y' link`          |
| Find broken links               | `find -xtype l`             | `find -L . -type l`                |

> On macOS, `brew install coreutils` gives GNU versions prefixed with `g`: `gln -sr`, `greadlink -f`, `grealpath --relative-to`.

---

### 3. Creating Symlinks

#### Files and directories

```bash
ln -s /etc/nginx/nginx.conf ~/nginx.conf          # file
ln -s /var/www/my-app ~/my-app                    # directory
ln -s /opt/tool/bin/tool                          # creates ./tool -> /opt/tool/bin/tool
ln -sv ~/dotfiles/.vimrc ~/.vimrc                 # verbose: '/Users/me/.vimrc' -> '...'
```

#### Multiple targets into a directory

```bash
ln -s /opt/app/bin/* /usr/local/bin/              # one link per file in /usr/local/bin
ln -s -t ~/bin /opt/a/run /opt/b/run2             # GNU
```

#### Absolute vs relative targets

The target string is stored **verbatim** and a relative target is resolved **relative to the directory that contains the link**, *not* your current directory.

```bash
cd /home/me
ln -s docs/readme.md /tmp/readme      # WRONG: /tmp/readme -> docs/readme.md -> /tmp/docs/readme.md (broken)
ln -s /home/me/docs/readme.md /tmp/readme   # OK: absolute
```

```bash
# Relative link inside a project (portable if the whole tree moves)
cd project
ln -s ../shared/config.yml app/config.yml   # app/config.yml -> ../shared/config.yml

# GNU: let ln compute the relative path
ln -sr shared/config.yml app/config.yml
```

| Use **absolute** targets when…                 | Use **relative** targets when…                         |
|------------------------------------------------|--------------------------------------------------------|
| Target is at a fixed system location (`/opt`, `/etc`) | Link and target move together (repos, archives, containers) |
| Link may be moved independently of the target  | Tree is mounted at different paths (Docker volumes, NFS) |

#### Linking to things that don't exist yet

`ln -s` does **not** validate the target — you can create a link before its target exists (it will be dangling until then).

```bash
ln -s /data/future.log app.log      # succeeds even if /data/future.log doesn't exist
```

---

### 4. Inspecting Symlinks

```bash
ls -l link                 # lrwxr-xr-x  1 me staff 11 Dec 18 10:00 link -> target/path
ls -la                     # show all, including dot-file links
ls -lL link                # show info about the TARGET instead (dereference)
ls -ld dirlink             # info about the link itself, not the dir contents
ls -ld dirlink/            # trailing slash → follows the link → shows the target dir
```

```bash
readlink link              # print stored target string (one level, unresolved)
readlink -f link           # fully resolved canonical absolute path (all levels)
readlink -e link           # GNU: like -f but fails if target doesn't exist
realpath link              # canonical absolute path
realpath -s link           # GNU: absolute but do NOT resolve symlinks
```

```bash
stat link                  # metadata of the link itself
stat -L link               # metadata of the target
stat -c '%N' link          # GNU: 'link' -> 'target'
stat -f '%N -> %Y' link    # macOS: link -> target
file link                  # link: symbolic link to /path/target
file -L link               # describe the target file
namei -l /usr/bin/java     # Linux: walk & show each component of a symlink chain
```

#### Tests in shell scripts

| Test        | True if…                                          |
|-------------|---------------------------------------------------|
| `[ -L p ]`  | `p` is a symlink (even if dangling). `-h` is identical |
| `[ -e p ]`  | `p` exists — **follows links**, false if dangling |
| `[ -f p ]`  | target is a regular file (follows links)          |
| `[ -d p ]`  | target is a directory (follows links)             |
| `[ p1 -ef p2 ]` | both resolve to the same device + inode       |

```bash
if [ -L "$p" ] && [ ! -e "$p" ]; then echo "$p is a broken symlink"; fi
```

---

### 5. Updating / Replacing a Symlink

#### Replace a file symlink

```bash
ln -sf new_target link
```

#### Replace a directory symlink — the classic trap

```bash
ln -s v1 current           # current -> v1
ln -sf v2 current          # ❌ creates v1/v2 (follows 'current' into v1)!
ln -sfn v2 current         # ✅ current -> v2  (-n: don't dereference dest)
ln -sfT v2 current         # ✅ GNU alternative
```

> Rule of thumb: **always use `ln -sfn`** when replacing links.

#### Atomic swap (zero-downtime)

`ln -sfn` is *unlink + create* — there's a tiny window where the link doesn't exist. For live systems, create a temp link and `rename(2)` it over the old one (rename is atomic):

```bash
# Linux (GNU)
ln -s releases/2026-12-18 current.tmp && mv -T current.tmp current

# macOS (BSD)
ln -s releases/2026-12-18 current.tmp && mv -h current.tmp current
```

Without `-T`/`-h`, `mv current.tmp current` would move the temp link **into** the directory that `current` points to.

---

### 6. Removing Symlinks

```bash
rm link                    # removes the link only; target untouched
unlink link                # same, exactly one file, no options
rm -i link                 # with confirmation
```

#### ⚠️ Trailing slash danger

```bash
rm dirlink                 # ✅ removes the link
rm dirlink/                # ❌ "is a directory" error (refers to target)
rm -rf dirlink/            # ❌❌ deletes CONTENTS of the target directory!
rmdir dirlink              # ❌ fails: Not a directory
```

> Never put a trailing slash on a symlink you intend to delete. Shell tab-completion adds one — remove it.

---

### 7. Finding Symlinks

```bash
find . -type l                          # all symlinks
find . -maxdepth 1 -type l -ls          # in current dir, with details
find . -type l -exec ls -l {} +         # list with targets
find / -type l -lname '/opt/old/*' 2>/dev/null   # links whose target matches pattern
find -L / -samefile /usr/bin/python3 2>/dev/null # everything resolving to that file
```

#### Broken (dangling) links

```bash
find . -xtype l                          # GNU
find -L . -type l                        # portable (Linux + macOS)
find . -type l ! -exec test -e {} \; -print   # portable, explicit

find -L . -type l -delete                # ⚠️ delete broken links (review first!)
find -L . -type l -print -exec rm {} +   # print + delete
```

#### Linux `symlinks` utility

```bash
symlinks -rv /path         # recursively list & classify: absolute, relative, dangling, other_fs
symlinks -rd /path         # delete dangling links
symlinks -rc /path         # convert absolute links to relative
```

---

### 8. How Common Commands Treat Symlinks

#### Follow or not follow — flags you'll see everywhere

| Flag | Meaning (in `cp`, `find`, `du`, `chown`, `chgrp`, …)       |
|------|------------------------------------------------------------|
| `-P` | **Never** follow symlinks (operate on the link)            |
| `-H` | Follow symlinks given on the **command line** only         |
| `-L` | Follow **all** symlinks                                    |
| `-h` | (`chown`, `chgrp`, `chmod` on BSD, `touch`) act on the link itself |

#### Copying

```bash
cp link dest               # copies the TARGET's content (follows)
cp -P link dest            # copies the link itself
cp -R dir dest             # recursive: symlinks copied as symlinks (-P default)
cp -RL dir dest            # recursive: replace links with real files/dirs
cp -a dir dest             # archive: preserves links, perms, times (GNU; macOS cp -a also OK)
```

#### rsync

```bash
rsync -a src/ dst/                     # -a includes -l: copy symlinks as symlinks
rsync -aL src/ dst/                    # transform symlinks into referent files/dirs
rsync -a --copy-unsafe-links src/ dst/ # copy only links pointing outside the tree
rsync -a --safe-links src/ dst/        # ignore links pointing outside the tree
rsync -a --copy-dirlinks src/ dst/     # treat dir symlinks as real dirs
```

#### tar / zip

```bash
tar -czf a.tgz dir         # stores symlinks as symlinks
tar -czhf a.tgz dir        # -h/--dereference: archive the targets (bsdtar: -L or -h)
zip -r  a.zip dir          # follows symlinks by default (stores files)
zip -ry a.zip dir          # -y: store symlinks as links
```

#### Navigation: logical vs physical paths

```bash
ln -s /var/log/nginx ~/logs
cd ~/logs
pwd                        # /Users/me/logs        (logical, default)
pwd -P                     # /var/log/nginx        (physical)
cd -P ~/logs               # cd and resolve the link
cd ..                      # logical: back to ~; after cd -P: /var/log
set -o physical            # bash: make cd/pwd always physical
```

#### Disk usage & search

```bash
du -sh dirlink             # size of the link (tiny)
du -shL dirlink            # size of the target tree
find dir -name '*.log'     # does NOT descend into dir symlinks
find -L dir -name '*.log'  # follows symlinks
grep -r  pattern dir       # GNU: skips symlinks met during recursion
grep -R  pattern dir       # GNU: follows all symlinks
```

---

### 9. Permissions and Ownership

- A symlink's own mode is almost always `lrwxrwxrwx` (`777`) and is **ignored** on Linux. Access is governed by the **target's** permissions (plus execute/search permission on every directory in the path).
- `chmod link` changes the **target**. On macOS `chmod -h link` changes the link's own mode (rarely useful).
- `chown link` changes the **target** (GNU default). Use `chown -h user:group link` to change the link itself.
- Creating a symlink requires write permission on the directory where the **link** is created — not on the target.

```bash
chown -h www-data:www-data /var/www/current     # change link ownership
chown -R  user dir                              # recursive, does NOT follow links (default -P)
chown -RL user dir                              # recursive, follows links  ⚠️
```

#### Linux protection in sticky directories

```bash
sysctl fs.protected_symlinks       # 1 = enabled (default on most distros)
```

With it enabled, symlinks in world-writable sticky dirs (e.g. `/tmp`) are only followed if the follower owns the link or the directory owner owns the link — mitigates `/tmp` symlink attacks.

---

### 10. Hard Links Quick Reference

```bash
ln original hardlink               # create a hard link
ls -li original hardlink           # same inode number (1st column), link count 2
stat -c '%h %i' original           # GNU: link count, inode
stat -f '%l %i' original           # macOS: link count, inode
find . -samefile original          # all hard links to this file
find . -inum 1234567               # by inode number
find . -type f -links +1           # files with more than one hard link
```

> Editors that "save by rename" (write temp file, then rename) break hard links — the name points to a new inode while the other names keep the old content.

---

### 11. Practical Use Cases

#### Dotfiles management

```bash
mkdir -p ~/dotfiles && cd ~/dotfiles
for f in .zshrc .vimrc .gitconfig; do
  ln -sfn "$HOME/dotfiles/$f" "$HOME/$f"
done
ln -sfn ~/dotfiles/nvim ~/.config/nvim
# Tool alternative: GNU Stow  →  cd ~/dotfiles && stow zsh vim git
```

#### Versioned releases / zero-downtime deploys

```text
/srv/app/
├── releases/
│   ├── 2026-12-01/
│   └── 2026-12-18/
├── shared/            (logs, uploads, .env)
└── current -> releases/2026-12-18
```

```bash
REL=/srv/app/releases/$(date +%F)
ln -sfn /srv/app/shared/.env "$REL/.env"
ln -s "$REL" /srv/app/current.tmp && mv -T /srv/app/current.tmp /srv/app/current
# Rollback
ln -s /srv/app/releases/2026-12-01 /srv/app/current.tmp && mv -T /srv/app/current.tmp /srv/app/current
```

#### Expose a binary on PATH

```bash
sudo ln -sfn /opt/maven/bin/mvn /usr/local/bin/mvn
ln -sfn ~/tools/kubectl-1.31 ~/bin/kubectl
```

#### Switch versions (JDK, Node, Python…)

```bash
sudo ln -sfn /Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home /opt/java/current
export JAVA_HOME=/opt/java/current
# Debian/Ubuntu manage this via symlink chains:
sudo update-alternatives --config java      # /usr/bin/java -> /etc/alternatives/java -> /usr/lib/jvm/...
```

#### Enable/disable configs (nginx, apache, systemd)

```bash
sudo ln -s /etc/nginx/sites-available/app.conf /etc/nginx/sites-enabled/app.conf
sudo rm /etc/nginx/sites-enabled/app.conf        # disable
sudo nginx -t && sudo systemctl reload nginx
# systemctl enable creates symlinks in /etc/systemd/system/*.wants/
```

#### Move a big directory to another disk transparently

```bash
mv ~/Library/Caches/huge /Volumes/External/huge
ln -s /Volumes/External/huge ~/Library/Caches/huge
```

#### Share config across projects in a monorepo

```bash
cd services/api && ln -s ../../config/.eslintrc.json .eslintrc.json
```

---

### 12. Scripting Recipes

#### Idempotent "ensure symlink"

```bash
ensure_link() {
  local target=$1 link=$2
  if [ -L "$link" ] && [ "$(readlink "$link")" = "$target" ]; then
    echo "ok: $link -> $target"; return 0
  fi
  if [ -e "$link" ] && [ ! -L "$link" ]; then
    mv -- "$link" "$link.bak.$(date +%s)"          # back up real file/dir
    echo "backup: $link"
  fi
  mkdir -p -- "$(dirname -- "$link")"
  ln -sfn -- "$target" "$link"
  echo "linked: $link -> $target"
}

ensure_link "$HOME/dotfiles/.zshrc" "$HOME/.zshrc"
```

#### Resolve a script's real directory (even when invoked via a symlink)

```bash
SCRIPT_DIR="$(cd -- "$(dirname -- "$(readlink -f -- "${BASH_SOURCE[0]}")")" && pwd)"
```

Portable fallback (older macOS without `readlink -f`):

```bash
src="${BASH_SOURCE[0]}"
while [ -L "$src" ]; do
  dir="$(cd -P -- "$(dirname -- "$src")" && pwd)"
  src="$(readlink -- "$src")"
  [[ $src != /* ]] && src="$dir/$src"
done
SCRIPT_DIR="$(cd -P -- "$(dirname -- "$src")" && pwd)"
```

#### Compute a relative target (when `ln -sr` isn't available)

```bash
rel=$(python3 -c 'import os,sys; print(os.path.relpath(sys.argv[1], sys.argv[2]))' \
      /abs/path/target "$(dirname /abs/path/link)")
ln -sfn "$rel" /abs/path/link

# GNU
realpath --relative-to="$(dirname link)" target
```

#### Convert all absolute links in a tree to relative (GNU)

```bash
find . -type l -lname '/*' | while IFS= read -r l; do
  t=$(readlink -- "$l"); ln -sfnr -- "$t" "$l"
done
```

#### Bulk retarget links (e.g. after moving `/opt/old` → `/opt/new`)

```bash
find / -xdev -type l -lname '/opt/old/*' 2>/dev/null | while IFS= read -r l; do
  t=$(readlink -- "$l"); ln -sfn -- "${t/#\/opt\/old/\/opt\/new}" "$l"
done
```

#### Replace a symlink with a real copy of its target

```bash
cp -RL -- link link.tmp && rm -- link && mv -- link.tmp link    # "materialize"
```

#### List links with targets as a table

```bash
find . -maxdepth 2 -type l -printf '%p\t->\t%l\n' | column -t   # GNU
find . -maxdepth 2 -type l -exec stat -f '%N -> %Y' {} +         # macOS
```

---

### 13. Security Considerations

- **TOCTOU / symlink races**: a script that checks a path then opens it can be tricked if an attacker swaps the path for a symlink in between. Use `mktemp` for temp files, never predictable names in `/tmp`.
- **`/tmp` attacks**: `echo data > /tmp/app.log` as root can overwrite `/etc/passwd` if `/tmp/app.log` is a planted link. Use `mktemp`, private dirs (`$XDG_RUNTIME_DIR`), and keep `fs.protected_symlinks=1`.
- **Path traversal via archives**: extracting untrusted tarballs/zips may create links pointing outside the target dir (`../../etc`). Inspect with `tar -tvf` first; GNU tar refuses some unsafe paths, but don't rely on it.
- **Web servers**: nginx `disable_symlinks on;` / Apache `Options -FollowSymLinks` (or `SymLinksIfOwnerMatch`) to prevent serving files outside the docroot.
- **Programs**: use `O_NOFOLLOW`, `lstat()` instead of `stat()`, and `openat()`-family calls when handling untrusted paths.
- **`rm -rf`, `chown -R`, `chmod -R` with `-L`** can escape the intended directory — default to not following.

---

### 14. Windows, WSL and Git Notes

#### Windows (cmd, run as admin or with Developer Mode enabled)

```bat
mklink link.txt target.txt          :: file symlink
mklink /D linkdir targetdir         :: directory symlink
mklink /J linkdir targetdir         :: junction (dirs, local volumes, no admin)
mklink /H link.txt target.txt       :: hard link
```

```powershell
New-Item -ItemType SymbolicLink -Path link -Target target
```

#### Git

- Git stores a symlink as a blob containing the target path with mode `120000`; it never follows it.
- `git config core.symlinks true|false` — when `false` (default on Windows without privileges), links are checked out as plain text files containing the path.
- Clone with links on Windows: `git clone -c core.symlinks=true <repo>` (requires Developer Mode or admin).
- Inspect: `git ls-files -s | grep ^120000`.
- Prefer **relative** links in repos; absolute links break on other machines.

#### WSL / Docker

- WSL-created Linux symlinks on `/mnt/c` may not be usable by Windows apps; create Windows links with `mklink` if Windows needs them.
- Docker `COPY` copies the **link**, not the target; links pointing outside the build context are broken in the image. Bind-mounts resolve links inside the container's filesystem view.

---

### 15. Troubleshooting

| Symptom                                                  | Cause / Fix                                                                  |
|----------------------------------------------------------|------------------------------------------------------------------------------|
| `No such file or directory` but `ls` shows the link      | Dangling link — check `readlink link`; relative path resolved from link's dir |
| `Too many levels of symbolic links` (`ELOOP`)            | Loop (`a -> b -> a`) or chain > 40 (Linux). Inspect with `namei -l path`      |
| `ln -sf` created a link **inside** the target directory  | Destination was a dir symlink — use `ln -sfn` (or `-T`)                       |
| `File exists`                                            | Destination exists — add `-f` (and `-n` for dir links)                        |
| `rm: cannot remove 'x/': Is a directory`                 | Trailing slash — use `rm x`                                                   |
| `Permission denied` creating link                        | No write permission on the link's parent directory                            |
| `Permission denied` reading through link                 | Target or a directory in its path lacks `r`/`x` permissions                   |
| Link works locally, broken on another machine/container  | Absolute target path differs — use relative targets                           |
| `ln: illegal option -- r` on macOS                       | BSD `ln` has no `-r` — use `gln -sr` or compute with `python3 os.path.relpath` |
| `readlink: illegal option -- f` (old macOS)              | Use `greadlink -f`, `realpath`, or the portable loop in §12                    |
| Program doesn't see the file through the link            | Some tools don't follow links (e.g. `find` without `-L`, sandboxed apps, web server `disable_symlinks`) |
| Git shows the link as a text file                        | `core.symlinks=false` — enable and re-checkout                                |

---

### 16. Quick Reference

| Task                                         | Command                                        |
|----------------------------------------------|------------------------------------------------|
| Create symlink                               | `ln -s target link`                            |
| Create / overwrite (file or dir link)        | `ln -sfn target link`                          |
| Relative link (GNU)                          | `ln -sr target link`                           |
| Create links for many files in a dir         | `ln -s /src/* /dest/`                          |
| Show where a link points                     | `readlink link`                                |
| Fully resolve                                | `readlink -f link` / `realpath link`           |
| Details of link vs target                    | `ls -l link` / `ls -lL link`                   |
| Is it a symlink?                             | `[ -L link ]`                                  |
| Is it broken?                                | `[ -L link ] && [ ! -e link ]`                 |
| Atomic replace                               | `ln -s new tmp && mv -T tmp link` (macOS `mv -h`) |
| Remove link                                  | `rm link` / `unlink link` (no trailing `/`)    |
| Find all links                               | `find . -type l`                               |
| Find broken links                            | `find -L . -type l`                            |
| Delete broken links                          | `find -L . -type l -delete`                    |
| Find links to a target                       | `find . -lname '*target*'`                     |
| Copy link as link                            | `cp -P link dest`                              |
| Copy dereferenced                            | `cp -L link dest` / `cp -RL dir dest`          |
| Change link ownership                        | `chown -h user:group link`                     |
| Physical working dir                         | `pwd -P` / `cd -P`                             |
| Hard link                                    | `ln target link`                               |
| Same file?                                   | `[ a -ef b ]` / `find . -samefile a`           |
