# 01: Upstream skills sync to mattpocock/skills@5bcbabac

- Status: in review
- Source: [mattpocock/skills@5bcbabac](https://github.com/mattpocock/skills/commit/5bcbabacf49c8158152a05ce361e0b5b846dd888)
- Files: `workflows/shared/skills/{code-review,implement,to-tickets,retro,tdd}/SKILL.md`

## Goal

Bring five local skill copies in `workflows/shared/skills/` up to mattpocock/skills at `5bcbabac`. All other skills stay as they are.

## Changes

- code-review ([upstream #1532](https://github.com/mattpocock/skills/pull/1532)): the review also covers uncommitted work and untracked files. The diff is `git diff --merge-base <fixed-point>` plus `git ls-files --others --exclude-standard`. Both sub-agent prompts get "Both diff commands".
- implement ([upstream #1478](https://github.com/mattpocock/skills/pull/1478)): commit first, then call code-review, then commit fixes on top. ([upstream #1548](https://github.com/mattpocock/skills/pull/1548)): "fetch it (and its spec, if any) from the issue tracker".
- to-tickets ([upstream #1505](https://github.com/mattpocock/skills/pull/1505)): `### Parent` becomes `### Parent (optional)`, the parent's title first, then its reference. Without a parent the section is left out.
- retro ([upstream #1547](https://github.com/mattpocock/skills/pull/1547)): step 1 becomes "Call the Skill tool with `writing-for-agents` for the style guide to steering files."
- tdd ([upstream #1580](https://github.com/mattpocock/skills/pull/1580)): new anti-pattern bullet "Mock drift" after "Tautological".

Each of the five files updates its local-copy note in the frontmatter to `@5bcbabac`. The local frontmatter style stays.

## Definition of Done

- [ ] The five skill bodies match upstream at `5bcbabac`, with the local heading shift kept.
- [ ] Local-copy notes of the five files say `@5bcbabac`.
- [ ] No other skill changed.
- [ ] `actionlint` and the local guards pass on the head SHA.
- [ ] Cursor review clean if present, 0 unresolved threads, PO GO.
