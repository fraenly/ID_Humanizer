# Upstream

id-humanizer is a fork of [blader/humanizer](https://github.com/blader/humanizer) (MIT).

| Item | Value |
|---|---|
| Forked from | `4440bf266fc1958ed52729e830c0c9139f6dbfc3` (2026-12-30) |
| Last upstream commit reviewed | `4440bf266fc1958ed52729e830c0c9139f6dbfc3` |

The skill text here is Indonesian and has 43 patterns. Upstream is English and numbers its patterns differently, so changes are ported by hand. Do not merge upstream into this repository.

## How to port upstream changes

1. Add the remote once: `git remote add upstream https://github.com/blader/humanizer.git`
2. Fetch without tags, so upstream release tags do not appear as ours: `git fetch --no-tags upstream`
3. List new commits: `git log --oneline <last reviewed>..upstream/main`
4. Read the changes: `git diff <last reviewed>..upstream/main`
5. For each change, decide whether it applies to Indonesian writing or to the package files. Match patterns by name and meaning, not by number.
6. Edit `SKILL.md` and `references/`, then copy both into `skills/id-humanizer/`.
7. Run the checks in [AGENTS.md](AGENTS.md) and the cases in [tests/edits.md](tests/edits.md).
8. Update "Last upstream commit reviewed" above and add a note to [CHANGELOG.md](CHANGELOG.md).
