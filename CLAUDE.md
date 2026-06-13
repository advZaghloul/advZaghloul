# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

This is a **GitHub special profile repository**. Its name (`advZaghloul/advZaghloul`)
matches the owner's username, so the contents of `README.md` are rendered on the
owner's public GitHub profile page at `https://github.com/advZaghloul`.

There is **no application code, build system, dependencies, or test suite** here.
The repository's entire purpose is to present a personal/professional profile.
The owner describes themselves as a legal consultant interested in law and business.

## Repository structure

```
.
├── README.md    # The profile content shown on the GitHub profile page
└── CLAUDE.md    # This file — guidance for AI assistants
```

That is the complete repository. Do not assume hidden packages, frameworks,
or tooling exist — there are none.

## Working conventions

- **README.md is the deliverable.** Any meaningful change to this repo is a
  change to `README.md`. Edits there are immediately visible on the public
  GitHub profile once pushed, so treat content as public-facing.
- **Keep it Markdown.** GitHub renders standard GitHub-Flavored Markdown.
  Emoji shortcodes (e.g. `:wave:`) and inline HTML are supported. The HTML
  comment block at the bottom of `README.md` is GitHub's default template
  hint and can be kept or removed.
- **Proofread before pushing.** Because the content is profile-facing, fix
  spelling/grammar when editing (the current README has a few typos, e.g.
  "busniess"). Preserve the owner's voice and intent.
- **No code generation expected.** Requests will typically be about editing
  profile text, adding badges/links, or improving presentation — not building
  software. If a request implies adding an app, confirm the intent first.

## Development workflow

There is nothing to install, build, lint, or test. The workflow is:

1. Edit `README.md` (or other Markdown).
2. Preview the rendering mentally or via GitHub's preview if available.
3. Commit with a clear, descriptive message.
4. Push to the working branch.

### Git

- The default branch is `main`.
- Do not push directly to a branch you weren't asked to use. Use the branch
  assigned for the current task and push with `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.

## Notes for future updates

If this repository ever gains real source code (an app, scripts, configs),
update this file to document the actual structure, setup commands, build/test
workflows, and conventions — replacing the "profile repository" framing above.
