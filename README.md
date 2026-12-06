# Claude Engineering Framework

A reusable `CLAUDE.md`, rule set, and skill set that makes Claude Code work like a principal engineer, security reviewer, and QA engineer at once: investigate before changing, protect working code, think about failure first, and never claim success without verification.

It is organized around the four AI fluency competencies (Delegation, Description, Discernment, Diligence) and an **Explore → Plan → Implement → Verify** workflow.

No prompt can guarantee bug-free code. The aim is to reduce mistakes, catch them early, prevent regressions, and never present unverified work as complete. Instructions work best alongside real enforcement: tests, type checkers, linters, CI, and human review.

## What's inside

```text
CLAUDE.md                         Core operating rules, loaded every session
.claude/
  rules/
    security.md                   Always loaded
    testing.md                    Always loaded
    frontend.md                   Loaded when Claude touches UI files (tsx, jsx, vue, css, html…)
    backend.md                    Loaded when Claude touches server code
    database.md                   Loaded when Claude touches SQL, migrations, schema, models
  skills/
    critical-review/SKILL.md      Independent production-grade review of a diff
    debugging/SKILL.md            Reproduce → root cause → minimal fix → regression test
    test-engineering/SKILL.md     Behavior-first test design using the project's framework
    security-audit/SKILL.md       Attack surface, authz, injection, exposure, secrets
```

- **`CLAUDE.md`** holds the durable principles: the four pillars, non-negotiable rules, the eight-phase workflow, edge-case thinking, honesty rules, and the definition of done. It ends with an empty **Project notes** section for project-specific facts and lessons learned.
- **Rules** hold domain standards. Files with a `paths:` frontmatter list load only when Claude reads or edits a matching file, which keeps context small. Rules without `paths:` load at startup.
- **Skills** are workflows Claude loads when the task calls for them, or that you run directly as `/critical-review`, `/debugging`, `/test-engineering`, `/security-audit`.

## Use it in a project

From the root of your project:

```bash
git clone https://github.com/Iamthemax/claude-engineering-framework.git /tmp/cef
```

```bash
cp -n /tmp/cef/CLAUDE.md . && mkdir -p .claude && cp -Rn /tmp/cef/.claude/rules /tmp/cef/.claude/skills .claude/
```

`-n` keeps any file you already have. If your project already has a `CLAUDE.md`, merge the sections you want by hand.

Then:

1. Fill in **Project notes** at the bottom of `CLAUDE.md`: build, test, and lint commands, environments, deploy rules, known traps.
2. Adjust the `paths:` globs in `frontend.md`, `backend.md`, and `database.md` to your layout. Patterns are relative to the project root; brace globs such as `**/*.{ts,tsx}` are supported. Delete rules that do not apply to your stack.
3. Commit the files so the whole team gets the same behavior.

## Use it for every project

To apply the core rules everywhere on your machine, copy `CLAUDE.md` to `~/.claude/CLAUDE.md`, and the rules and skills to `~/.claude/rules/` and `~/.claude/skills/`. Project files still load on top of these.

## Design choices

- **Core file stays focused.** Security, testing, frontend, backend, and database detail moved into scoped rules, following Anthropic's guidance to keep always-loaded instructions short and relevant.
- **Scale process to risk.** The workflow applies to every meaningful change, but a one-line fix does not need a written plan. High-risk or ambiguous changes need a plan and approval first.
- **`critical-review`, not `code-review`.** Claude Code ships a built-in `/code-review` command; a different name avoids a collision.
- **No hooks or CI included.** Commands differ by stack. Add your own hooks (for example, run the linter after edits) and CI checks to enforce what these instructions describe.

## Quick prompts

| Situation | Say |
| --- | --- |
| New feature | "Investigate the architecture and dependencies, then plan before implementing." |
| Bug | "Reproduce it, find the root cause, and add a regression test." |
| Changing existing code | "Preserve existing behavior and check every consumer of what you change." |
| Large change | "Use an independent reviewer and verify the modules integrate." |
| Before finishing | "Run /critical-review and every relevant check, then report what passed and what didn't." |

## References

- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- [Claude Code memory and `.claude/rules/`](https://code.claude.com/docs/en/memory)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Steering Claude Code: skills, hooks, rules, subagents and more](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more)
- [Using CLAUDE.md files](https://claude.com/resources/articles/using-claude-md-files)
- [AI Fluency Framework (4D), PDF](https://www-cdn.anthropic.com/b383cf6baddbfc72fdf8b0ed533a518e2872d531.pdf)
