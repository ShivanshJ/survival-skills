# survival-skills

Reusable, language-agnostic engineering skills focused on developer UX,
readable code architecture, and disciplined software design.

## Skills

| Skill | Purpose | File |
| :--- | :--- | :--- |
| **`code-ux`** | Readability and context from UX principles: Inverted Pyramid / Stepdown Rule, main vs. helper file layout, folder Information Architecture, domain-driven naming, and clear feedback. | [skills/code-ux/SKILL.md](skills/code-ux/SKILL.md) |
| **`code-design`** | Software design discipline: Pre/During-Code checklists, DRY Iron Laws (Rule of Three), Anti-Patterns, Code Smell Detection, Hollywood Principle (IoC), OOD pattern awareness, and KISS/YAGNI. | [skills/code-design/SKILL.md](skills/code-design/SKILL.md) |

Both skills work standalone or together.

## Structure & Future Language Overlays

```text
survival-skills/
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
