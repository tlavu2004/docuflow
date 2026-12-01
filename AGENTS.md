# DocuFlow repository instructions

Use these agreements in every chat working on this repository. Read the relevant parts of the [blueprint](docs/blueprint/docuflow-blueprint.md) for product and architecture decisions. Use the [feature checklist](docs/feature-checklist.md) to track verified functionality.

## Jira and branches

- Track work in the **DocuFlow** Jira project (`DFL`). Use the key assigned to the actual work item. Jira numbers are independent of Git commits and roadmap milestones.
- Start a short-lived branch from `main` for one reviewable change. Name it `<type>/<JIRA-KEY>-<short-description>`. Use the uppercase issue key and a lowercase, hyphenated English description.
- Use `feature/` for features, `docs/` for documentation, `fix/` for bug fixes, and the corresponding prefix for other types, such as `test/` or `refactor/`. Examples include `feature/DFL-123-invoice-upload` (illustrative) and `docs/DFL-5-blueprint-checklist`.

## Commits and pull requests

- The repository's first commit is the sole naming exception. Start its subject with `[DFL-0]`, then a space and a capitalized English summary. Its subject is `[DFL-0] Preserve the original project blueprint`. The marker identifies repository initialization.
- For subsequent commits, use `type(scope): summary [JIRA-KEY]` in English. The scope is optional. Use `feat` for feature commits, as in `feat(upload): accept invoice PDFs [DFL-123]`. Put the full issue key in square brackets at the end.
- Title the PR using the same convention as its eventual squash commit. In the PR body, link the Jira item, describe what changed and why, and report the checks actually run.
- Self-review and run the relevant checks before pushing the branch and opening a PR against `main`. Address feedback and verify the PR link in Jira. The project owner approves and decides when to squash merge.

## Documentation

- Write project documentation in English, with one source line per prose paragraph. Preserve the line structure of tables, lists, code, and diagrams.
- Update the checklist in the PR that changes the feature. Mark an item complete once its acceptance criteria have been verified.
- When a working agreement changes, update this file and the corresponding section of the blueprint in the same PR.
