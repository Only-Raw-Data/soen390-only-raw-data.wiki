## Date : March 8
## Sprint goal
The goal of Sprint 5 was to complete the implementation of User Stories 4.1 to 5.2 while working more directly in usability testing to find bugs in the ui. Additionally this sprint was dedicated to major refractoring for path aliases in the importing system to keep the code more generalize.
## Sprint Summary
During Sprint 5, the team planned  story points and completed 104 story points. The sprint focused mainly on finishing User Stories 3.2 to 3.6, while the acceptance testing for User Story 3.6 was pushed to Sprint 5. In addition to feature implementation, the team resolved two bugs, including a critical Sonar/CI pipeline issue that affected analysis on non-main branches. Major work completed during the sprint included building a PR Bot, improving the CI pipeline by adding manual workflow execution and code coverage artifacts, and creating a structured GitHub bug report issue template to improve traceability. The main blocker encountered was related to SonarCloud configuration and branch analysis limitations, but the team still closed nearly all planned work successfully.


## Major tasks completed

Implemented PR Bot

Improved CI pipeline

Added manual workflow run support

Added code coverage artifacts

Created bug report issue template

Fixed SonarCloud PR / branch analysis workflow

## Sprint Stats


| User Story | Story Points | Status |
|---|---:|---|
| US4.1 | 13 | DONE |
| US4.2 | 7 | DONE |
| US5.1 | 8 | DONE |
| US5.2 | 6 | DONE |
| **Total** | **34** | **DONE** |

Burndown 

<img width="1284" height="724" alt="Iteration 5 - Burndown Chart" src="https://github.com/user-attachments/assets/1a239d98-f63f-40b9-a61c-1f3e848ab2d6" />

## Sprint Retrospective
## [team meeting for retro](https://easyretro.io/publicboard/MJcR8h9x5OYUty7xcGuRr7nqIzf1/6c97bcdf-6d64-43d9-bdfd-fc435fa1dd94)
---
## What should we keep doing

* We like our review process and think we should keep it up. The code review workflow has been working well and helping us maintain code quality.
* Getting features pushed for review quickly has helped maintain momentum and allowed for timely feedback.
* Consistent work throughout the sprint has helped us avoid last-minute rushes and maintain steady progress.

---

## What should we start doing?

* Better coordination between people doing related tasks is needed to avoid duplicated effort and ensure smooth integration of features.
* Getting people for usability testing needs to be started earlier so we have participants ready when needed for testing sessions.

---

## What should we stop doing?

* More consistency in contributions is needed across team members to ensure balanced workload distribution, some members to due to other courses may have had to reduce story points worked on due to midterms or other assignments and will be working more in the next sprint.
* Keeping bug issues open for too long creates technical debt. Bug issues should be addressed promptly. We had a bug related to Google Calendar that has been open for a while that is blocking the rest of the Epic 4. The bug is due to expo.io being deprecated, once resolved bug issues will be closed quicker.
* Stop doing tasks last minute, which creates unnecessary pressure and can compromise quality. This was due to midterms still occurring just sprint 5 and will be avoided in the last sprint with all tasks planned to be implemented within the first week of sprint 6.

---

## What should we do more of?

* Communication needs to be improved to ensure everyone is aligned on requirements and progress, this was worked on in sprint 5 and can continue being improved with a new bot created in our discord showing daily PRs that are active and who worked on them.
* Check codebase to refactor if needed to maintain code quality and prevent technical debt accumulation, SonarQube had a severity level warning. PM addressed this and an issue was opened to fix it.

---

## What should we do less of

* Waiting to work on features that are not blocked reduces our sprint velocity and creates bottlenecks for dependent work, some features like Epic 5 did not depend on Epic 4 which was blocked so they were completed finally.

---

## Action Items

* Assign all tasks at start of sprint and label blockers right away so everyone knows their responsibilities and dependencies from the beginning.
* Assign bug issue the moment it opened to ensure bugs are tracked and addressed promptly.
* We should try to finish unblocking tasks quickly to unblock team members and maintain workflow momentum.
* New research for usability testing to address feedback and ensure we have proper methodology for testing sessions.
* Each member find 2 people to participate in usability study to ensure we have sufficient participants for meaningful results.

## Product Owner Feedback

* Add more views for enriching mockups
* Assign story points to bug issues and count them in board (based on priority)
* Extend the number of users for usability testing (at least 15), Conduct the experiment as soon as possible, and get accurate quantitative results to find usability issues, address them and show the improvement in metrics
* Report refactoring PRs and commits for release 3
* Add E2Es for all of the USs by the end of sprint 6
* Suggest a list of rooms when user is writing them 
* Expand the group of reviewers
* Define a refactoring task to address the sonar high severity issue
