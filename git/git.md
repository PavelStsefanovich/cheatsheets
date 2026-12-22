# GIT CONFIGURATION AND ADVANCED USAGE

> This guide assumes Ubuntu 20.04 as host OS


## INITIAL GIT CONFIG

```bash
# minimum config
git config --global user.name "Your Name"
git config --global user.email "youremail@yourdomain.com"

# additional config
git config --global init.defaultBranch main
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -nosession"
git config --global merge.tool p4merge
git config --global mergetool.p4merge.path "C:/Program Files/Perforce/p4merge.exe"
git config --global diff.tool p4merge
git config --global difftool.p4merge.path "C:/Program Files/Perforce/p4merge.exe"
git config --global alias.hist "log --all --graph --decorate --oneline"

# credentials (Windows)
git config --global credential.helper wincred

# credentials (WSL)
git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager.exe"
# older version of Git:
# git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/libexec/git-core/git-credential-wincred.exe"
# Microsoft Docs: https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-git

# verify global config
git config --list
```

### YubiKey FIDO2 SSH Authentication (Windows 11 + WSL2)

An `ed25519-sk` key keeps the private key inside the YubiKey hardware (`id_ed25519_sk` on disk is only a non-secret FIDO2 key handle), and WSL2 Git can invoke Windows OpenSSH (`ssh.exe`) directly to trigger Windows 11 WebAuthn prompts without `ssh-agent`, `socat`, or `npiperelay`.

```bash
# 1. Generate the FIDO2 SSH key (from WSL2 or PowerShell)
# With PIN + physical touch on every git operation:
ssh-keygen.exe -t ed25519-sk -O resident -O verify-required -C "yubikey-fido2"

# Or physical touch only (no PIN prompt on every git command):
ssh-keygen.exe -t ed25519-sk -O resident -C "yubikey-fido2"

# 2. Print the public key to add in GitHub (Settings -> SSH and GPG keys)
powershell.exe -NoProfile -Command 'Get-Content "$env:USERPROFILE\.ssh\id_ed25519_sk.pub"'

# 3. Point WSL2 Git to Windows OpenSSH (native WebAuthn YubiKey prompt)
git config --global core.sshCommand "ssh.exe"

# 4. Test GitHub SSH authentication
ssh.exe -T git@github.com

# 5. Retire any temporary pre-YubiKey SSH key in WSL2 (also delete it from GitHub)
shred -u ~/.ssh/id_ed25519_temp* 2>/dev/null || rm -f ~/.ssh/id_ed25519_temp*
ssh-add -D 2>/dev/null || true
```



## NEW GIT REPO
```bash
# Create a new repository on remote hosting (GitHub/GitLab/etc.).
# To avoid errors, do not initialize the new repository with README, license, or gitignore files.

# initialize the local directory as a Git repository.
git init --initial-branch=main

# add the files, stage them commit
git add .
git commit -m "First commit"

# add the remote repository URL
git remote add origin <remote_repo_url>
git remote -v # this verifies the new remote URL

# push local repo to remote
git push origin main
```



## REMOTE OPERATIONS

### Common Operations
```bash
# show only remote URL
git config --get remote.origin.url

# show full origin configuration
git remote show origin

# add remote
git remote add <remote> <url>.git

# push local branch/tags to specific remote
git push -u <remote> <local_branch>
git push -u <remote> --all
git push -u <remote> --tags

# set specifi remote to track local branch
git branch --set-upstream <local_branch> <remote>/<remote_branch>
```

### Update local workspace after main branch rename on remote
Assuming old default branch was `main` and new one is `v1`

```bash
git branch -m main v1
git fetch origin
git branch -u origin/v1 v1
git remote set-head origin -a 
```

### Sparse checkout (partial clone)
Use sparse checkout when you only need part of a large remote repository. Git 2.25+ supports **cone mode** (`--cone`), which is faster and matches top-level directories (and everything under them).

#### Clone remote repo with only selected directories
`--filter=blob:none` avoids downloading file blobs you are not checking out yet (partial clone). Omit it if your Git host or policy does not support partial clones.

```bash
# clone without populating the working tree yet; enable sparse checkout
git clone --filter=blob:none --sparse <remote_repo_url>
cd <repo_dir>

# cone mode: keep only these paths (directories at repo root or nested paths)
git sparse-checkout set <dir1> <dir2>/subfolder

# example: only apps/web and docs from a monorepo
# git sparse-checkout set apps/web docs
```

If the repo is already cloned normally, turn on sparse checkout and shrink the working tree:

```bash
cd <repo_dir>
git sparse-checkout init --cone
git sparse-checkout set <dir1> <dir2>
```

Non-cone mode (arbitrary path patterns) — use only when cone mode is too coarse:

```bash
git sparse-checkout init --no-cone
git sparse-checkout set '/*' '!/unwanted-top-level' '/wanted/**'
```

#### Add more directories later
Cone mode (typical):

```bash
cd <repo_dir>
git sparse-checkout add <another_dir>
# multiple paths in one command:
# git sparse-checkout add tools scripts/extra
```

Non-cone mode (same command; arguments are patterns instead of directories):

```bash
git sparse-checkout add '<path/pattern>'
```

After `add`, new paths appear in the working tree; pull/merge as usual (`git pull`, `git fetch` + `git merge`).

#### Check out the full repository
Disable sparse checkout and populate the entire tree from the current commit:

```bash
cd <repo_dir>
git sparse-checkout disable
```

To list what is currently included (cone or non-cone):

```bash
git sparse-checkout list
```


## HISTORY OPERATIONS

### Show Git Graph
```bash
git log --graph --oneline --all
```

### Find Common Ancestor
```bash
# run from the branch in question
git merge-base HEAD <branch_to_compare>
```

### Revert Changes
```bash
# revert the workspace to the last commit
git reset --hard HEAD

# revert to a specific commit and delete all commits after that
# (!) this rewrites Git history,
# so be carefull with commits that have already been pushed
git reset --hard <some_commit>
# to add a note of the reset operation to the history:
git reset --soft HEAD@{1}
git commit -m "Reverting to the state at commit <some_commit>"
git push -f
```

### Merge Branches With Unrelated History
```bash
git pull <unrelated_branch> --allow-unrelated-histories
# this may result in the merge conflicts; resolve them, commit and push to update remote
git push origin <your_branch>
```

### Reapply Orphaned/Unreachable Commit
```bash
# show local reference log and find the specific commit_hash
git reflog
# make sure you are on the branch to where you want to apply this commit
git checkout <your_branch>
# apply the commit to current branch
git cherry-pick <commit_hash>
```


## TAGS OPERATIONS

```bash
# pull latest tags
git pull --tags

# list tags with dates
git log --tags --simplify-by-decoration --pretty="format:%ci %d"

# list gags with commit hashes
git show-ref --tags

# show hash for single tag
git show-ref {tag_name}

# show details of the commit hash
git show {commit_sha}

# compare tags
git diff tag1 tag2

# show log between tags
git log tag1..tag2

# show only list of changed files
git diff tag1 tag2 --stat

# show diff for a particular file
git diff tag1 tag2 -- some/file/name
```


## DEBUGGING OPERATIONS

### Find Bad Commit With Git Bisect
> Git Bisect is a powerful tool in Git that helps you identify the specific commit that introduced a bug or an issue in your codebase. It uses a binary search algorithm to efficiently narrow down the range of commits to find the problematic one.

> To start using Git Bisect, you need to provide two pieces of information:
> 1. A commit where the code is known to be good.
> 2. A commit where the bug is present.
> 
> Git Bisect will then split the range of commits between the "good" and "bad" commits in half and check out a commit in the middle. You need to test this commit and inform Git whether it is "good" or "bad". Git will continue this process, narrowing down the range until it identifies the exact commit that introduced the bug.

```bash
# Start the Bisect Process
git bisect start

# Mark the Bad Commit (specify the point of time where bug exists; HEAD - is current head)
git bisect bad HEAD

# Mark the Good Commit (specify the point of time where bug is not yet present)
git bisect good <commit-hash> # alternatively, use tag instead of commit hash

# Git automatically switches to commit in the middle between good and bad.
# Test the source, virify if bug is present.
# if the bug is still present:
git bisect bad
# or, if the bug is not present:
git bisect good
# or, if commit cannot be tested (e.g. cannot compile, cannot verify):
git bisect skip
# Git will continue this process until it identifies the commit that introduced the bug.
# Eventually Git will report "<bad-commit-hash> is the first bad commit"

# Stop the Bisect Process and Return to original branch
git bisect reset

# (Automation)
# You can automate the bisect process using a script:
git bisect run <script>
```



## SUBMODULES
A Git repository may include reference to another repository using [Git Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)

```bash
# clone parent and simultaneously initialize submodlue repo
git clone --recurse-submodules https://github.com/parent_repo.git

# if cloned as usual, initialize submodule repo later
cd <parent_repo_root_dir>
git submodule update --init --recursive

# Submodule repository reference always points to the specific commit SHA.
# To change the commit that you want to point to, run the following command
# while replacing <commit_sha> and <submodule_repo_dir_name> with correct value:
cd <parent_repo_root_dir>
git update-index --cacheinfo 160000,<commit_sha>,<submodule_repo_dir_name>

# to make this change permanent for everyone, commit and push to remote origin.
```

> NOTE: Visual Studio Code manages index update automatically.

### Troubleshooting
Regardless of the way Git index is updated (VS Code or manually), it may result in the "detached HEAD" state in the submodule repository.
In order to merge your local changes back into the branch that submodule originally pointed to, do the following:

```bash
cd <submodule_repo_dir>
git branch tmp
git checkout <original_submodule_branch>
git merge tmp
git push
git branch -d tmp
```



## MACOS NOTES

```bash
# use keychain to cache Git secret (https://medium.com/codex/git-credentials-on-macos-caching-updating-and-deleting-your-git-credentials-8d22b6126533)
git config --global credential.helper osxkeychain
```



## LINKS
- [10 Secret Git Commands](https://dev.to/arpitstack/10-secret-git-commands-that-will-save-you-5-hours-every-week-1mpn)
