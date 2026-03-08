## Date : February 22- March 8
## Sprint goal
## Sprint Summary
## Sprint Stats
## Burndown

<img width="1279" height="726" alt="Iteration 4 Burndown Chart" src="https://github.com/user-attachments/assets/26f0247f-42f7-40ec-af69-87b853d9c911" />

## Sprint Retrospective

---
## What should we keep doing

* We need to continue automating alerts for pull requests and important updates so the team continues being notified quickly when action is required. This has been very helpful during sprint 4.
* We need to continue addressing and implementing feedback from the PM to ensure the project continues to align with his requirements. We started using a bot to generate stories for his feedback and this has ensured we implemented his sprint 3 and will be implementing his sprint 4 feedback.
* Continue maintaining test coverage well above 80%, which has helped ensure code quality, reliability and allowed us to add features easier.
* Continue reviewing pull requests faster to reduce delays, we were able to merge quicker in sprint 4.

---

## What should we start doing?

* We need to get mockups for the next sprint prepared with more detail earlier with proper annotations. This will allow us to have proper expectations and get ahead in documentation.
* We need to give tasks at the beginning of the sprint so everyone knows their role for the sprint from the start. We sometimes had overlapping work.

---

## What should we stop doing?

* We have to stop assigning story points to user stories when tasks exist, since tasks represent the actual work and the PM does not want us to have a turndown chart that confuses both. We had misunderstood the PM and thought we needed to put to both.

---

## What should we do more of?

* We need to check functionality on both Android and iOS before pushing changes because many bugs have been due to platform differences.
* Looking for bugs proactively during development instead of only during testing phases.
* Refactoring code to reduce large “god classes” that hold too many responsibilities.
* Refactoring code to implement design patterns where appropriate to improve maintainability.
* What should we do less of

---

## What should we do less of

* We have to stop bundling too much logic into a single class, which makes code harder to maintain and test. Due to unit tests, it has been hard to to refactor in smaller components.
* We have to stop waiting until the second week of the sprint to complete most tasks, which creates pressure, this was due to midterms and the reading week where some people went on vacation and had less available hours. Planning should have taken that into account.
* We keep keeping user stories that are done instead of closing them as soon which gives an inaccurate burndoxwnchart.

---

## Action Items

* Continue using the PR notification bot.
* Plan a short design preparation meeting at the end of each sprint starting sprint 5 to prepare mockups for the next sprint.
* During sprint planning, ensure all tasks are created and assigned to team members so responsibilities are clear from the beginning.
* Assign story points to only tasks instead of both user stories and tasks, allowing better sprint estimation.
* Before pushing major changes, we should test features on both Android and iOS simulators/devices to verify consistent behavior.
* Encourage to review related code when implementing features and create bug tickets immediately when issues are found.
* When a class becomes too large or handles multiple responsibilities, split it into smaller classes following the single responsibility principle.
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