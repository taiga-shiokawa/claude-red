# claude-red (Claude Code plugin)

A Claude Code **plugin** that bundles the offensive-security skill library
[**SnailSploit/claude-red**](https://github.com/SnailSploit/claude-red) (79 `SKILL.md`
methodology files) into a single installable, removable unit.

> **Authorized use only.** These skills describe offensive-security methodology for
> **authorized penetration testing, bug bounty programs with written permission, CTF
> competitions, security research, and training**. Do not use them against systems you
> do not own or lack explicit written permission to test. See the upstream
> [SECURITY policy](https://github.com/SnailSploit/claude-red/blob/main/SECURITY.md).

This repo repackages the upstream project (unmodified skill content) into the plugin
layout, because the upstream `Skills/<category>/<name>/SKILL.md` nesting is too deep for
Claude Code's skill discovery (which scans one level under `skills/`). Attribution and
license: see [LICENSE](LICENSE) and [NOTICE](NOTICE).

---

## Install

In a Claude Code session:

```
/plugin marketplace add taiga-shiokawa/claude-red
/plugin install snailsploit-red@claude-red
```

- Install id is `<plugin>@<marketplace>` = **`snailsploit-red@claude-red`**.
- Skills become available in a **new session**, or after `/reload-plugins` in an open one.
- Skill commands are namespaced: `/snailsploit-red:<skill>` (e.g. `/snailsploit-red:offensive-sqli`). Auto-triggering by description also works.
- Check the context cost before enabling: `claude plugin details snailsploit-red` (79 skills' names + descriptions load every turn).

### Install from a local clone instead

```
/plugin marketplace add /path/to/claude-red
/plugin install snailsploit-red@claude-red
```

## Uninstall

```
/plugin uninstall snailsploit-red@claude-red
/plugin marketplace remove claude-red
```

---

## Layout

```
claude-red/                               # marketplace root
├── .claude-plugin/marketplace.json       # marketplace "claude-red"
├── LICENSE                               # upstream MIT (SnailSploit / Kai Aizen)
├── NOTICE                                # repackaging attribution
└── plugins/snailsploit-red/              # plugin "snailsploit-red"
    ├── .claude-plugin/plugin.json
    ├── skills/<name>/SKILL.md            # 79 skills (flattened)
    ├── LICENSE
    └── SOURCE.txt
```

The plugin is named `snailsploit-red` (not `claude-red`): Claude Code rejects plugin
names beginning with `claude-`, and the name also credits the upstream author.

## Updating from upstream

Review the upstream diff first, then re-copy each `Skills/.../SKILL.md` into
`plugins/snailsploit-red/skills/<name>/SKILL.md`. See `plugins/snailsploit-red/SOURCE.txt`
for the imported commit.

---

## 日本語

[SnailSploit/claude-red](https://github.com/SnailSploit/claude-red) の攻撃手法スキル集（79本）を
Claude Code のプラグインとしてまとめ、1つの着脱可能な単位にしたもの。**認可済みのペネトレーション
テスト・書面許可のあるバグバウンティ・CTF・セキュリティ研究・訓練**のためのデュアルユース教材です。
自分が所有しない、または明示的な書面許可のないシステムには使用しないでください。

- 導入: `/plugin marketplace add taiga-shiokawa/claude-red` → `/plugin install snailsploit-red@claude-red`
- 反映は新セッションか `/reload-plugins`。スキルは `/snailsploit-red:<名前>` で呼べ、自動トリガーも有効。
- 削除: `/plugin uninstall snailsploit-red@claude-red` → `/plugin marketplace remove claude-red`
- プラグイン名が `snailsploit-red` なのは、Claude Code が `claude-` 始まりのプラグイン名を弾くため（上流作者への帰属も兼ねる）。
- スキル内容は上流から未改変。ライセンス・帰属は [LICENSE](LICENSE) と [NOTICE](NOTICE) を参照。
