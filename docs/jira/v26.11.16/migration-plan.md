# engineering-standards migration plan v26.11.16

Standing: UNVERIFIED

## Identity
- Path: /Users/sac/engineering-standards
- Remote: https://github.com/seanchatmangpt/engineering-standards.git
- Branch: rfc/aloop-0005-autonomous-loop@f9e28f4 (tracks same-named origin branch, 0/0)
- Last commit: 2026-09-26 ("court(rfc-0005): standing court validates the requirements registry")
- Commits: 90; size 4 MB
- Languages/build: Markdown RFC corpus + scripts/, MANIFEST.json; no build system
- Nested repos: none

## Observed state
- Dirty: 3 -- M docs/engineering/README.md, M docs/engineering/rfc/0005-autonomous-loop-
  qualification.md, D docs/engineering/rfc/0005-v26.9.25-autonomic-closure-amendment.md
- Untracked: 1 -- docs/engineering/rfc/0006-v26.9.25-autonomic-closure-amendment.md
  (the RFC-0005 -> RFC-0006 renumber, in flight)
- Local main is behind origin/main by 63 (stale local main, not a loss)
- Unpushed branches: rfc/v26.9.25-autonomic-closure-amendment (b70ecb9),
  v26926/rfc-id-uniqueness-court (acce077) -- both without upstream
- Stash: 0; build dirs: none; submodules: none; no secrets observed

## What it is
The root "engineering constitution" for the Chatman ecosystem: canonical semantics and laws for
admission, work identity, manufacture, authority, evidence, replay, and standing; RFC corpus
with standing courts.

## Classification
ACTIVE (census agrees; it is the governing doc repo even though last commit is Sept).

## Migration risk
- Uncommitted RFC renumber (rename 0005 amendment -> 0006) plus README edit.
- 2 unpushed local branches holding the same renumber work in commit form.
- Rate: MEDIUM

## Recommended action
COMMIT-PUSH

1. `git add -A docs/engineering` and commit
   `"docs(rfc): renumber autonomic-closure amendment to RFC-0006 (pre-migration checkpoint)"`,
   then `git push origin rfc/aloop-0005-autonomous-loop`.
2. `git push -u origin rfc/v26.9.25-autonomic-closure-amendment v26926/rfc-id-uniqueness-court`.
   DECISION: these may duplicate step 1; Sean can delete after confirming on GitHub.
3. Bundle (tiny): `git bundle create /Volumes/ARCHIVE/engineering-standards.bundle --all`.
4. Clone fresh on the new machine; no cleanup needed (4 MB).

## First commands on the new machine
- `git clone https://github.com/seanchatmangpt/engineering-standards.git`
- `ls scripts/ && cat MANIFEST.json | head` then run whatever court script scripts/ exposes
  (stated, not run)

## See Also
- No previous docs/jira dir.
- /Users/sac/docs/jira/v26.11.16/README.md (master index)
