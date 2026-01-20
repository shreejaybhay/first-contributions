# Git & GitHub Commands — Compact Cheat Sheet

A concise, practical reference of common Git and GitHub commands with short explanations and examples. Not exhaustive — just the commands you’ll use daily.

---

# Setup

- `git config --global user.name "Your Name"` — set name.
- `git config --global user.email you@example.com` — set email.
- `git config --global core.editor "code --wait"` — change default editor.
- `ssh-keygen -t ed25519 -C "you@example.com"` — create SSH key.

# Create / Clone

- `git init` — initialize a repo locally.
- `git clone <repo-url>` — clone remote repo.
- `gh repo create <name> --public` — create repo on GitHub (gh CLI).

# Basic Local Workflow

- `git status` — show changes.
- `git add <file>` or `git add .` — stage changes.
- `git commit -m "message"` — commit staged changes.
- `git commit --amend -m "new msg"` — modify last commit (local only).

# Syncing with Remote

- `git remote -v` — list remotes.
- `git push` or `git push origin <branch>` — push branch.
- `git pull` — fetch + merge from tracked remote branch.
- `git fetch` — download refs and objects (no merge).
- `git pull --rebase` — rebase local commits on top of remote.

# Branching

- `git branch` — list branches.
- `git branch <name>` — create a branch.
- `git switch <name>` or `git checkout <name>` — switch branches.
- `git switch -c <name>` or `git checkout -b <name>` — create + switch.
- `git merge <branch>` — merge another branch into current.
- `git rebase <branch>` — replay current branch onto `<branch>` (careful with shared branches).

# Inspecting History

- `git log` — commit history.
- `git log --oneline --graph --all` — compact history graph.
- `git show <commit>` — show commit details.
- `git diff` — show unstaged changes.
- `git diff --staged` — show staged vs HEAD.

# Undo / Recovery

- `git restore <file>` — discard local unstaged changes.
- `git restore --staged <file>` — unstage file.
- `git reset --soft <commit>` — move HEAD to commit, keep changes staged.
- `git reset --mixed <commit>` — default; unstages changes.
- `git reset --hard <commit>` — WARNING: deletes changes to match commit.
- `git revert <commit>` — create a new commit that undoes `<commit>` (safe for shared history).

# Stash

- `git stash` — save local changes.
- `git stash list` — list stashes.
- `git stash apply` — reapply most recent stash.
- `git stash pop` — apply and drop stash.
- `git stash branch <name>` — create branch from stash and apply.

# Tags

- `git tag` — list tags.
- `git tag -a v1.0 -m "Release 1.0"` — annotated tag.
- `git push origin --tags` — push tags to remote.

# Remotes & Collaboration

- `git remote add origin <url>` — add remote.
- `git remote set-url origin <new-url>` — change remote URL.
- `git fetch origin` — fetch from origin.
- `git push origin --delete <branch>` — delete remote branch.

# Cherry-pick & Bisect

- `git cherry-pick <commit>` — apply a commit from another branch.
- `git bisect start` / `git bisect bad` / `git bisect good <commit>` — binary search to find bad commit.

# Submodules

- `git submodule add <repo> <path>` — add submodule.
- `git submodule update --init --recursive` — clone/init submodules.

# Useful Tips

- `git clean -fd` — remove untracked files and dirs (use with caution).
- `git reflog` — see HEAD history (recover lost commits).
- `git blame <file>` — who changed each line.
- `git config --global alias.s "status -sb"` — example alias; then `git s`.

# GitHub (web and gh CLI) — Common Commands

- `gh auth login` — authenticate gh CLI.
- `gh repo fork <owner/repo>` — fork a repo.
- `gh pr create --base main --head mybranch -t "Title" -b "Body"` — create PR from CLI.
- `gh pr checkout <number|url>` — checkout PR locally.
- `gh pr merge <number> --merge` — merge PR (options: --squash, --rebase).
- `gh issue create -t "Issue" -b "Description"` — create issue.
- `gh release create v1.0 --title "v1.0" --notes "Release notes"` — create a release.
- `gh workflow run <workflow.yml>` — trigger GitHub Actions workflow.

# Workflow Shortcuts (Common Patterns)

- Create feature branch and push:

  ```bash
  git switch -c feat/awesome
  # work, add, commit
  git push -u origin feat/awesome
  ```

- Update local main from remote and rebase feature:

  ```bash
  git checkout main
  git pull --rebase
  git checkout feat/awesome
  git rebase main
  ```

- Fix last commit message:

  ```bash
  git commit --amend -m "Better message"
  git push --force-with-lease
  ```

---

# Quick Reference: Flags you’ll see often

- `-m "msg"` — message.
- `-a` — auto-stage tracked files when committing.
- `-f` / `--force` — override; dangerous.
- `--force-with-lease` — safer forced push.
- `-u` / `--set-upstream` — set upstream for branch.

---
