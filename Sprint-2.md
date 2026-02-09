## Date : January 25-8
## Sprint goal
The goal of this sprint was to deliver atleast 2 features for the mobile so that we dont delay implementing features for the following sprints. Additionally , this sprint goal was to put in practice what we prepared for sprint 1 as a team and collaborate properly and give proper code reviews. 
## Sprint Summary
This sprint was focused on delivering feature 1 and feature 2. This sprint we had coordination problem on the first week. We had to take time to properly set up the project planning. This sprint we also had to setup the sonarqube and code coverage. 
## Sprint Stats
| Story ID | Planned USP | Status |
|----------|-------------|--------|
| US1.1 | 3 | DONE |
| US1.2 | 2 | DONE |
| US1.5 | 2 | DONE |
| US1.3 | 3 | DONE |
| US2.1 | 5 | DONE |
| US2.2 | 5 | DONE |
| US1.4 | 3 | DONE |
| US2.3 | 8 | IN PROGRESS |
| US2.4 | 13 | PUSHED TO SPRINT 3|
| US2.5 | 8 | PUSHED TO SPRINT 3 |
| US2.6 | 8 | PUSHED TO SPRINT 3 |
| **Total** | **60** | 23 |
## Burndown

<img width="770" height="370" alt="image" src="https://github.com/user-attachments/assets/97c87cf0-440c-4da3-9ddc-5fae9358ebe6" />

This burndown chart shows our progress across the sprint compared to the ideal burndown line.

At the start of the sprint, progress was slower than expected. For the first few days, the number of outstanding issues stayed almost flat, which indicates that tasks were either still in progress or not being closed early in the sprint. This suggests we may have underestimated task complexity or delayed updating issue statuses.

Around the middle of the sprint, we see a significant drop in remaining issues. This indicates that several tasks were completed in batches rather than continuously. While this helped us catch up, it also shows that work was clustered instead of being evenly distributed.

Toward the end of the sprint, progress accelerated sharply, and we closed most of the remaining issues. This final steep decline suggests a last-minute push to finish tasks before the deadline.
## Sprint Retrospective

During the sprint , the team had low capacity because of external factors such as other classes , interviews , etc. However the team worked well together. Coordinating better and sharing opinions on technical decision when it comes to pull request. Although team is working well , team has to planned better to not ramp up a lot of work last minute which could cause more stress and less quality work leading to bugs. This sprint team has encountered a big bug including many sonar issues.

Keep doing:
Keep communicating PRs and bugs through the channel discord. Team is pretty actif on the chat.

Start doing:
The team will stand during scrums to keep meetings short and focused. We will define clearer acceptance criteria before starting tasks and provide more detailed updates when moving tasks in JIRA. We will also put more effort into properly following Agile practices, including better sprint planning and clearer task breakdown.

Stop doing:
We will avoid non-work-related distractions during group work sessions to stay productive. During meetings, all member needs to be present and mentally present.

Do more of:
We will spread work more evenly throughout the sprint instead of bunching it near deadlines. The team will update issues more regularly to improve coordination and transparency, communicate earlier when blocked, and collaborate more to support members who are still getting comfortable with Agile. We also can do more meetings if needed.

Do less of:
The team will reduce last-minute work by planning ahead and managing time better across the sprint. The Project Manager will also reduce micromanagement and focus more on facilitating communication and removing blockers. We will also reduce unstructured work and follow sprint plans more closely. Also do less of meetings at the middle of the week leaving uncoordinated days
## Product Owner Feedback
* It is crucial for everybody to attend the meeting, not only for respecting others, but also you were responsible for some tasks that you may be asked during the meeting.
* Add personas for people with disability (1 for mobility, 1 for other types of disability) 
* Add class diagram and design pattern in wiki page before release 1 deadline 
* Add research result of external libraries in wiki
* Have dedicated meetings for retrospective
* I think the most important part in your project and team which needs to be adjusted is your board: 1- Story points needs to be assigned to all items that takes time from a team member. If user story does not have sub tasks, assign story point to it. If it is split into sub-tasks, assign story points to those sub-tasks instead of user story itself. If a task is defined without any user story (like course related jobs), it also needs story points. 2- Update the board regularly. Don't forget to put tasks in progress when you start them, and in finished when you close them. 3- You need to put some time daily for the project, instead of pushing all the work to the end of the sprint. With your current approach not only you fail to have a smooth progress in sprint (burndown chart), you may even fail to deliver all the planned tasks and features. 
* Application: make red dots smaller (or make them disappeared on zoom out)
* Report the story points in the burndown chart instead of the number of issues
* Define an acceptance test issue for each user story
* Prepare UI mockups for the next sprint
* Define E2E for some of the features in sprint 2 before the release 1
* PRs must pass Sonar gate before review
* Keep track of the sonar for main branch (define regular tasks for addressing its issues)