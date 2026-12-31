<div align="center">

# id-humanizer

**Edit AI-sounding Indonesian text without changing what it says.**

An Indonesian editing skill for Claude Code, Codex, Cursor and other AI agents.

[![Release](https://img.shields.io/github/v/release/fraenly/id-humanizer)](https://github.com/fraenly/id-humanizer/releases)
[![Check package](https://github.com/fraenly/id-humanizer/actions/workflows/validate.yml/badge.svg)](https://github.com/fraenly/id-humanizer/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Bahasa Indonesia](README.md) · **English**

[Quick start](#quick-start) · [Examples](#examples) · [How to ask](#how-to-ask) · [Install](#install) · [Limits](#limits)

</div>

## Quick start

```bash
npx skills add fraenly/id-humanizer
```

Then tell your agent `Hilangkan bau AI di teks ini:` (remove the AI feel from this text) and paste your text.

**Before**

> Dalam era digital yang berkembang pesat ini, penting untuk diingat bahwa toko online kami bukan sekadar tempat berbelanja, melainkan solusi komprehensif bagi kebutuhan Anda. Kami telah melakukan peningkatan pada fitur pencarian sehingga dapat memberikan pengalaman yang lebih cepat, lebih mudah, dan lebih efisien. Namun demikian, fitur pembayaran cicilan belum tersedia. Semoga informasi ini membantu!

**After**

> Kami sudah meningkatkan fitur pencarian di toko online kami agar pencarian lebih cepat, mudah, dan efisien. Namun, pembayaran cicilan belum tersedia.

The stock opener, the "not just X" contrast, the nominalisation and the chatbot sign-off are gone. The fact that instalments are **not yet** available stays.

## Examples

| Before | After | What was fixed |
|---|---|---|
| Perlu diketahui bahwa toko tutup pada hari Jumat. Semoga membantu! | Toko tutup pada hari Jumat. | Stock opener and chatbot sign-off |
| Kami telah melakukan pengecekan terhadap data pesanan. | Kami sudah mengecek data pesanan. | Nominalisation |
| Perlu dicatat bahwa penyebabnya mungkin antrean email, namun demikian hal tersebut belum dapat kami pastikan. | Penyebabnya mungkin antrean email, tetapi belum bisa kami pastikan. | Padding. The doubt ("mungkin") and the negation ("belum") stay |

Text that already reads naturally stays unchanged:

> Mohon dicek kembali dan diinformasikan jika masih ada kendala.

## Why id-humanizer

- **Content is preserved.** Facts, numbers, negation, certainty, code and technical names are not changed.
- **Fits the place.** Email, report, documentation, chat, release note and social media each get their own style.
- **No needless edits.** Sentences that already work are left alone.
- **Follows your voice** when you give it a writing sample.
- **Knows IT work.** Technical terms stay in English, and API, menu and table names stay as they are.

## What it catches

43 patterns in nine groups. Each one is explained with examples in [references/patterns.md](references/patterns.md).

| Group | Patterns | For example |
|---|---|---|
| A. Staging | 1–5 | "Not X, but Y", one-line closers |
| B. Rhythm by rule | 6–10 | Forced triads, dashes everywhere |
| C. Inflation | 11–18 | Overused words, sales language, nominalisation |
| D. Formatting by rule | 19–21 | Decorative bold and headings |
| E. Chat and draft leftovers | 22–25 | "Semoga membantu!" |
| F. Register and spelling | 26–27 | Stiff translation, language mixing |
| G. Wrong reader | 28 | Re-explaining what the reader knows |
| H. Stock phrases | 29 | "Di era digital yang berkembang pesat ini" |
| I. Further patterns | 30–43 | Repetition, chains of "yang", information flow |

## How to ask

You do not need to memorise commands. Ask in plain words and paste your text.

| What you want | Example request |
|---|---|
| Only the rewrite | `Hilangkan bau AI di teks ini: ...` (remove the AI feel) |
| Smallest possible change | `Rapikan kalimat ini: ...` (tidy this sentence) |
| Work email | `Profesional tapi to the point: ...` |
| Casual tone | `Bikin lebih natural, jangan terlalu formal: ...` |
| Pick level and tone | `Humanize teks ini, level 2, tone semi-formal: ...` |
| Reasons for the edits | `Perbaiki bahasanya dan sebutkan pola yang kamu ubah: ...` |
| Edit a file | `Perbaiki prosa di docs/panduan.md.` |
| Match your style | `Tulis ulang seperti gaya contoh ini: [sample]. Draf: [text]` |

### Levels and tones

| Level | Change | Good for |
|---|---|---|
| 0 | Almost none | Text that already works |
| 1 | Filler, grammar, repetition | Formal email, documentation, release notes |
| 2 (default) | Sentence structure, rhythm, word choice | Articles, business writing |
| 3 | Paragraph flow and phrasing | Social media, personal stories |
| 4 | Deep rewrite, same meaning | Long text that sounds strongly AI-written |

Tones are professional, semi-formal, casual and social.

### IT-work mode

For IT email, release notes, technical documents, testing reports and developer chat:

- Words such as `response`, `testing`, `follow-up` and `summary` stay in English.
- Release notes are written in English, one line per item.
- API specification tables stay in English.
- Forms such as "direlease" are a style preference, not standard Indonesian spelling.

Your own word choice, or the document's, always wins. Articles, essays, school work and personal messages keep their vocabulary.

## Install

| Agent or tool | Command |
|---|---|
| Every agent the Skills CLI supports | `npx skills add fraenly/id-humanizer --global --agent '*'` |
| Claude Code | `npx skills add fraenly/id-humanizer --global --agent claude-code` |
| Codex | `npx skills add fraenly/id-humanizer --global --agent codex` |
| Cursor | `npx skills add fraenly/id-humanizer --global --agent cursor` |
| GitHub CLI | `gh skill install fraenly/id-humanizer id-humanizer` |

Without `--global`, the skill is installed in the current project.

<details>
<summary><b>Plugin marketplace (Claude Code and Codex)</b></summary>

Claude Code 2.1.142 or newer:

```text
/plugin marketplace add fraenly/id-humanizer
/plugin install id-humanizer@id-humanizer
```

Codex:

```bash
codex plugin marketplace add fraenly/id-humanizer
codex plugin add id-humanizer@id-humanizer
```

</details>

<details>
<summary><b>GitHub CLI and pi</b></summary>

```bash
gh skill preview fraenly/id-humanizer id-humanizer
gh skill install fraenly/id-humanizer id-humanizer --scope user
```

```bash
pi install git:github.com/fraenly/id-humanizer
```

For pi, add `-l` for the current project only, and run `pi update --extensions` for updates.

</details>

<details>
<summary><b>Claude.ai, Claude Desktop, or no terminal</b></summary>

[Download the ZIP](https://github.com/fraenly/id-humanizer/archive/refs/heads/main.zip) and upload it as a skill in Settings.

Without installing, paste [SKILL.md](SKILL.md) into a chat and put your draft under it. That covers basic edits only, because the reference files are not read.

</details>

<details>
<summary><b>Manual copy</b></summary>

Copy the whole [`skills/id-humanizer/`](skills/id-humanizer/) folder, including `references/`, into your agent's skill folder. From the ZIP, copy the root `SKILL.md` and `references/`.

</details>

## What is inside

| File | Content |
|---|---|
| [SKILL.md](SKILL.md) | Principles, limits, levels, tones and 43 patterns |
| [references/patterns.md](references/patterns.md) | Explanation and examples for each pattern |
| [references/register.md](references/register.md) | Style by text type and rules for technical text |
| [references/work-modes.md](references/work-modes.md) | IT-work and personal modes, email patterns, vocabulary |

The skill files are written in Indonesian. Before it returns a result, the skill checks that meaning, numbers, names, negation and certainty have not changed.

## Limits

The skill edits for human readers. It does not promise to pass AI detectors, and that is not its goal. Check the result before you send it, especially numbers, names and any legal or safety wording.

## Contributing

Found a missed pattern, or an edit that changed the meaning? Open an [issue](https://github.com/fraenly/id-humanizer/issues/new/choose) with the text. Leave out personal or confidential data. [AGENTS.md](AGENTS.md) holds the rules for changing the skill.

## Origin and license

A fork of [blader/humanizer](https://github.com/blader/humanizer), a skill for English text. The framework and pattern structure follow it. The examples, word lists and Indonesian patterns were written for Indonesian. Use humanizer for English text. [UPSTREAM.md](UPSTREAM.md) describes how upstream changes are ported.

[Changelog](CHANGELOG.md) · [MIT license](LICENSE)
