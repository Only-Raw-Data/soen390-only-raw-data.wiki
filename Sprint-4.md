## Date : February 22- March 8
## Sprint goal
The goal of Sprint 4 was to complete the implementation of User Stories 3.2 to 3.6 while improving development quality through better CI automation, bug management, and preparation for the next release.
## Sprint Summary
During Sprint 4, the team planned 106 story points and completed 104 story points. The sprint focused mainly on finishing User Stories 3.2 to 3.6, while the acceptance testing for User Story 3.6 was pushed to Sprint 5. In addition to feature implementation, the team resolved two bugs, including a critical Sonar/CI pipeline issue that affected analysis on non-main branches. Major work completed during the sprint included building a PR Bot, improving the CI pipeline by adding manual workflow execution and code coverage artifacts, and creating a structured GitHub bug report issue template to improve traceability. The main blocker encountered was related to SonarCloud configuration and branch analysis limitations, but the team still closed nearly all planned work successfully.

For the slide sections, you can replace the text with this:

Completed story points

104 / 106 completed

US3.2 to US3.6 implemented

2 bugs fixed, including a critical Sonar CI bug

AT for US3.6 pushed to Sprint 5

Major tasks completed

Implemented PR Bot

Improved CI pipeline

Added manual workflow run support

Added code coverage artifacts

Created bug report issue template

Fixed SonarCloud PR / branch analysis workflow

Blockers encountered

SonarCloud non-main branch limitation

CI / Sonar access issues

Minor carryover of acceptance testing for US3.6
## Sprint Stats


| User Story | Story Points | Status |
|---|---:|---|
| US3.2 | 22 | DONE |
| US3.3 | 30 | DONE |
| US3.4 | 11 | DONE |
| US3.5 | 16 | DONE |
| US3.6 | 20 | DONE |
| **Total** | **99** | **DONE** |

### ## other points are associated to fix and bug, or PO address
## Burndown

<img width="1279" height="729" alt="Burndown Chart Iteration 4" src="https://github.com/user-attachments/assets/88f0a577-1a42-473a-8cef-4b0a21330f50" />

## Sprint Retrospective
## [team meeting for retro](https://github.com/Only-Raw-Data/soen390-only-raw-data/discussions/265)
---
## What should we keep doing

* We need to continue automating alerts for pull requests and important updates so the team continues being notified quickly when action is required. This has been very helpful during sprint 4. One of the key improvements was the implementation of a PR Discord Alert Bot, which automatically sends notifications to the team whenever a pull request is opened. This helped ensure that team members were quickly aware of pending reviews and allowed pull requests to be reviewed and merged faster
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
---

## What should we do less of

* We have to stop bundling too much logic into a single class, which makes code harder to maintain and test. Due to unit tests, it has been hard to to refactor in smaller components.
* We have to stop waiting until the second week of the sprint to complete most tasks, which creates pressure, this was due to midterms and the reading week where some people went on vacation and had less available hours. Planning should have taken that into account.
* We keep keeping user stories that are done instead of closing them as soon which gives an inaccurate burndoxwnchart.

---

## Action Items

* We will keep using the PR notification bot.
* At the end of each sprint starting from sprint 5 we need to have a meeting to make mockups.
* During planning we must make sure all tasks are created and assigned to team members. This way everyone knows what they have to do.
* We should only give story points to tasks not to user stories or tasks combined. This will help us with our sprint estimates. Prevent issues with the burndown chart. The PR notification bot and the burndown chart are tools that help us so we need to use them
* Before making changes we need to test features on both Android and iOS devices. This is very important to reduce bugs.
* We must assign bug stories quickly. Bug stories are like tasks. We need to take care of them fast.
* When a class becomes too large or handles tasks we should split it into smaller classes. Each class should have one responsibility.
* We should start working on tasks and use GitHub Projects to track our progress. This will help us avoid last-minute rushes. The GitHub Projects tool is very helpful for this.
* Once all requirements are met and the PR is merged we should close the user story immediately. This will keep our sprint board and Burndown chart accurate. 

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