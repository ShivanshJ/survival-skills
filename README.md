# survival-skills

Reusable, language-agnostic engineering skills focused on developer UX,
readable code architecture, and disciplined software design. Packaged as a
plugin and open skills repo for **Claude Code**, **Antigravity (`agy`)**, and
**Codex**.

## Skills

| Skill | Purpose | File |
| :--- | :--- | :--- |
| **`code-ux`** | Readability and context from UX principles: Inverted Pyramid / Stepdown Rule, main vs. helper file layout, folder Information Architecture, domain-driven naming, and clear feedback. | [skills/code-ux/SKILL.md](skills/code-ux/SKILL.md) |
| **`code-design`** | Software design discipline: Pre/During-Code checklists, DRY Iron Laws (Rule of Three), Anti-Patterns, Code Smell Detection, Hollywood Principle (IoC), OOD pattern awareness, and KISS/YAGNI. | [skills/code-design/SKILL.md](skills/code-design/SKILL.md) |

Both skills work standalone or together.

## Installation

### Multi-Agent (Claude Code, Codex, Antigravity, Cursor) via `skills`
```bash
npx skills add ShivanshJ/survival-skills
```

### Claude Code Plugin
Inside Claude Code:
```text
/plugin marketplace add ShivanshJ/survival-skills
/plugin install survival-skills@survival-skills
```

Or via CLI:
```bash
claude plugin marketplace add ShivanshJ/survival-skills
claude plugin install survival-skills@survival-skills
```

### Antigravity (`agy`) Plugin
```bash
agy plugin install https://github.com/ShivanshJ/survival-skills
```

### Local Symlink (for editing & instant updates)
```bash
for dir in ~/.claude/skills ~/.codex/skills ~/.agents/skills ~/.gemini/config/skills; do
  mkdir -p "$dir"
  ln -sfn "$PWD/skills/code-ux" "$dir/code-ux"
  ln -sfn "$PWD/skills/code-design" "$dir/code-design"
done
```

## Structure & Future Language Overlays

```text
survival-skills/
├── .antigravity-plugin/
│   └── plugin.json
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── README.md
└── skills/
    ├── code-ux/
    │   └── SKILL.md
    └── code-design/
        └── SKILL.md
```

When adding language-specific conventions later, place them in
`skills/<skill>/references/<language>.md` and reference them from `SKILL.md` so
agents load them on demand via progressive disclosure.
