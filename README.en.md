<div align="center">

# Git and GitHub Tutorial

**Version control explained from the inside out: the three areas, blob / tree / commit, how branches really work, and the commands you actually type**

[简体中文](README.md) | English | [日本語](README.ja.md) | [한국어](README.ko.md)

</div>

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

---

A beginner-friendly **Git tutorial** and **GitHub guide**. Instead of memorizing commands, it explains where your files live, what a commit actually contains, and why creating a branch is instant — then gives you the commands to run.

By the end you can do the whole loop yourself: **init → stage → commit → branch → merge → push to GitHub**.

There is also a visual, interactive note page: [`index.html`](index.html) — a single self-contained file you can open in any browser.

## Table of contents

- [Git vs GitHub](#git-vs-github)
- [The three areas of Git](#the-three-areas-of-git)
- [What is inside a commit: blob, tree, commit](#what-is-inside-a-commit-blob-tree-commit)
- [Why one changed character changes the hash](#why-one-changed-character-changes-the-hash)
- [Do thousands of commits fill up your disk](#do-thousands-of-commits-fill-up-your-disk)
- [A branch is just a label](#a-branch-is-just-a-label)
- [The first trap: history you cannot delete](#the-first-trap-history-you-cannot-delete)
- [From zero to your first push](#from-zero-to-your-first-push)
- [Command cheat sheet](#command-cheat-sheet)
- [GitHub collaboration: fork, PR, star](#github-collaboration-fork-pr-star)
- [FAQ](#faq)

## Git vs GitHub

| | Git | GitHub |
| --- | --- | --- |
| What it is | A **version control tool** installed on your computer | A **website** that hosts Git repositories |
| Origin | Linus Torvalds, 2005, built for Linux kernel development | Launched 2008, acquired by Microsoft in 2018 for $7.5B |
| Network | Not required — full history lives in the local `.git` folder | Required — it is the cloud copy and collaboration layer |
| Solves | "What changed, who changed it, and why" | "Where does it live, who works on it, how do others contribute" |

GitLab, Gitee and Bitbucket are alternative hosting sites; GitHub is simply the most popular one.

## The three areas of Git

![The three areas of Git: working directory, staging area, local repository](assets/git-three-areas.svg)

1. **Working directory** — the folder you edit. Change anything.
2. **Staging area** — a box you pack this commit from. You choose what goes in.
3. **Local repository** — the actual archive, stored in the hidden `.git` folder.

Every command is just moving changes between these three:

```bash
git add .                  # working directory → staging area
git commit -m "message"    # staging area → local repository
git push                   # local repository → remote (GitHub)
```

Why a staging area at all? Because you often change several things at once but want to record only some of them. Packing first keeps each commit about one coherent change, which makes history readable later.

## What is inside a commit: blob, tree, commit

![blob objects form a tree, and a commit points to the tree](assets/git-objects.svg)

- **blob** — the content of one file. It does not know its own filename.
- **tree** — a directory listing: which folders and files exist at this level, and which blob each file maps to.
- **commit** — one snapshot. It records which tree it uses, plus author, timestamp, message, and **the previous commit**.

That pointer to the previous commit is what chains thousands of snapshots into a timeline you can walk backwards.

## Why one changed character changes the hash

Git identifies every object by a **hash** — a 40-character fingerprint computed from the content itself.

- Same content → same hash
- One character changed → completely different hash

This makes content tamper-evident and guarantees that identical content is stored only once.

## Do thousands of commits fill up your disk

No. If your project has 100 files and you change one of them:

- The other 99 produce the same hashes as before, so Git knows it already has them
- The new commit **reuses the existing blobs**; only the changed file is written
- Periodic compression (GC) keeps things compact

What does bloat a repository is a large binary committed into history — see the next section.

## A branch is just a label

Create a branch to try a feature without risking your mainline; merge it if it works, throw it away if it does not. In teams, each developer works on their own branch and merges when done.

Internally a branch is **a pointer to one commit**, so creating one is instant and costs almost nothing. The default branch is usually `main`, and the label moves forward automatically with each commit.

If two people change the same line, Git stops and tells you — that is a **merge conflict**, and you decide what to keep.

```bash
git switch -c feature    # create and switch (-c = create)
git switch main          # back to the mainline
git merge feature        # bring the changes in
git branch -d feature    # delete the branch afterwards
```

## The first trap: history you cannot delete

Accidentally commit a few-hundred-megabyte file or an `.env` with secrets, delete it, commit again — and the repository **does not shrink**. The old snapshot still references that blob, and it remains recoverable from history. Secrets are the same: anyone can read them in the log.

Exclude them **before** committing:

```gitignore
node_modules/
.venv/
.env
*.pem
*.key
```

To untrack an already-committed file (without deleting it locally):

```bash
git rm --cached .env
```

Cleaning a large file that is already in history requires rewriting it with [`git filter-repo`](https://github.com/newren/git-filter-repo). Getting `.gitignore` right up front is far cheaper.

## From zero to your first push

```bash
# 1. one-time identity setup
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 2. create a repository and check status
git init
git status

# 3. record a snapshot
git add .
git commit -m "Initial commit"
git log --oneline --graph --all

# 4. connect to GitHub (create an empty repo on the website first, no README)
git remote add origin https://github.com/<user>/<repo>.git
git branch -M main
git push -u origin main

# 5. daily loop
git pull
# ...edit files...
git add .
git commit -m "Fix layout glitch on the login page in Safari"
git push
```

## Command cheat sheet

| Goal | Command |
| --- | --- |
| Show status | `git status` |
| Show changes line by line | `git diff` |
| Stage all / one file | `git add .` / `git add file` |
| Commit | `git commit -m "message"` |
| Show history | `git log --oneline --graph` |
| Create and switch branch | `git switch -c branch` |
| Switch branch | `git switch branch` |
| Merge branch | `git merge branch` |
| Discard changes in a file | `git restore file` |
| Unstage a file | `git restore --staged file` |
| Undo last commit, keep changes | `git reset --soft HEAD~1` |
| Safely revert a commit | `git revert <hash>` |
| Shelve changes temporarily | `git stash` / `git stash pop` |
| Add a remote | `git remote add origin <url>` |
| First push | `git push -u origin main` |
| Pull remote changes | `git pull` |
| Clone a repository | `git clone <url>` |

## GitHub collaboration: fork, PR, star

- **fork** — copy someone else's repository to your account and change it freely.
- **pull request (PR)** — propose your changes back to the original project for review and merge.
- **star** — bookmark plus a popularity signal.
- **open source** — source code published so others can read, use and improve it.

A rejected push (`rejected: fetch first`) usually means a teammate pushed before you: run `git pull --rebase`, resolve conflicts, push again.

## FAQ

**Do I need to know programming to learn Git?**
No. Git tracks versions of any file — documents and papers included.

**`main` vs `master`?**
Only the default branch name. GitHub has used `main` since 2020; older repos may still use `master`. Check with `git branch --show-current`.

**How should a commit message read?**
One line describing what changed: `Fix layout glitch on the login page in Safari`. Never just "update".

**I committed a secret by accident — what now?**
Revoke the key on the provider immediately, then clean the history. A deleted file is still public if it is in the log.

## License

[MIT](LICENSE) · Free to use and redistribute with attribution.

**Keywords**: git tutorial · github for beginners · version control · staging area · commit · branch · pull request · gitignore

## Friend Links

Other projects under the same account (web page when GitHub Pages exists, otherwise the repository), oldest to newest.

### Tutorials · Tools · Finance

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [计算机网络入门教程](https://dujeongil-galaxy.github.io/computer-network-beginner-guide/)

### Safety · Rights · Emergency

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)

### Society · Public Issues

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · Switch 退货话题讨论](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)

### Data · Observation · Essays

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)

### Site Home

- [站点首页](https://dujeongil-galaxy.github.io/) — 同一账号下所有项目的入口


## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
