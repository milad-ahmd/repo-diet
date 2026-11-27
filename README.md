> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/repo-diet)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/repo-diet/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🥗 repo-diet

**Finds why a repo is heavy to clone: biggest blobs in history, committed junk, LFS candidates, a safe slim-down plan. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/repo-diet)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/repo-diet?style=social)](https://github.com/milad-ahmd/repo-diet)
![Category](https://img.shields.io/badge/category-Fun%20%26%20Viral-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/repo-diet/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- repo-diet
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/repo-diet /tmp/repo-diet
mkdir -p ~/.claude/skills && cp -r /tmp/repo-diet/skills/repo-diet ~/.claude/skills/
```

**Per project:** copy `skills/repo-diet` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/repo-diet/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Why is our .git folder 900 MB when the code is 20 MB?
Someone committed a huge video and deleted it, is it still bloating the repo?
```

The full workflow, rules and output format are in [`SKILL.md`](skills/repo-diet/SKILL.md).

## 🔎 Sample output

`repo_diet.py` is plain Python 3 with no dependencies and only reads git. It never rewrites history or pushes. Real output on a demo repo where someone committed a launch video and a database dump, then deleted them:

```text
$ python3 repo_diet.py --top 3

REPO DIET  diet-demo
20.9 MB of history; 80% is files you already deleted. That is 14 floppy disks, or 1.7 seconds to clone at 100 Mbit/s.
.git: 20.9 MB on disk · checkout: 4.1 MB in 6 files · 8 blobs in history

Biggest blobs ever committed (size / on disk):
   1. assets/launch-video.mp4                          12.6 MB /   12.6 MB  deleted     added bdf133c883 2024-05-11
   2. db-dump.sql.gz                                    4.2 MB /    4.2 MB  deleted     added bdf133c883 2024-05-11
   3. docs/brand.psd                                    3.1 MB /    3.1 MB  in HEAD     added 85e6b24d98 2024-06-01
Heaviest paths, all versions:
  assets/launch-video.mp4                              12.6 MB    1 version  deleted
  db-dump.sql.gz                                        4.2 MB    1 version  deleted
  docs/brand.psd                                        3.1 MB    1 version  in HEAD

Junk committed now (fix with .gitignore + git rm --cached, no history rewrite):
  dependencies                   2 files  921.6 KB  NOT in .gitignore  add: node_modules/
      web/node_modules
  OS junk                        1 file       1 B  NOT in .gitignore  add: .DS_Store
      .DS_Store
Git LFS candidates (large binaries not tracked by LFS), 1 total:
  docs/brand.psd                                              3.1 MB

History bloat: 16.8 MB in deleted files. Rewriting history fixes it but changes every commit hash, needs a force push and a re-clone by everyone. NOT run, suggestions only:
  git filter-repo --invert-paths --path assets/launch-video.mp4 --path db-dump.sql.gz
  git filter-repo --strip-blobs-bigger-than 4M

Note: on-disk sizes of delta-compressed objects depend on how git packed them (git cat-file docs)
Verdict: findings, see above
```

The agent fixes the cheap things first (.gitignore plus `git rm --cached`, a normal commit). History rewrites stay suggestions until you say so, with a backup clone first and the cost spelled out: new commit hashes, a force push, and everyone re-cloning.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
