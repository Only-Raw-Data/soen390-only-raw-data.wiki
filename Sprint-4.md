## Date : February 22- March 8
## Sprint goal
## Sprint Summary
## Sprint Stats
## Burndown

<img width="1279" height="726" alt="Iteration 4 Burndown Chart" src="https://github.com/user-attachments/assets/26f0247f-42f7-40ec-af69-87b853d9c911" />

## Sprint Retrospective

---
## What should we keep doing

* Automating alerts for pull requests and important updates so the team is notified quickly when action is required.
* Addressing and implementing feedback from the PM to ensure the project continues to align with requirements.
* Maintaining test coverage well above 80%, which helps ensure code quality and reliability.
* Reviewing pull requests faster to reduce delays in merging completed work.

---

## What should we start doing?

* Getting mockups for the next sprint prepared earlier so development can begin with clear design expectations.
* Assigning tasks at the beginning of the sprint to ensure everyone understands their responsibilities from the start.

---

## What should we stop doing?

* Assigning story points only to user stories when tasks exist, since tasks represent the actual development work and should be estimated individually. We had misunderstood the PM and thought we needed to put to both.

---

## What should we do more of?

* Checking functionality on both Android and iOS before pushing changes to ensure cross-platform compatibility.
* Looking for bugs proactively during development instead of only during testing phases.
* Refactoring code to reduce large “god classes” that hold too many responsibilities.
* Refactoring code to implement design patterns where appropriate to improve maintainability.

---

## What should we do less of

* Bundling too much logic into a single class, which makes code harder to maintain and test. Due to unit tests, it has been hard to to refactor in smaller components.
* Waiting until the second week of the sprint to complete most tasks, which creates time pressure near the end of the sprint. This was due to midterms and the reading week where some people went on vacation and had less available hours. Planning should have taken that into account.
* Waiting to close user stories after the work is already done instead of closing them as soon as the acceptance criteria are satisfied. This would also cause us to be blocked waiting for the merge as people had less availability during this sprint to review.

---

## Action Items

* Continue using the PR notification bot.
* Plan a short design preparation meeting at the end of each sprint starting sprint 5 to prepare mockups for the next sprint before development begins.
* During sprint planning, ensure all tasks are created and assigned to team members so responsibilities are clear from the beginning.
* Assign story points to only tasks instead of both user stories and tasks, allowing better sprint estimation.
* Before pushing major changes, we should test features on both Android and iOS simulators/devices to verify consistent behavior.
* Encourage to review related code when implementing features and create bug tickets immediately when issues are found.
* When a class becomes too large or handles multiple responsibilities, split it into smaller classes following the single responsibility principle.
* Identify areas where patterns such as Factory, Strategy, or Observer could simplify architecture and refactor those components gradually.
* Start development earlier in the sprint and track progress through GitHub Projects to avoid end-of-sprint rush.
* Once the acceptance criteria are met and the PR is merged, close the user story immediately to keep the sprint board accurate. (Could automate this in sprint 5)

## Product Owner Feedback
* Report commits and PRs for the implementation of design patterns
* Follow retro format expected in the documentation template. Find root cause and your plans (actions) to address problems 
* Remove story points from user stories
* Add mockups for sprint 5 features
* Assign story points to bug issues and count them in board
* Define more detailed flows in usability testing by combining multiple USs
* Make sure that LookBack has the necessary metrics
* Update board regularly
* Make sure to have a roadmap
* Make sure to consider the time that you can devote in each sprint and plan accordingly
* Make the entire navigation (indoor-outdoor) system like a story, with a next button in each step
* Report refactoring commits and PRs from sprint 3&4
* Define dedicated issues and PRs for refactoring
* Record E2Es and add them in wiki