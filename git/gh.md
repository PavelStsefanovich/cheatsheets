# GITHUB CLI (`gh`) — COUNTERPARTS TO `git/git.md`

> This guide assumes Ubuntu 20.04 as host OS. It mirrors the sections in [git.md](./git.md).
>
> **How to read this doc:** Many workflows still use **Git locally** (`git push`, `git sparse-checkout`, `git bisect`, submodules, and so on). `gh` covers **GitHub account auth**, **repository and release metadata on GitHub**, and **pull requests / Actions / browsing**. Sections marked *Git only* list the matching `git` commands from `git.md` when there is no `gh` equivalent.

```bash
# install (Debian/Ubuntu example)
type -p gh >/dev/null || sudo mkdir -p -m 755 /etc/apt/keyrings \
  && wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
  && sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
  && sudo apt update && sudo apt install gh -y
```


## INITIAL GIT CONFIG

Git `user.name` / `user.email`, editor, merge/diff tools, and aliases remain **`git config`** only. Use `gh` for **GitHub authentication** and **HTTPS Git credential wiring**.

```bash
# log in (HTTPS token and/or SSH; follow prompts)
gh auth login

# configure Git to use gh as credential helper for github.com (HTTPS clone/push)
gh auth setup-git

# show active account and auth method per host
gh auth status

# print a token (scripts/CI — handle securely)
gh auth token

# refresh credentials
gh auth refresh

# log out
gh auth logout

# prefer SSH or HTTPS for gh repo clone / generated URLs
gh config get git_protocol
gh config set git_protocol ssh
# or: gh config set git_protocol https
```

### YubiKey FIDO2 SSH Authentication (Windows 11 + WSL2)

Generating keys and pointing Git at `ssh.exe` stays the same as in `git.md`. On the **GitHub account** side, register or retire keys with `gh` instead of the web UI.

```bash
# add the public key file to your GitHub account (after ssh-keygen)
gh ssh-key add ~/.ssh/id_ed25519_sk.pub --title "yubikey-fido2"

# list keys on GitHub
gh ssh-key list

# remove a key from GitHub (get ID from list)
gh ssh-key delete <key-id>

# still verify SSH to GitHub with OpenSSH (not gh)
ssh.exe -T git@github.com
```

Commit signing on GitHub: upload GPG keys with `gh gpg-key add`, `gh gpg-key list`, `gh gpg-key delete`.


## NEW GIT REPO

Replaces “create empty repo on GitHub, `git remote add`, `git push`” when the remote is **GitHub**.

```bash
# interactive create
gh repo create

# empty GitHub repo + push existing local folder (no README on GitHub if you use --source from existing git tree)
cd <local_project_dir>
git init --initial-branch=main
git add .
git commit -m "First commit"
gh repo create <repo_name> --private --source=. --remote=origin --push
# --public | --private | --internal

# create on GitHub only (then wire up Git yourself)
gh repo create owner/repo --public --description "..."
# clone URL from:
gh repo view owner/repo --json sshUrl,url -q .sshUrl

# create and clone in one step (adds origin)
gh repo create my-app --public --clone

# templates (optional; avoid if you want a truly empty remote like git.md recommends)
gh repo create my-app --public --gitignore Node --license mit
```

Local `git init`, `git add`, and `git commit` are unchanged; `gh repo create --source` / `--push` replaces manual `remote add` + first push when you use those flags.


## REMOTE OPERATIONS

### Common Operations

```bash
# URL for the repo inferred from current directory (or pass owner/repo)
gh repo view --json url,sshUrl,nameWithOwner -q '"\(.nameWithOwner) \(.sshUrl)"'

# summary of the GitHub repo (default branch, permissions, etc.)
gh repo view
gh repo view owner/repo --web

# remember default repo for this directory (-R works everywhere after this)
gh repo set-default owner/repo

# clone (respects gh git_protocol; pass git clone flags after --)
gh repo clone owner/repo
gh repo clone owner/repo my-dir -- --depth=1

# fork on GitHub and clone (adds upstream remote by default)
gh repo fork owner/repo --clone

# clone a fork without adding upstream remote
gh repo clone owner/my-fork --no-upstream

# fork on GitHub without cloning yet
gh repo fork owner/repo --clone=false

# push / track branches / add arbitrary remotes — Git only:
# git push -u origin <branch>, git remote add, git branch --set-upstream
```

### Update local workspace after main branch rename on remote

Renaming the **default branch on GitHub** (e.g. `main` → `v1`):

```bash
# on GitHub (requires admin); then locally still use git.md git commands
gh repo edit owner/repo --default-branch v1
```

Local branch rename, fetch, and upstream tracking remain **Git only** (`git branch -m`, `git fetch`, `git branch -u`, `git remote set-head` — see `git.md`).

### Sparse checkout (partial clone)

`gh` only wraps `git clone`; sparse checkout is still **Git** after clone.

```bash
# partial clone + sparse (git flags after --)
gh repo clone owner/monorepo -- --filter=blob:none --sparse
cd monorepo
git sparse-checkout set apps/web docs

# add paths / disable sparse / list paths — same as git.md
git sparse-checkout add tools
git sparse-checkout disable
git sparse-checkout list
```


## HISTORY OPERATIONS

Most history operations are **Git only**. `gh` helps inspect GitHub-hosted refs and merged work.

### Show Git Graph

*Git only:* `git log --graph --oneline --all`

```bash
# open commit or branch on GitHub
gh browse <commit-sha>
gh browse main

# recent commits via API (scripting)
gh api repos/{owner}/{repo}/commits -q '.[].sha' | head
```

### Find Common Ancestor

*Git only:* `git merge-base HEAD <branch_to_compare>`

```bash
# compare two refs on GitHub (merge base + ahead/behind + commits)
gh api repos/{owner}/{repo}/compare/<base>...<head>
```

### Revert Changes

*Git only:* `git reset`, `git push -f` (see `git.md`).

For **merged pull requests**, revert via GitHub (creates a revert PR):

```bash
gh pr revert <pr-number>
# optional: gh pr revert <pr-number> --draft -t "Revert ..."
```

### Merge Branches With Unrelated History

*Git only:* `git pull … --allow-unrelated-histories`, then `git push`.

Use a normal PR workflow on GitHub if the remote already exists:

```bash
gh pr create --base main --head my-branch --title "Merge unrelated histories"
```

### Reapply Orphaned/Unreachable Commit

*Git only:* `git reflog`, `git cherry-pick` (see `git.md`).

```bash
# inspect a commit on the web
gh browse <commit_sha>
```


## TAGS OPERATIONS

Git tags in your local clone are still **`git fetch --tags`**, `git tag`, `git show`, `git diff`, `git log` (see `git.md`). On **GitHub**, use `gh` for **releases** and REST **compare** / **tags** APIs.

```bash
# list GitHub Releases (often tied to annotated tags)
gh release list
gh release view v1.2.3
gh release view v1.2.3 --json tagName,targetCommitish,publishedAt

# create a release from an existing tag (or let gh create the tag)
gh release create v1.2.3 --title "v1.2.3" --notes-file CHANGELOG.md
gh release create v1.2.3 --target main --generate-notes

# download release assets
gh release download v1.2.3

# list annotated tags on GitHub (API)
gh api repos/{owner}/{repo}/tags --paginate

# compare two tags (like git diff / log between tags)
gh api repos/{owner}/{repo}/compare/tag1...tag2
gh api repos/{owner}/{repo}/compare/tag1...tag2 --jq '.files[].filename'

# pull tags into local repo — Git only
# git fetch --tags
# git pull --tags
```


## DEBUGGING OPERATIONS

### Find Bad Commit With Git Bisect

*Git only:* full `git bisect` workflow in `git.md`.

Optional GitHub adjacency:

```bash
# run a script on each bisect step that uses GitHub Actions / checks (custom script still drives bisect)
# git bisect run ./my-test.sh

# inspect the bad commit once bisect finishes
gh browse <bad-commit-hash>

# view workflow runs for a branch or commit
gh run list --branch main
gh run view <run-id> --log-failed
```


## SUBMODULES

Clone flags pass through `gh repo clone` the same as `git clone`.

```bash
# parent + submodules
gh repo clone owner/parent-repo -- --recurse-submodules

# init/update after the fact — Git only
# git submodule update --init --recursive
# git update-index --cacheinfo 160000,<sha>,<path>
```

Submodule troubleshooting (detached HEAD inside submodule) is **Git only** (`git.md`).


## MACOS NOTES

```bash
# gh stores credentials in the macOS keychain during gh auth login
gh auth login

# optional: still use osxkeychain for plain git against non-GitHub remotes
# git config --global credential.helper osxkeychain
```


## LINKS

- [GitHub CLI manual](https://cli.github.com/manual/)
- [GitHub CLI repository](https://github.com/cli/cli)
- Companion local Git reference: [git.md](./git.md)
- [10 Secret Git Commands](https://dev.to/arpitstack/10-secret-git-commands-that-will-save-you-5-hours-every-week-1mpn) (Git-focused; not `gh`-specific)