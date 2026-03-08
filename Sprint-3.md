## Date : Feb 9 – Feb 22
## Sprint goal
The goal of Sprint 3 was to complete the remaining user stories that were pushed from the previous sprint while continuing the development of new core features. During this sprint, the team focused on implementing the planned functionality, improving the overall stability of the application, and strengthening the testing infrastructure.

In addition to feature implementation, the team emphasized improving development practices by writing unit tests, conducting code reviews through pull requests, and documenting refactoring efforts. The sprint also included preparing UI mockups for upcoming Sprint 4 features and researching usability testing tools to support future usability evaluations.

By the end of Sprint 3, the objective was to deliver the planned user stories, ensure the system remained stable through automated tests, and prepare the project for the next development phase.
## Sprint Summary
During Sprint 3, the team worked on completing both previously pushed user stories and newly planned features. A total of **56 story points** were included in the sprint backlog. The team successfully completed **five user stories**: **US2.3, US2.4, US2.5, US2.6, and US3.1**, representing **46 completed story points**.

While working on the implementation of these requirements, it was important for the team to carefully **document the system behavior, code structure, and development decisions**. This additional documentation effort required more time than initially expected. As a result, the final user story's tasks 3.2.1 and 3.2.2 **US3.2 (10 story points)** could not be completed within the sprint timeframe and was **pushed to Sprint 4**.

Despite this carryover, the team demonstrated **improved sprint planning compared to the previous sprint**, where **23 story points had been pushed forward**. In Sprint 3, only **10 story points were carried over**, showing better estimation and planning. Overall, the sprint resulted in strong progress in feature implementation, improved development practices, and better preparation for the next sprint.
## Sprint Stats
| User Story | Story Points | Status |
|------------|--------------|--------|
| US2.3      | 8            | DONE   |
| US2.4      | 13           | DONE   |
| US2.5      | 8            | DONE   |
| US2.6      | 8            | DONE   |
| US3.1      | 9            | DONE   |
| US3.2 (Tasks 3.2.1 and 3.2.2)     | 10           | PUSHED TO SPRINT 4 |
| **Total**  | **56**       | **10** |
## Burndown
<img width="770" height="432" alt="Iteration 3 Burndown Chart" src="https://github.com/user-attachments/assets/59eda567-6669-42ac-9b30-bd5c7335a3c8" />

## Sprint Retrospective

---
## What should we keep doing

* Daily communication through Discord to keep the team aligned.
* Our development workflow improved, with consistent PR reviews catching bugs before merging and branch naming conventions making tracking easier. 
* Using GitHub Projects helped visualize sprint progress.
* Writing tests alongside features rather than after made coverage easier to maintain above 80%.
* Using same style and enforcing in reviews a consistent code style helped with maintaining the code base as well.

---

## What should we start doing?

* Assign story points to individual tasks instead of only user stories to improve estimation accuracy, we believed story points go to user stories not tasks.
* Use a PR template with a Definition of Done checklist as it will allow to reduce confusion and close user stories quicker, we had not thought of adding one.
* Document retro results in the project Wiki to keep track of what we need to keep doing, start doing,, stop doing, do more of and do less of. We thought retrospectives were a summary of our meetings and an action plan, after reviewing the documentation template, we changed to the proper practice.
* Upload coverage reports to SonarQube for better tracking. We had issues with SonarQube keys not allowing us to attach the coverage to SonarQube dashboard.
* Annotate mockups with UI component explanations. We were previously unable to add a map or images to the mockups on figma.
* Conduct usability testing and document findings as it needs to be done for end of release.

---

## What should we stop doing?

* Creating vague PR titles, all PRs must clearly describe the change. Our PRs were not following proper practices as we followed previous semester practices.
* Treating bug issues differently from other issues; bugs must be prioritized and estimated like other tasks. We were not aware bugs needed points but after reflection realized bugs take effort and need an estimate as well.
* Waiting until end of sprint to document. Due to midterms, documentation was very slow.
* Waiting until end of sprint to merge pull requests. Due to midterms, PR reviews were sometimes slow or alerting a PR is ready to be merged was slow.

---

## What should we do more of?

* Communicating changes to important functions or shared components to avoid confusion.
* Planning and prioritizing bug fixes earlier in the sprint.
* Reviewing PRs more quickly to reduce development delays.
* Improving class diagrams and documentation for better clarity.

---

## What should we do less of

* Overestimating the amount of work that can be completed during a sprint.
* Waiting until full implementation before testing features.
* Rushing mockup creation without proper annotations or realistic map elements.

---

## Action Items

* Assign story points to individual tasks rather than only to user stories, and consider external constraints such as exams when planning sprint capacity.
* Use the PR notification bot and encourage faster review turnaround so that PRs are reviewed within a reasonable time after submission.
* Require developers to mention major function or API changes in the PR description and in the team Discord channel.
* Encourage developers to write tests alongside feature implementation so testing can happen earlier in the development process.
* Improve mockups by adding real map screenshots and annotating UI components (buttons, inputs, navigation elements) to clarify design intent.
* Improve documentation by annotating class diagrams with relationships and design patterns, and documenting external libraries using a pros/cons comparison format.
* Treat bugs as regular issues in the sprint board, with clear priority and story point estimates.


## Product Owner Feedback
Well done team, here are some notes for adjustments:

* Be prepared for our meetings, take the responsibility for explaining the tasks and demo the application
* The connections between classes in the class diagram are not clear
* Elaborate more on how each design pattern helps in each specific part of the application
* Have a comparative approach for external libraries (pros/cons and justification)
* Make sure to add the retro results in wiki
* Assign story points to tasks instead of US
* Annotate different components in mockups (buttons, etc.) with explanation, and make mockups more realistic (add real maps)
* Upload coverage report to sonar to keep track of it
* Show current location even outside the campus
* Replace red dots with the name of the buildings 
* Have a distinguishable color for the building I am currently located at
* Have a different line (dotted/solid) for different types of transportation
* Make the title of PRs more descriptive 
* Tream bug issues like regular issues, define them in your board and plan them based on their priority
* Document your findings and plan for usability testing

*Concrete tasks to carry forward*
Parent retro and PM feedback story US #203 [[text](url)](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/203)