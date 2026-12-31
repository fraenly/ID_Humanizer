# id-humanizer

An agent skill that fixes Indonesian text that sounds AI-written. The content stays the same: facts, numbers, negation, certainty, code and technical names are preserved.

[Bahasa Indonesia](README.md)

```bash
npx skills add fraenly/id-humanizer
```

## What you get

- Cuts stock openers, staged contrasts, forced triads, inflated words, nominalisations and chatbot leftovers.
- Fits the tone to the place: email, report, documentation, chat, release note or social media.
- Leaves sentences that already work alone.
- Follows your voice when you give it a writing sample.
- Has an IT-work mode: technical terms stay in English, and API, menu and table names stay as they are.

## How to ask

Once installed, ask in plain words and paste your text. The requests below are in Indonesian because the text you edit is Indonesian.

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

Levels run from 0 (barely touched) to 4 (deep rewrite). Tones are professional, semi-formal, casual and social.

## Examples

| Before | After |
|---|---|
| Perlu diketahui bahwa toko tutup pada hari Jumat. Semoga membantu! | Toko tutup pada hari Jumat. |
| Kami telah melakukan pengecekan terhadap data pesanan. | Kami sudah mengecek data pesanan. |
| Perlu dicatat bahwa penyebabnya mungkin antrean email, namun demikian hal tersebut belum dapat kami pastikan. | Penyebabnya mungkin antrean email, tetapi belum bisa kami pastikan. |

The first row drops a stock opener and a chatbot sign-off. The second replaces a nominalisation with a verb. The third keeps both the doubt ("mungkin") and the negation ("belum").

Text that already reads naturally stays unchanged:

> Mohon dicek kembali dan diinformasikan jika masih ada kendala.

## IT-work mode

For IT email, release notes, technical documents, testing reports and developer chat, the skill applies its default style:

- Words such as `response`, `testing`, `follow-up` and `summary` stay in English.
- Release notes are written in English, one line per item.
- API specification tables stay in English.
- Forms such as "direlease" are a style preference, not standard Indonesian spelling.

Your own word choice, or the document's, always wins. Articles, essays, school work and personal messages keep their vocabulary.

## Install

Every command below installs the same skill.

### Claude Code

```text
/plugin marketplace add fraenly/id-humanizer
/plugin install id-humanizer@id-humanizer
```

The plugin needs Claude Code 2.1.142 or newer. On older versions, run `npx skills add fraenly/id-humanizer --global --agent claude-code`.

### Codex

```bash
npx skills add fraenly/id-humanizer --global --agent codex
```

Or use the Codex plugin marketplace:

```bash
codex plugin marketplace add fraenly/id-humanizer
codex plugin add id-humanizer@id-humanizer
```

### Cursor

```bash
npx skills add fraenly/id-humanizer --global --agent cursor
```

### GitHub CLI

```bash
gh skill preview fraenly/id-humanizer id-humanizer
gh skill install fraenly/id-humanizer id-humanizer
```

Add `--scope user` to install across projects.

### pi

```bash
pi install git:github.com/fraenly/id-humanizer
```

Add `-l` for the current project only. Run `pi update --extensions` for updates.

### Claude.ai and Claude Desktop

[Download the ZIP](https://github.com/fraenly/id-humanizer/archive/refs/heads/main.zip) and upload it as a skill in Settings.

### Other agents

```bash
npx skills add fraenly/id-humanizer --global --agent '*'
```

This installs the skill for every agent the Skills CLI supports. Without `--global`, it installs in the current project. You can also copy the whole [`skills/id-humanizer/`](skills/id-humanizer/) folder, including `references/`, into your agent's skill folder. From the ZIP, copy the root `SKILL.md` and `references/`.

Without a terminal, paste [SKILL.md](SKILL.md) into a chat and put your draft under it. That covers basic edits only, because the reference files are not read.

## What is inside

| File | Content |
|---|---|
| [SKILL.md](SKILL.md) | Principles, limits, levels, tones and 43 patterns |
| [references/patterns.md](references/patterns.md) | Explanation and examples for each pattern |
| [references/register.md](references/register.md) | Style by text type and rules for technical text |
| [references/work-modes.md](references/work-modes.md) | IT-work and personal modes, email patterns, vocabulary |

The skill files are written in Indonesian.

## Relation to humanizer

This project is a fork of [blader/humanizer](https://github.com/blader/humanizer), a skill for English text. The framework and pattern structure follow it. The examples, word lists and Indonesian patterns were written for Indonesian. Use humanizer for English text. [UPSTREAM.md](UPSTREAM.md) describes how upstream changes are ported.

## Limits

The skill edits for human readers. It does not promise to pass AI detectors, and that is not its goal. Check the result before you send it, especially numbers, names and any legal or safety wording.

## Version history and license

[Changelog](CHANGELOG.md) · [MIT license](LICENSE)
