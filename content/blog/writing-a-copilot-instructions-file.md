---
title: "Writing a copilot-instructions file that earns its place"
date: 2026-12-14
description: "What I put in a repo-level instructions file for GitHub Copilot and other coding agents, what I leave out, and a small example for a .NET and PowerShell repo."
tags: ["ai", "github-copilot", "dotnet", "powershell"]
draft: false
---

I like to automate anything I catch myself doing twice. For a while, starting an AI chat session was one of those things. I'd type the same few sentences at the top of almost every conversation: run the tests this way, the scripts have to work on Windows PowerShell 5.1, don't reformat the whole file. A repo-level instructions file lets me write that once and keep it in the repository, so every session starts with those sentences already read.

I used to teach, and I still think of this file as onboarding notes. When someone new joins, you tell them where things are, how to build and test, and what not to break. An AI coding agent arrives new every session, so I write the file the way I'd write those notes for a teammate.

## Which file goes where

GitHub Copilot supports [three kinds of repository instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions):

- `.github/copilot-instructions.md` applies to every request made in the context of the repository.
- `.github/instructions/NAME.instructions.md` applies only to files that match the `applyTo` glob in its front matter, for example `applyTo: "**/*.ps1"`. Optionally, `excludeAgent` keeps the file away from either the cloud agent or code review.
- `AGENTS.md` is an [open format](https://agents.md) that many coding agents read, not only Copilot. It can live in any folder. Copilot's cloud agent and CLI also accept `CLAUDE.md` or `GEMINI.md`.

Which of these files a tool reads depends on the client and feature, and it changes often. For Copilot CLI, I tested it and wrote up what I found in [TIL: Copilot CLI only reads your path-specific instructions when it needs them](/blog/til-copilot-cli-path-instructions/). The short version is that the repo-wide file and the `AGENTS.md` files were loaded in full, while path-specific files were only listed for the model to open before it edits a matching file. GitHub's [support table](https://docs.github.com/en/copilot/reference/custom-instructions-support) covers the other clients. The docs say to avoid conflicting instructions across files, so I give each fact one home.

My setup is one repo-wide file for things that are true everywhere, plus a short nested file in any project that does something differently.

## What I put in

I start with a short map of the repo, a few lines on what lives where. This matters most when the layout is odd. For example, a folder might hold a set of independent utilities, each with its own build. When two folders look alike, I say which one owns the real code.

The part that helps most is the exact build and test commands. I include how to run a single test, because otherwise the agent runs the whole suite or guesses a filter syntax.

Then come the constraints you can't see from the code: which PowerShell version a script must run on, the target framework and C# language version of an older project, or a global.json that pins the SDK.

I also list the behavior that has to stay the same. A cleanup that looks harmless can change what a tool does. For a file-processing tool that means encoding, line endings and the byte order mark, so I write those down as requirements.

Commit habits save me from rewriting commits: whole files only, no trailers, and a subject line that matches recent history.

Finally, I add one line telling the agent where to look next: the project README and any nested instruction file. I keep that line short, because the point is to send the agent to the right file, not to copy the file.

## What I leave out

- Anything the agent can read from the code. The [docs recommend](https://docs.github.com/en/copilot/concepts/prompting/response-customization) short, self-contained statements, and each extra line costs attention on every request.
- Requests about tone, such as "answer like a friendly colleague," or limits like "keep answers under 1000 characters." The docs list both as instructions that may not do what you want.
- Links to outside style guides the agent may not be able to open.
- Rules I haven't needed yet. I add a line the second time I correct the same mistake, not before.
- Anything private. The file is committed with the code, so it gets the same review as the code.

## An example

Here is a generic file for a repo with a few .NET tools and some PowerShell scripts. It follows the sections above:

```markdown
# Repository instructions

## Layout

- `src/<tool>/` holds one .NET tool per folder, each with its own solution.
- `scripts/` holds PowerShell scripts that ship to Windows servers.
- `tests/` mirrors `src/`. `samples/` has input files for manual runs and is not a test suite.

## Build and test

- Run .NET commands from the tool's folder so its `global.json` applies.
- Build: `dotnet build <solution> -c Release`. Test: `dotnet test <solution> -c Release`.
- One test: `dotnet test <project> --filter "FullyQualifiedName=<namespace>.<class>.<method>"`.
- Scripts must run on Windows PowerShell 5.1. Test them with `powershell.exe`, not `pwsh`.
  Pester 3.4: `Invoke-Pester -Script .\Suite.Tests.ps1 -EnableExit`.

## Constraints

- `src/legacy-importer` targets .NET Framework 4.8 and C# 7.3. Don't use newer language features there.
- Every other tool targets the SDK in the nearest `global.json`.

## Behavior to preserve

- The CSV exporter keeps the input encoding, BOM and line endings.
- Exit codes are part of the contract. 0 is success, 2 is bad input. Don't renumber them.

## Commits

- Stage whole files. If a file mixes unrelated changes, leave it out and say so.
- No commit trailers. Match the subject style of recent commits.

## Before you change anything

Read the README in the tool's folder, and any `AGENTS.md` or `.github/copilot-instructions.md` inside it.
Those rules add to this file.
```

That is under 40 lines. Once a file grows past a page or two, it is usually mixing in things that belong in a README or a path-specific file.

## Moving rules into path-specific files

When a rule only matters for one kind of file, I move it. The PowerShell 5.1 note, for example, can become `.github/instructions/powershell.instructions.md`:

```markdown
---
applyTo: "**/*.ps1,**/*.psm1"
---

- Target Windows PowerShell 5.1. No ternary operators and no `&&` or `||` between commands.
- Use approved verbs and `[CmdletBinding()]` on every function.
```

Now the C# work doesn't carry PowerShell rules in its context.

Since path-specific files load on demand, at least in the CLI, I put rules that must always be followed in `copilot-instructions.md`. I don't leave them only in a path file.

## Check that it works

On GitHub.com, Copilot Chat lists the repository instructions file among the references for a response when it used it. In VS Code, Chat: Open Customizations lists the instruction files it discovered, which confirms discovery but not that the agent followed them.

Then I ask something the file answers, such as how to run one test. If the answer is wrong, the instruction is probably too vague, so I rewrite it with the exact command.

GitHub's docs say that Copilot may not follow instructions the same way every time. The [TIL on Copilot CLI](/blog/til-copilot-cli-path-instructions/) shows the same thing in my own test, where a cheap model ignored my made-up test words even though they were in its context. Instructions are guidance, not a guarantee, so I still read the diff.

For pull request reviews, Copilot reads the instructions from the head branch, so you can test an edit to the file in the same pull request that makes it.

If you don't want to start from scratch, Copilot's cloud agent can [draft one for you](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions). I'd treat that as a starting point and delete anything the code already says.
