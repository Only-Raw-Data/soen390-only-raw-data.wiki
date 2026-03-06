## Date : January 12-25
## Sprint goal
## Sprint Summary
## Sprint Stats
## Burndown
<img width="770" height="432" alt="Iteration 3 Burndown Chart" src="https://github.com/user-attachments/assets/59eda567-6669-42ac-9b30-bd5c7335a3c8" />

## Sprint Retrospective
# Sprint Retrospective — M.A.R.I.A.
**Retro: Sprint <3>**

---

## M — Metrics / Mood
*How did the sprint feel overall? Any velocity or quality metrics to note?*

- Sprint velocity needs to be tracked as we were delayed once again by overestimating tasks and their time to complete them
- Test coverage checked, stayed above 80% and duplication of new code needs to be below 3%.

---

## A — Add
*What should we start doing?*

- Add: PR template checklist (Definition of Done)
- Add: Performance profiling before sprint close
- Add: Story point assignments to tasks (instead of assigning to US)
- Add: Annotations to mockup components (buttons, inputs, etc.) with explanations
- Add: Real map imagery to mockups for realism
- Add: Coverage report upload to SonarQube for tracking
- Add: Dotted/solid line distinction for different transportation types on map
- Add: Display current user location even when outside campus
- Add: A distinguishable highlight color for the building the user is currently in
- Add: Building names displayed on map (replacing red dots)
- Add: Usability testing plan and documented findings
- Add: Retro results documented in the project Wiki

---

## R — Remove
*What should we stop doing?*

- Remove: Red dots on map: replace with building name labels
- Remove: Vague/non-descriptive PR titles: enforce descriptive naming convention
- Remove: Treating bug issues differently from regular issues (they must be defined in the board and prioritized)

---

## I — Improve
*What should we do better?*

- Improve: Class diagram: clarify connections between classes and annotate design patterns with their specific role in the application
- Improve: External library documentation: adopt a comparative format (pros/cons + justification for chosen library)
- Improve: Mockups: add real map views, annotate all UI components (buttons, inputs, nav elements)
- Improve: Issue board: plan bug issues by priority like any other issue, include story point estimates
- Improve: PR titles: make them descriptive enough to understand the change without opening the PR

We had some problems with tasks taking long to finish. This was an issue during Sprint 3. We had midterms at the time of the sprint and some tasks just took longer than we thought they would. We also had some issues, there were bugs from previous sprints that we had to fix before we could move on to new things.

We had some issues with communication. Our team talked to each other well but sometimes we did not tell everyone about changes to important functions which can cause confusion if reused. PR reviews needed to be quicker, so we made a bot to help us notify us right away. We also had some delays with testing, since testers had to wait until something was fully implemented before we could test it.

We had some design problems too. From previous sprints we had a hard time making good mockups with a real map view. Also, we were missing annotations for the UI components. This was because it was tricky to add maps into our design tool, Figma.

Class diagrams, external library comparison, issue board needed to be more clear.

---

## A — Appreciate
*Shoutouts and things that went well.*

- Appreciate: 

Team communication was a strong point. Regular meeting and daily communication on Discord kept everyone aligned, blockers were raised early, and  updates on Discord reduced meeting overhead. Merge conflicts were rare thanks to our communication.

Our development workflow improved, with consistent PR reviews catching bugs before merging and branch naming conventions making tracking easier. 

GitHub Projects helped visualize sprint progress.

Writing tests alongside features rather than after made coverage easier to maintain.

Using same style and enforcing in reviews a standard code style helped with maintaining the code base as well.

---

## A — Action Items
*Concrete tasks to carry forward*
Parent retro story US #203 [[text](url)](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/203)

## Product Owner Feedback
Well done team, here are some notes for adjustments:

Be prepared for our meetings, take the responsibility for explaining the tasks and demo the application
The connections between classes in the class diagram are not clear
Elaborate more on how each design pattern helps in each specific part of the application
Have a comparative approach for external libraries (pros/cons and justification)
Make sure to add the retro results in wiki
Assign story points to tasks instead of US
Annotate different components in mockups (buttons, etc.) with explanation, and make mockups more realistic (add real maps)
Upload coverage report to sonar to keep track of it
Show current location even outside the campus
replace red dots with the name of the buildings 
Have a distinguishable color for the building I am currently located at
Have a different line (dotted/solid) for different types of transportation
Make the title of PRs more descriptive 
Tream bug issues like regular issues, define them in your board and plan them based on their priority
Document your findings and plan for usability testing