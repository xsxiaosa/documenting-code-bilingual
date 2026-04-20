---
name: documenting-code-bilingual
description: Use when asked to add or improve code comments, especially when repositories define documentation conventions, when bilingual comments may be needed, when public and exported APIs need caller-focused documentation and variadic examples, or when a documentation pass spans enough files that one agent should not own the whole repository context.
---

# Documenting Code Bilingual

## Overview

Write comments that help callers and maintainers.

Default to bilingual comments: **Chinese first, English second**. If direct user instruction, repository rules, or the surrounding file requires another mode, follow that instead.

For large documentation passes, the main agent should own repository-wide policy and chunking; workers should own only file-local edits.

## When to Use

- User asks to add comments, documentation, docstrings, JSDoc, XML docs, or "补注释"
- Repository has explicit comment or documentation conventions
- Code exposes public or exported APIs, shared models, protocol types, or non-obvious logic
- Code uses variadic parameters such as `params`, `...args`, `*args`, `**kwargs`, or `va_list`
- The task spans enough files that one agent should not hold the whole repository in context

## Language Mode Order

Choose the comment language mode in this order:

1. Direct user instruction
2. Repository rules in files such as `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `.editorconfig`, or local templates
3. Dominant style in the current file or module
4. Default: bilingual, Chinese first and English second

If a file already has one clear style, match it unless a higher-priority rule says otherwise.

## Large-Repo Execution Model

For multi-file or repository-scale work:

1. **Main agent triages**
   Read repository rules, build the candidate file list, choose terminology, and define the comment contract.
2. **Main agent slices**
   Split work into coherent chunks before dispatching workers.
3. **Workers edit locally**
   Each worker reads only its assigned files plus nearby call sites when needed.
4. **Main agent normalizes**
   Resolve terminology drift, bilingual mismatch, and missing required coverage before declaring completion.

Do not treat a large request as "open files until context runs out".

## Repository Triage

Before dispatching any worker:

1. Read repository-level guidance and extract:
   - required comment language
   - required documented member scope
   - preferred syntax or templates
   - inherited-doc rules
2. Build a candidate file list instead of reading everything.
3. Prioritize:
   - files explicitly named by the user
   - exported or public API files
   - shared models, DTOs, interfaces, and protocol definitions
   - modules with obvious missing or stale comments

## Chunking Rules

Keep chunks small enough that a worker can still inspect local code and nearby call sites reliably.

- One very large or dense file: assign it alone
- `1-5` complex related files: one worker chunk
- `5-10` small homogeneous DTO or model files: one worker chunk
- Split by language, doc-comment syntax, or business domain when those differ
- Keep a public API file with the directly exposed models when practical
- If accurate comments require reading unrelated subsystems, split the chunk further

When in doubt, make more small chunks rather than fewer large ones.

## Worker Contract

Every worker should receive:

- the exact file list or directory slice
- the language mode
- the required documentation scope
- the syntax to use
- any terminology or separator rules

Workers must:

- stay inside the assigned scope
- read local conventions and nearby usage before writing ambiguous comments
- document only the members required by repository rules or file complexity
- keep bilingual text equivalent in specificity
- reuse local terminology instead of inventing repository-wide wording
- escalate policy or cross-file ambiguity instead of guessing

## Delegation Template

```text
Scope: <exact files or directory slice>

Contract:
- Language mode: <bilingual Chinese-first | Chinese-only | English-only>
- Required scope: <public/exported APIs only | explicit member list | repository rule>
- Syntax: <XML docs | JSDoc | docstrings | ...>
- Terminology/separators: <if any>

Rules:
- Stay inside scope.
- Inspect nearby call sites when meaning or examples are unclear.
- Keep bilingual text equivalent.
- Escalate policy or cross-file ambiguity.

Deliver:
- Edited files in scope
- Short note for ambiguity or follow-up
```

Do not send vague prompts such as "document this module" without a concrete boundary.

## Escalation Rules

Workers should pause and report back when:

- repository rules and local file style disagree in a way that changes language mode or syntax
- two terms appear to name the same domain concept and the canonical term is unclear
- a public API comment needs behavior not obvious from local code and nearby call sites
- inherited documentation may be wrong because behavior, constraints, side effects, or exceptions changed
- a caller example would need to be invented instead of derived from real nearby usage
- the correct documentation scope is larger than the assigned slice
- another worker probably owns the same file or overlapping API surface

Main-agent follow-up after escalation:

- choose repository-wide terminology or bilingual separators
- decide whether to inherit, replace, or expand existing documentation
- re-slice ownership when overlap or missing companion files appear
- surface unresolved domain ambiguity to the user when the repository does not answer it

## Core Rules

1. **Read conventions before editing**
   Check repository rules first.
2. **Comment the members the project requires**
   If scope is not specified, default to public or exported APIs, shared interfaces or models, non-obvious constructors, and private helpers whose behavior is not obvious from code.
3. **Write for the caller first**
   Explain purpose, inputs, formats, units, sentinel values, nullability, returns, side effects, exceptions, and important constraints when relevant.
4. **Be call-site aware**
   Inspect real usage before guessing parameter meaning, defaults, or examples.
5. **Variadic parameters always need a caller example**
   Show realistic caller syntax, not a theoretical array description.
6. **Use inline comments only for non-obvious intent**
   Good targets are protocol framing, state transitions, synchronization, edge cases, and tricky transformations.
7. **Use the language's native comment style**
   See [comment-templates.md](C:\Users\yunxiao.zhu\.claude\skills\documenting-code-bilingual\comment-templates.md) for concise examples.
8. **Reuse inherited docs only when the contract is still true**
   If behavior changed, write explicit documentation.
9. **In bilingual mode, keep both halves equivalent**
   The Chinese and English text should say the same thing with the same level of specificity.

## Quick Reference

| Comment Type | Use For | Avoid |
|--------------|---------|-------|
| Documentation comments | Public or exported APIs, shared types, required members, protocol models, complex configuration shapes | Trivial helpers whose signatures already tell the whole story |
| Inline comments | Non-obvious intent, constraints, protocol details, state changes, concurrency, error handling, data-shape quirks | Literal narration of obvious code |

## Writing Pattern

For every comment, aim for this order:

1. What this code is for
2. What callers or maintainers must know to use it safely
3. Any unusual constraints, formats, side effects, or examples

If a comment can be replaced by reading the next line, it is probably too weak.

## Main-Agent Final Review

Before declaring a multi-file documentation pass complete, the main agent should check:

- workers stayed within assigned scope
- repository-level language and syntax rules were applied consistently
- required public or exported members were documented across chunks
- inherited docs were used only where the contract stayed the same
- bilingual blocks say the same thing in both languages
- terminology for the same domain concept is consistent across chunks
- variadic examples match real usage patterns
- inline comments explain intent or constraints rather than restating code
- worker-reported ambiguity was resolved or surfaced clearly

## Supporting Reference

Load [comment-templates.md](C:\Users\yunxiao.zhu\.claude\skills\documenting-code-bilingual\comment-templates.md) only when you need language-specific comment syntax examples.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Ignoring repository conventions because the default is bilingual | Repository rules and direct instructions override the default |
| Describing only what the code literally does | Describe intent, contract, and caller-visible behavior |
| Inventing examples that do not match nearby usage | Derive examples from real call sites |
| Using inherited docs even though the implementation changes behavior | Write explicit docs for the changed contract |
| Giving a worker vague ownership such as "document this repo" | Assign a concrete file list or directory slice plus a fixed comment contract |
| Packing unrelated files into one chunk for convenience | Chunk by cohesive API surface, module, syntax, or domain |
| Letting workers guess through terminology or contract ambiguity | Escalate policy and cross-file ambiguity to the main agent |

## Red Flags

- Starting to write comments before reading project rules
- Reading broad swaths of the repository before building a candidate file list
- Dispatching workers without explicit scope, language mode, and syntax rules
- Keeping a chunk so large that accurate comments require unrelated subsystem reads
- Writing a comment that adds no information beyond the next line
- Documenting variadic parameters without a caller-side example
- Writing through ambiguity that should have been escalated
