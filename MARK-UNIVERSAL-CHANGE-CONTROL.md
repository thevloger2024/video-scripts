# MARK Universal Change-Control Rules — MARK 36

## Project identity
- Project: MARK 36 — Video Scripts.
- GitHub: thevloger2024/video-scripts.
- GitLab is intended as a separate remote for the same MARK 36 project.
- MARK 36 must remain independent from MARK 35 / Video4AI and every other MARK project.

## Mandatory change process
1. Inspect branch, status, repository tree and relevant docs before editing.
2. Read project plan, safety rules and affected department instructions.
3. Write a concise plan before a multi-file change.
4. Keep unrelated changes out of the patch.
5. Preserve every existing workflow unless explicitly approved.
6. Never delete, rename or rewrite user content without a documented reason and recovery path.
7. Record decisions in docs/12_DECISION_LOG.md and file changes in docs/13_CHANGELOG.md.
8. Update requirements, acceptance criteria and roadmap when scope changes.
9. Run relevant checks: Markdown links, directory/filename structure, template completeness and factual/source review.
10. Report exact commit/PR/branch references and honest test results.

## Boundaries
- No other MARK project's code or files may be absorbed.
- No credentials or secrets belong in Git history.
- Do not add external API integrations, paid services or automation without explicit request and security review.
- Do not activate CI or deployment processes merely for documentation changes.
- Prefer reversible, reviewable changes.

## Collaboration
Use one coherent change set for related documentation. Avoid unnecessary branches, commits and PRs. If review is required, group related work into one PR and do not merge it without authorization.

## Git remote parity
GitHub and GitLab should carry the same project history/files once the GitLab project exists and access is available. Never force-push or overwrite divergent remote work. Compare histories and reconcile safely first.
