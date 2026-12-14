---
title: "TIL: Copilot CLI only reads your path-specific instructions when it needs them"
date: 2026-12-14
description: "In Copilot CLI, path-specific instruction files are not loaded up front. The model gets a list of them and opens one before it edits a matching file."
tags: ["til", "ai", "github-copilot"]
draft: false
---

I wanted to know which instruction files Copilot CLI actually reads, so I tested it with Copilot CLI 1.0.126. I made a throwaway repo and put a different made-up word in each file: `.github/copilot-instructions.md`, a root `AGENTS.md`, a nested `src/AGENTS.md`, `CLAUDE.md`, and two `.github/instructions/*.instructions.md` files with `applyTo` patterns.

`copilot instruction list` found all of them, including both `AGENTS.md` files when I ran it from `src/`. It costs nothing to run, so it's an easy way to see which files the CLI picks up.

Then I looked at the session log of a real prompt. The full text of `copilot-instructions.md`, the root `AGENTS.md`, `src/AGENTS.md` and `CLAUDE.md` was in the system prompt. The CLI combines the root and nested `AGENTS.md` files instead of using only the nearest one.

The `*.instructions.md` files were not in the prompt. The model got a table of patterns and file paths, and was told to open the matching file before modifying or creating code. So a path-specific rule is read on demand, mainly when the agent edits a matching file. For a plain question, it may never be read.

For example, say my PowerShell rules live in `.github/instructions/powershell.instructions.md`:

```markdown
---
applyTo: "**/*.ps1,**/*.psm1"
---

- Target Windows PowerShell 5.1. No ternary operators and no `&&` or `||` between commands.
```

If I ask the CLI a question about a `.ps1` file without editing it, those rules may not be loaded.

The practical takeaway is to put rules that must always be followed in `.github/copilot-instructions.md`, and keep path-specific files for rules that only matter while editing those files.

One more thing: a cheap model ignored my made-up words in its answer even though they were in its context. Instructions are guidance, not a guarantee.

Source: [Adding custom instructions for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions).
