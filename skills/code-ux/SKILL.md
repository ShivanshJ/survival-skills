---
name: code-ux
description: >-
  Apply UX design and information architecture principles to code readability,
  top-down file layout, folder nesting, entrypoint vs. helper organization,
  domain-driven naming, and developer ergonomics. Use when creating new files
  or modules, structuring directories, writing or reviewing code for clarity,
  or refactoring hard-to-read code. Pairs with the `code-design` skill.
---

# Code UX & Readability Architecture

Code is an interface read far more often than it is written. Treat every file,
folder, function signature, and error message as a user experience for the next
developer (and future you).

Adapt every rule below to the standard idioms and conventions of the language
and framework in use.

---

## 1. First Principles

- **Clarity first:** Optimize for immediate comprehension over cleverness or
  performative complexity. If a reader has to trace three files to understand
  one straightforward action, the UX is broken.
- **Top-down storytelling:** A reader opening any file should understand *what*
  it does within the first screen, without scrolling past implementation trivia.
- **Pairs with `code-design`:** `code-ux` governs how code reads, flows, and is
  organized; `code-design` governs abstraction boundaries, DRY, smells, OOD
  patterns, and simplicity (KISS/YAGNI).

---

## 2. File Structure: Inverted Pyramid & Stepdown Rule

Combine the **Inverted Pyramid** (editorial UX) with **Fitts's Law** (put the
most-used, highest-value content within immediate reach):

1. **Top of the file:** Public API, primary exported types/contracts, main entry
   point, or top-level business flow. The reader sees the main story first.
2. **Middle of the file:** Mid-level orchestration steps called by the entry
   point, ordered in the sequence they are read/executed (the **Stepdown
   Rule**).
3. **Bottom of the file:** Low-level helpers — parsing, formatting, math, and
   mechanical utilities.

### Main (Imported) File vs. Helper Files

Within a module or feature folder, clearly separate the **front door** from the
**back room**:

| File Role | Purpose | How to Write It |
| :--- | :--- | :--- |
| **Main / Imported File** (e.g., `index`, `__init__`, `mod`, or primary domain file) | The public contract and high-level narrative of the folder | Keep it thin, scannable, and declarative. Expose the public API and primary flow at the top; delegate mechanics to focused helpers. |
| **Helper Files** | Cohesive, single-purpose supporting mechanics | Name them by domain responsibility (e.g., `parse_invoice`, `retry_policy`), never dumping grounds like `utils` or `helpers`. Keep them internal to the folder unless genuinely shared. |

---

## 3. Folder Organization & Information Architecture

Apply core Information Architecture principles to the directory tree:

- **Progressive Disclosure:** Reveal complexity in layers. The top-level tree
  should communicate the system's major domains at a glance; implementation
  details live inside those modules.
- **Co-location (Proximity):** Keep files that change together next to each
  other. Group by feature or domain capability rather than scattering one
  feature across distant technical folders.
- **Fitts's Law (Distance & Accessibility):** Keep active, frequently modified
  modules easy to reach near the top of the tree. Avoid burying core logic five
  or six subfolders deep.
- **Single Source of Truth (Normalization):** Give every shared constant,
  configuration value, schema, or domain type one canonical home and import it
  everywhere. Never duplicate configuration across files.

---

## 4. UX Behavioral Principles in Code

### Mental Model Alignment (Domain-Driven Naming)
Speak the real-world domain language rather than leaking internal storage or
database jargon.
- Prefer `ShoppingCart` over `SessionLineItemArray`.
- Name modules, functions, and variables after *what they mean in the domain*.

### Signifiers & Affordances
- **Microcopy as Naming:** Names are UI labels. A function's name should
  accurately advertise its action, cost, and side effects.
- **Strict Types as Guardrails:** Use the language's type system to make invalid
  states unrepresentable and guide callers before runtime.

### Consistency & Jakob's Law (Principle of Least Astonishment)
- **Follow language & framework idioms:** Match the standard conventions of the
  ecosystem. Never violate expectations — e.g., if `get*` implies a pure read,
  never hide a database write or mutation inside `getUser()`.
- **Predictable Patterns:** If one endpoint, handler, or component is structured
  a certain way, structure all sibling ones the same way.
- **Aesthetic-Usability Effect:** Dead code, commented-out blocks, and
  inconsistent formatting signal neglect and make developers hesitant to touch
  the file. Delete unused code and keep files tidy to build psychological safety.

### Visibility of System Status (Clear Feedback)
- **In folders:** Add a brief `README.md` (or module overview) at the top of
  complex folders explaining what lives inside, its boundaries, and where to
  start reading.
- **In code:** Write actionable error messages and logs that state *what*
  failed, *what* was expected, and *what* was received (e.g., `"Expected userAge
  to be a positive integer, received -5"` instead of `"Invalid input"`).
- **Comments:** Explain **why** a non-obvious decision or workaround exists —
  never restate **what** the code already says.

---

## 5. Quick UX Review Checklist

Before finishing a file or module, verify:
- [ ] **First screen:** Does the top of the file immediately show the public API
      or main flow?
- [ ] **Entrypoint vs. helpers:** Is the main imported file clean and high-level,
      with low-level mechanics pushed down or into domain-named helpers?
- [ ] **Folder depth & proximity:** Are related files co-located and easy to
      reach without deep nesting?
- [ ] **No surprises:** Do names match domain language and language idioms with
      no hidden side effects?
- [ ] **Tidy & legible:** Are dead code and commented-out blocks removed, and do
      errors clearly explain what went wrong and why?
