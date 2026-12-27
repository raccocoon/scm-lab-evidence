# Session 2 Reflection

## 1. How do issues and pull requests support change control?

Issues provide a documented record of proposed changes, including their context, expected results, and acceptance criteria. Pull requests allow changes to be reviewed and discussed before they are merged into the main branch. In this activity, I linked PR #2 to Issue #1 using the Closes #1 keyword. This created a traceable relationship between the change request, implementation, review, and final merge.

## 2. Why do merge conflicts occur, and how can they be reduced?

Merge conflicts occur when different branches introduce incompatible changes to the same part of a file. In the local Git exercise, branch-a specified staging while branch-b specified production in conflict-demo.md. I resolved the conflict by selecting staging first, followed by production after approval. Conflicts can be reduced through frequent synchronization, smaller changes, clear communication, and coordination among contributors.

## 3. What would be lost if changes were committed directly to main without a pull request?

Committing directly to main would bypass the structured review and discussion process provided by pull requests. The team would lose a dedicated record of review comments, responses, and the decision to merge the proposed changes. It would also weaken the traceability between the change request and its implementation. Using pull requests provides better accountability, quality control, and evidence for future maintenance and configuration audits.
