---
name: code-design
description: >-
  Enforce sound software design principles: DRY Iron Laws (Rule of Three),
  code smell detection and refactoring, Inversion of Control (Hollywood
  Principle), OOD design pattern awareness, and KISS/YAGNI discipline. Use when
  planning, writing, reviewing, or refactoring code. Pairs with the `code-ux`
  skill.
---

# Code Design: OOD, DRY & Simplicity

Write code that is easy to change, free of premature abstractions, and grounded
in real requirements. Adapt patterns and idioms to the language in use (for
example, prefer functions/closures over single-method classes where idiomatic).

Pairs with `code-ux` for file layout, folder organization, and readability UX.

---

## 1. Checklists

### Pre-Code Checklist
Before writing **any** code, answer:
1. What is the simplest solution?
2. Do I need this part of the code to be extensible? If yes, what patterns might
   apply? *(Do not force them.)*
3. Am I solving a real problem or a hypothetical one?

### During-Code Checklist
While coding, continuously ask:
1. Was this function or logic already written before?
2. Is there duplication I should extract? *(Apply the Rule of Three.)*

---

## 2. Iron Laws (DRY & Abstraction Discipline)

1. **NEVER** extract to a shared abstraction until you have at least **3
   concrete instances** of the same logic — premature extraction creates wrong
   abstractions that are harder to remove than the original duplication.
2. **ALWAYS** maintain a **single source of truth** for configuration values —
   the same constant or config value defined in two places will diverge and
   cause bugs.
3. **NEVER** apply DRY to coincidentally similar code that serves different
   purposes — coupling unrelated concepts through shared abstractions creates
   cascading change requirements.
4. **ALWAYS** prefer readability over DRY when the abstraction requires
   indirection that obscures what the code does — a small amount of duplication
   is often better than an obscure helper.
5. **NEVER** use copy-paste as a first resort for new similar functionality —
   always check whether an existing abstraction can be extended or parameterized
   first.

### Anti-Patterns

| Anti-Pattern | Why It Fails | Correct Approach |
| :--- | :--- | :--- |
| Extracting on the second occurrence (Rule of Two) | Two instances may be coincidentally similar; a wrong abstraction is worse than duplication | Wait for the third occurrence before extracting (Rule of Three) |
| Coupling unrelated concepts through shared helpers | Changes to one domain break the other; creates unexpected dependencies | Only extract when the shared logic genuinely represents the same domain concept |
| Over-abstracting to eliminate all apparent duplication | Creates indirection that requires reading 3 files to understand 1 operation | Prefer 3 readable duplicate lines over 1 inscrutable abstraction |
| Same constant defined in multiple configuration files | Values diverge silently; one-off changes cause hard-to-trace bugs | Single config module or environment variable; import everywhere |
| DRY applied aggressively to test code | Test setup that is too DRY becomes hard to read in isolation | Keep tests self-contained; some duplication in test setup is acceptable |

---

## 3. Code Smell Detection

Stop and refactor when you see:

| Smell | Solution |
| :--- | :--- |
| **Long Method** | Extract methods; compose method pattern |
| **Large Class / Module** | Extract class/module; enforce single responsibility |
| **Long Parameter List** | Introduce a parameter object / options struct |
| **Divergent Change** | Split into focused classes/modules by reason to change |
| **Shotgun Surgery** | Move related code together |
| **Feature Envy** | Move method to the class/module whose data it uses |
| **Data Clumps** | Extract a class/type for grouped data |
| **Primitive Obsession** | Wrap domain primitives in value objects / dedicated types |
| **Switch Statements** | Replace with polymorphism or dispatch tables where appropriate |
| **Parallel Inheritance** | Merge hierarchies |
| **Speculative Generality** | YAGNI — remove unused abstractions |

---

## 4. Architecture & Design Patterns Awareness

### Hollywood Principle — *"Don't call us, we'll call you"* (IoC)
Invert control where appropriate: let higher-level frameworks, orchestrators, or
callers invoke your components via interfaces, callbacks, hooks, or injected
dependencies instead of hard-coding tight downward calls to concrete
implementations.

### OOD Design Patterns (Options, Not Mandates)
Keep these in mind as a vocabulary of proven solutions:

- **Creational:** Singleton, Factory, Builder, Prototype
- **Structural:** Adapter, Bridge, Decorator, Composite, Proxy
- **Behavioral:** Strategy, Observer, Template Method, Command

> **Warning:** Do **not** force patterns. Let them emerge naturally while
> planning when a real extensibility or coupling problem calls for one.

---

## 5. KISS, YAGNI & Systems Thinking

Keep these principles front of mind on every change:

- **KISS (Keep It Simple, Stupid):** Choose the simplest, most direct design
  that solves the problem cleanly. Every layer of indirection must earn its
  existence.
- **YAGNI (You Aren't Gonna Need It):** Do not build abstractions, plugin
  systems, config flags, or generic hooks for hypothetical future requirements.
  Delete speculative generality.

### Remember
- *"A little bit of duplication is 10x better than the wrong abstraction."*
- *"Focus on WHAT needs to happen, not HOW it needs to happen."*
- *"Design principles become second nature through practice. Eventually, you
  won't think about SOLID — you'll just write SOLID code."*

**The journey:**
`Code-first → Best-practice-first → Pattern-first → Responsibility-first → Systems Thinking`

Your goal is **systems thinking** — where principles are internalized and you
focus on optimizing the entire development process.
