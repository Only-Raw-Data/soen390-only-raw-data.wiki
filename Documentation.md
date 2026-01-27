# 1. Introduction

(Provide a summary of the project, its objectives, and the context in which it will
be deployed. Outline the purpose and scope of the document.)

---

# 2. Requirements

(Include functional and non-functional requirements, user needs, and technical
constraints. Specify input/output expectations, system performance, and
usability targets.)

---

# 3. Release Planning

(Define release goals, milestone dates, version control strategy, and deployment
phases. Align release features with user priorities and project timelines.)

- [Sprint 1](https://github.com/Only-Raw-Data/soen390-only-raw-data/wiki/Sprint-1)
- [Sprint 2](https://github.com/Only-Raw-Data/soen390-only-raw-data/wiki/Sprint-2)
- [Sprint 3](https://github.com/Only-Raw-Data/soen390-only-raw-data/wiki/Sprint-3)
- [Sprint 4](https://github.com/Only-Raw-Data/soen390-only-raw-data/wiki/Sprint-4)


---

# 4. Architecture

## 4.1 Overview of the Architecture

(Provide a high-level description of the system architecture, main modules,
and how they interact. Include technology stack and rationale behind
architectural decisions.)

## 4.2 Domain Model

(Represent key entities and their relationships relevant to the campus navigation
system.)

## 4.3 Component Diagram

(Visualize the interaction between core components such as user interface,
location services, data management, and backend API.)

## 4.4 ER Diagram

(Provide the entity-relationship diagram defining data storage elements like
buildings, rooms, paths, and user profiles.)

## 4.5 Class Diagram

(Include the object-oriented structure identifying main classes, attributes,
and behaviors.)

## 4.6 Design Patterns

(Document patterns used — e.g., MVC, Singleton, Observer — and why they
suit the project.)

## 4.7 External Libraries

(List major libraries and frameworks used:  
- Mapping APIs  
- UI/UX frameworks  
- Geolocation modules  
- Any integrations)

---

# 5. User Interface Design

## 5.1 Personas

### Persona 1: Aisha — The First-Year Student

- **Age:** 18  
- **Program:** Arts & Science (First year)  
- **Tech Comfort:** Medium  
- **Primary Device:** iPhone

#### Bio
Aisha recently moved to campus and feels overwhelmed by the size and complexity of the university. She often feels anxious navigating unfamiliar buildings and worries about being late to class.

#### Goals
- Arrive to classes on time  
- Easily locate lecture halls, cafeterias, and student services  
- Feel confident navigating campus independently

#### Frustrations
- Confusing building layouts  
- Static or outdated campus maps  
- Having to ask strangers for directions  

#### Needs
- Step-by-step walking directions  
- Clear indoor and outdoor navigation  
- Simple, beginner-friendly interface  

#### Quote
> “I just want something that tells me exactly where to go without stressing me out.”

#### Design Implications
- Turn-by-turn navigation  
- Clear landmarks and building entrances  
- Orientation mode for new students  

---

### Persona 2: Lucas — The Commuter Student

- **Age:** 22  
- **Program:** Software Engineering  
- **Tech Comfort:** High  
- **Primary Device:** Android phone  

#### Bio
Lucas commutes to campus daily and balances school, work, and transit. He values speed and efficiency and uses navigation only when necessary.

#### Goals
- Minimize time between classes  
- Quickly find classrooms and labs  
- Optimize walking routes across campus  

#### Frustrations
- Slow or cluttered apps  
- Too many steps to find a location  
- Inaccurate indoor navigation  

#### Needs
- Fast search with minimal interaction  
- Real-time routing and ETA  
- Reliable indoor positioning  

#### Quote
> “I don’t need fancy. I need fast and accurate.”

#### Design Implications
- Quick search bar on home screen  
- Favorites and recent locations  
- ETA + shortest route indicators  

---

### Persona 3: Professor Chen — The Faculty Member

- **Age:** 47  
- **Role:** Associate Professor  
- **Tech Comfort:** Medium  
- **Primary Device:** Laptop, tablet  

#### Bio
Professor Chen teaches in multiple buildings and frequently attends meetings across campus. Schedule changes and unfamiliar rooms can create unnecessary stress.

#### Goals
- Quickly locate classrooms and offices  
- Navigate to meetings efficiently  
- Access clear building information  

#### Frustrations
- Confusing room numbering  
- Lack of accessibility information  
- No navigation tools designed for staff  

#### Needs
- Accurate building + room directories  
- Accessibility-aware routing  
- Professional, uncluttered UI  

#### Quote
> “I just want to arrive prepared and on time.”

#### Design Implications
- Faculty/staff mode  
- Room lookup by building  
- Elevator and accessibility indicators  

---

### Persona 4: Maria — The Campus Visitor

- **Age:** 35  
- **Role:** Parent / Event Attendee  
- **Tech Comfort:** Low–Medium  
- **Primary Device:** Smartphone  

#### Bio
Maria is visiting campus for an open house. She is unfamiliar with university terminology and finds large academic spaces intimidating.

#### Goals
- Find event locations easily  
- Locate parking and entrances  
- Feel confident while visiting campus  

#### Frustrations
- Overly technical maps  
- No visitor-focused guidance  
- Unclear signage and building names  

#### Needs
- Visitor-friendly navigation  
- Landmark-based directions  
- Simple language and large visuals  

#### Quote
> “I don’t know the building names—just show me where to go.”

#### Design Implications
- Visitor mode with simplified UI  
- Parking and entrance guidance  
- Large icons and clear labels  

---

## 5.2 Equity

(Address inclusivity and accessibility design principles. Consider visual contrast,
language simplicity, and usability across diverse backgrounds and device types.)

---

## 5.3 Mockups

(Include screen mockups or wireframes:  
- Home screen  
- Navigation screen  
- Indoor/outdoor map view  
- Accessibility options  
- Visitor mode layout)

---

# 6. Testing Plan & Report

## 6.1 Unit Testing

(Outline strategy for unit testing key components: navigation engine, map rendering,
and data fetching modules.)

## 6.2 Test Code Coverage

(Specify code coverage goals and summarize results.)

## 6.3 Acceptance Testing

(Define user acceptance criteria and sample test cases for real-world campus scenarios.)

## 6.4 System/End-to-End Tests

(Include automated or manual integrated tests validating complete flows:
search > route > navigation > arrival.)

## 6.5 Usability Testing

### 6.5.1 Metrics  
(Task completion time, navigation accuracy, user satisfaction scores)

### 6.5.2 Tools  
(Use usability testing tools such as Maze, Figma prototypes, or moderated sessions)

### 6.5.3 User Group Characteristics / Load Characteristics  
(Include representative users from personas: new students, faculty, visitors,
and commuters)

### 6.5.4 Test Results  
(Summarize findings with qualitative observation and quantitative performance)

### 6.5.5 Analysis and Actions  
(Identify UX pain points and define follow-up improvements)

---

# 7. Defect Tracking Report

(Include bug tracking method, issue IDs, resolution status, and trends.)

---

# 8. Code Review Report

(Summarize peer review process, adherence to coding standards, and key changes.)

---

# 9. Refactoring Report

(Document refactoring efforts, performance optimizations, and maintainability
improvements.)

---

# 10. Quality Measurements

(Provide software quality metrics such as reliability, efficiency, maintainability,
and usability scorecards.)

---

# 11. Professional Ethics & Accountability

(Discuss compliance with professional codes of conduct, data privacy,
environmental impact, and academic integrity.)

---