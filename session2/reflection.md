Session 2 Reflection



Q1. How do Issues and pull requests together support change control?



Issues record the reason for a change, its expected result and acceptance criteria. Pull requests propose the actual changes and allow them to be reviewed and discussed before merging. Linking a pull request to an Issue connects the change to its original purpose. This makes the development process easier to track and provides a record of what was changed and why.



Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The conflict happened because branch-a and branch-b changed the same line in `session2/conflict-demo.md` differently. One branch changed the deployment target to staging, while the other changed it to production. Git could not automatically decide which version to keep, so I had to resolve the conflict manually. A team could reduce these conflicts by communicating regularly, coordinating changes to shared files and pulling the latest changes before starting new work.



Q3. What would be lost if people merged straight into main without a pull request?



Merging straight into main would remove the opportunity for other team members to review and discuss the changes before they are added. Mistakes, unnecessary changes or problems could go unnoticed. The team would also lose useful review comments and a clear record of the discussion behind each change. This would make change control and maintenance more difficult.

