Q1. How do Issues and pull requests together support change control?

GitHub Issues and Pull Requests work together to organise and track changes throughout software development. An Issue records the change request, its purpose, and the expected outcome, while a Pull Request shows the actual code changes made to address that request. Linking them using a closing keyword such as `Closes #1` provides traceability and ensures the Issue is closed when the Pull Request is merged.

Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The merge conflict in Part 4 happened because both `branch-a` and `branch-b` modified the same line in `conflict-demo.md` with different deployment targets. Git could not automatically determine which version should be kept, so I had to resolve the conflict manually before completing the merge. A team can reduce such conflicts by communicating regularly, coordinating file changes, and merging small changes frequently.

Q3. What would be lost if people merged straight into main without a pull request?

Merging directly into the main branch without a Pull Request would remove an important opportunity for code review before changes are integrated. The team could lose useful feedback, suggestions, and the chance to identify mistakes before merging. It would also reduce visibility and traceability because there would be less documented discussion about why changes were made and how they were reviewed.