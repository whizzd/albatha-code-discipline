# AlBatha Code Discipline

An agent skill for writing, refactoring, debugging, and reviewing code with:

- **explicit assumptions** before implementation;
- **reuse-first simplicity** — existing code, standard library, native platform features, and installed dependencies before new code;
- **surgical changes** that touch only what the request requires;
- **verifiable goals** instead of vague “make it work” instructions;
- **safety preserved** — validation, security, accessibility, error handling, data-loss protection, and tests are never cut for brevity.

It synthesizes the reuse ladder associated with Ponytail and the Karpathy-inspired principles of thinking before coding, simplicity first, surgical changes, and goal-driven execution. The wording and workflow are an original adaptation for Muse.

## Repository contents

- `SKILL.md` — the main skill instructions.
- `skill.yaml` — Muse skill metadata.
- `references/review-checklist.md` — compact pre-edit, implementation, and pre-delivery checklist.
- `SOURCE_ATTRIBUTION.md` — upstream references and licence notes.

## Install for Muse

```bash
git clone https://github.com/whizzd/albatha-code-discipline.git \
  ~/workspace/custom-skills/albatha_code_discipline
```

Then ask Muse to use the `albatha_code_discipline` skill for a coding, refactoring, debugging, or code-review task.

## Use with other agents

Agents that support `SKILL.md` skills can load this repository directly or copy the folder into their skills directory. The core instructions are agent-neutral; `skill.yaml` is Muse metadata and may be ignored by other runtimes.

## Core rule

Write the smallest correct change that fully serves the request. Be economical about the solution, never about understanding, safety, or verification.

## Licence

MIT. See [`LICENSE`](LICENSE).

No third-party code, prompts, templates, or bundled assets are included. Upstream references are listed in [`SOURCE_ATTRIBUTION.md`](SOURCE_ATTRIBUTION.md).
