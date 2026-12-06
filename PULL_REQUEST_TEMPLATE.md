## The case
<!-- Answer why this change, why now, who for, before any detail. A sentence or two each. A PR without these goes back before review (tier-3 standards/git-workflow.md). -->

**Problem:** <!-- What is wrong or missing, with the evidence: issue, report, incident, who raised it. -->

**Why now:** <!-- Who is blocked, what breaks, what waiting costs. -->

**Context:** <!-- What exists already; what this builds on, changes or replaces. Links. -->

**Who it's for:** <!-- The people or agents it helps, and anyone it changes things for, customers included. -->

**Options:** <!-- The realistic choices, doing nothing among them, the one taken and why. -->

## Summary
<!-- What this PR does, in one or two sentences. -->

## Changes
<!-- Bullet list of what changed and why. -->
-

## Verification
<!-- How did you verify this works? "Done" claims route through minority-report. -->
- [ ] Tests run (output in PR or CI)
- [ ] Containers rebuilt + verified if Dockerised code changed (merges don't deploy)
- [ ] Release-notes / changelog updated if the repo keeps one

## Governance
- [ ] Branch follows convention (`<lane>/<short>` or `feat|fix|chore|docs/`)
- [ ] No secrets committed (vault per tier-3-atlas/standards/security.md, Service Secrets)
- [ ] No `Co-Authored-By`; no `--no-verify`

## Notes for reviewer
<!-- Anything the reviewer should know. -->
