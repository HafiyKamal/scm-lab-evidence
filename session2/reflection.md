# Session 2 Reflection

## Q1: How do Issues and pull requests together support change control?
An Issue records why a change is needed, defines the expected outcome, and lists acceptance criteria before implementation starts. A pull request then packages the actual branch changes so teammates can review, discuss, and check them before merging into `main`. Linking the pull request to the Issue with `Closes #1` ties the change back to its reason and closes the Issue automatically on merge. Together, they keep changes controlled, reviewable, and traceable.

## Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
In Part 4, `branch-a` and `branch-b` both branched from the same commit on `session2/conflict-demo.md` and changed the exact same line to different deployment targets (`staging` vs. `production`). Git paused the merge and asked for manual resolution because it could not decide which conflicting edit to keep. Teams can reduce conflicts by pulling `main` regularly, keeping branches small and short-lived, and coordinating when multiple people edit the same file.

## Q3: What would be lost if people merged straight into main without a pull request?
Merging straight into `main` without a pull request removes peer review and discussion before changes enter the main branch. That makes it easier for bugs, incomplete work, or missed acceptance criteria to slip into `main`. It also removes the PR history showing who reviewed the change and what feedback was addressed. Over time, this hurts quality and makes software maintenance harder.
