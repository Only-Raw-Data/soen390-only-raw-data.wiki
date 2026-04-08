# 1. Introduction

## Project Summary

The **Concordia Campus Guide** is an interactive navigation and information tool
designed for **Concordia University**. It supports both the **Sir George Williams
(SGW)** and **Loyola** campuses, helping students, staff, and visitors efficiently
explore the campus environment.

The system provides several key features, including:
- **Campus map exploration**
- **Building search**
- **Route generation** (both outdoor and indoor)
- **Shuttle schedule integration**
- **Directions to classes or points of interest**

To deliver accurate and real-time navigation, the project integrates both the
**Google Maps API** and **OpenStreetMap** data, ensuring reliable GPS-based guidance
across all campus areas.

The platform is developed as a **mobile application** using **React Native** with
**Expo**, enabling cross-platform compatibility, modern UI design, and seamless
performance on both Android and iOS devices.

## Objectives

- Provide a **user-friendly digital map** for both SGW and Loyola campuses.  
- Enable **outdoor and indoor directions** between buildings and rooms.  
- Integrate **Google Calendar** or **Concordia’s Open Data** to generate class-related
  routes.  
- Offer **multi-modal navigation options** (walking, driving, public transit, and
  Concordia shuttle).  
- Improve **accessibility** through tailored directions for students with disabilities.  
- Enhance the **overall campus experience** by including nearby points of interest and
  real-time information.

## Context of Deployment

The Campus Guide will be deployed as a **web and/or mobile application** accessible to
Concordia University students, staff, faculty, and visitors. It will assist new and
existing users in navigating campus facilities, finding classrooms, and reaching their
destinations efficiently across both campuses. The solution aligns with the
university's goal of **digital transformation and improved student experience**.

## Purpose and Scope of the Document

This document defines the **purpose, objectives, and scope** of the Campus Guide
project. It serves as an introduction to the project vision and contextual framework,
intended for project stakeholders, developers, and decision-makers.

**Scope includes:**
- Providing an overview of the project’s goals and intended use.  
- Establishing the deployment context and user environment.  
- Outlining the core purpose and intended scope of the full requirements document.  

This introduction forms the foundation for more detailed requirement specifications
and technical documentation that will follow.

---

# 2. Requirements

## Backlog
| # | US ID | Title | User Need | Story Points | Priority |
|---|------|-------|-----------|--------------|----------|
| [#4](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/4) | US 1.1 | View SGW and Loyola Campus Maps | As a student, I want to view both SGW and Loyola campus maps so that I can navigate either campus easily. | 2 | P0 |
| [#5](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/5) | US 1.2 | Switch Between Campuses | As a user, I want a toggle button to switch between SGW and Loyola campuses so that I can quickly change views. | 3 | P0 |
| [#6](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/6) | US 1.3 | Distinguish Campus Buildings | As a user, I want campus buildings to be visually distinct from city buildings so that I can easily recognize university locations. | 3 | P1 |
| [#8](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/8) | US 1.4 | Identify Current Building | As a user, I want to see the current building I am in so that I know my position on campus and move around easily. | 3 | P1 |
| [#9](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/9) | US 1.5 | View Building Information | As a user, I want to tap on a building to see additional information so that I can display additional information. | 2 | P1 |
| [#11](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/11) | US 2.1 | Select Start and Destination | As a user, I want to select start and destination buildings so that I can get directions between them. | 5 | P0 |
| [#12](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/12) | US 2.2 | Use Current Location as Start | As a user, I want to use my current location as the starting point so that I don’t need to select it manually. | 5 | P0 |
| [#13](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/13) | US 2.3 | Display Directions on Map | As a user, I want to see directions displayed on the map so that I can follow the route visually. | 8 | P0 |
| [#15](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/15) | US 2.4 | Directions Between Campuses | As a user, I want directions between SGW and Loyola and vice-versa so that I can travel between campuses. | 13 | P1 |
| [#17](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/17) | US 2.5 | Transportation Modes | As a user, I want to choose my transportation mode so that directions fit my travel method such as walking, using a car or public transportation. | 8 | P2 |
| [#20](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/20) | US 2.6 | Concordia Shuttle Service | As a user, I want a shuttle service so that I can use the Concordia shuttle service efficiently. | 8 | P1 |
| [#23](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/23) | US 3.1 | Locate Rooms Indoors | As a student, I want to locate rooms on indoor maps so that I can find specific classrooms on floors. | 9 | P0 |
| [#24](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/24) | US 3.2 | Shortest Indoor Path | As a user, I want the shortest indoor path so that I reach my destination efficiently. | 22 | P0 |
| [#25](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/25) | US 3.3 | Accessible Indoor Directions | As a student with disabilities, I want accessible routes so that I can navigate buildings safely. | 30 | P1 |
| [#26](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/26) | US 3.4 | Indoor Points of Interest | As a user, I want indoor points of interest highlighted so that I can find facilities easily. | 11 | P2 |
| [#27](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/27) | US 3.5 | Multi-Floor Indoor Directions | As a user, I want directions across floors so that I can navigate multi-level buildings. | 16 | P1 |
| [#248](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/248) | US 3.6 | Cross-Building Navigation | As a user, I want directions between rooms in different buildings so that I can navigate from one indoor location to another even if it requires going outside. | 20 | P1 |
| [#14](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/14) | US 4.1 | Connect to Google Calendar | As a user, I want to connect my Google Calendar so that the app can access my class or personal schedule. | 13 | P0 |
| [#16](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/16) | US 4.2 | Select a Calendar | As a user, I want to choose which calendar to use so that the events are being considered. | 7 | P0 |
| [#18](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/18) | US 4.3 | Find Upcoming Classroom Location | As a student, I want the app to detect my next class location so that I know how to get to my next class. | 8 | P1 |
| [#19](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/19) | US 4.4 | Generate Directions to Next Class |  As a student, I want directions to my next class based on time so that I arrive on time. | 8 | P1 |
| [#30](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/30) | US 5.1 | View Nearby Outdoor Points of Interest | As a User, I want to see nearby outdoor points of interest such as restaurants and coffee shops, so that I can quickly find useful services around campus. | 8 | P0 |
| [#31](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/30) | US 5.2 | Get Directions to an Outdoor Point of Interest | As a student, I want to get directions to a selected outdoor point of interest, so that I can easily navigate to it from my current location. | 8 | P1 |
|     |      | **Total** |  | **220** |      |

## Functional Requirements
| FR ID | Related US | Functional Requirement |
|------|------------|------------------------|
| FR-1 | US 1.1 | The system shall display an interactive map of the SGW campus. |
| FR-2 | US 1.1 | The system shall display an interactive map of the Loyola campus. |
| FR-3 | US 1.2 | The system shall provide a toggle control allowing the user to switch between SGW and Loyola campus maps. |
| FR-4 | US 1.3 | The system shall visually distinguish campus buildings from non-campus (city) buildings on the map. |
| FR-5 | US 1.4 | The system shall determine the user’s approximate current location, subject to user permission. |
| FR-6 | US 1.4 | The system shall identify and display the current or nearest campus building based on the user’s location. |
| FR-7 | US 1.5 | The system shall allow the user to select a building on the map. |
| FR-8 | US 1.5 | The system shall display additional information for a selected building (e.g., name, code, campus, address). |
| FR-9 | US 2.1 | The system shall allow the user to select a start building. |
| FR-10 | US 2.1 | The system shall allow the user to select a destination building. |
| FR-11 | US 2.2 | The system shall allow the user to use their current location as the starting point. |
| FR-12 | US 2.3 | The system shall request routing information from a directions service provider. |
| FR-13 | US 2.3 | The system shall display the computed route visually on the map. |
| FR-14 | US 2.4 | The system shall support route generation between SGW and Loyola campuses. |
| FR-15 | US 2.5 | The system shall allow the user to select a transportation mode (e.g., walking, driving, public transit). |
| FR-16 | US 2.5 | The system shall update route results based on the selected transportation mode. |
| FR-17 | US 2.6 | The system shall display Concordia shuttle service information between SGW and Loyola campuses. |
| FR-18 | US 2.6 | The system shall allow the user to view shuttle routes and stops on the map. |
| FR-19 | US 3.1 | The system shall display indoor maps for supported buildings. |
| FR-20 | US 3.1 | The system shall allow the user to search for a valid room on an indoor map. |
| FR-21 | US 3.1 | The system shall highlight the correct room and show the correct floor when a valid room is selected. |
| FR-22 | US 3.2 | The system shall allow the user to select two rooms for indoor navigation. |
| FR-23 | US 3.2 | The system shall generate and display the shortest available indoor path between the selected rooms. |
| FR-24 | US 3.3 | The system shall provide an accessibility mode for indoor directions. |
| FR-25 | US 3.3 | The system shall avoid stairs and prefer elevators or ramps when accessibility mode is enabled. |
| FR-26 | US 3.4 | The system shall display indoor points of interest such as washrooms, water fountains, stairs, and elevators on the map. |
| FR-27 | US 3.5 | The system shall detect when a destination is located on a different floor from the start point. |
| FR-28 | US 3.5 | The system shall generate routes that include vertical navigation elements for multi-floor directions. |
| FR-29 | US 3.5 | The system shall indicate floor transitions during multi-floor indoor navigation. |
| FR-30 | US 3.6 | The system shall support route generation between indoor rooms located in different buildings. |
| FR-31 | US 3.6 | The system shall combine indoor and outdoor navigation segments when cross-building routing is required. |
| FR-32 | US 4.1 | The system shall support google calendar. |
| FR-33 | US 4.2 | The system shall support multiple calendars. |
| FR-34 | US 4.3 | The system shall support indoor and outdoor navigation segments when cross-building routing is required for next course. |
| FR-35 | US 5.2 | The system shall support indoor and outdoor navigation segments when cross-building routing is required for POI. |

The system must satisfy user needs. To do so, the functional requirements will define how the users interact with the map, SGW campus map and Loyola map, how the users will visualize buildings, select buildings, obtain directions and pick a transportation mode. the system will allow users to have indoor navigation to classes, bathrooms, water fountains and cross-building navigation as well. In future iterations, students will be able to upload their schedules and get directions to outdoor POIs. The system will allow users to find near by POIs based on location and allow users to connect to their google calendar and select a work, school or personal calendar.

## Non-Functional Requirements
| NFR ID | Category | Non-Functional Requirement |
|------|----------|----------------------------|
| NFR-1 | Performance | The system shall load the campus map within 3 seconds on a standard mobile network connection. |
| NFR-2 | Performance | Route calculation results shall be displayed within 2 seconds after start and destination selection, excluding external API failures. |
| NFR-3 | Performance | The system shall maintain smooth map interaction (pan/zoom) without noticeable lag during normal usage. |
| NFR-4 | Usability | Core actions (switch campus, select buildings, request directions) shall be achievable within 3 user interactions from the main screen. |
| NFR-5 | Usability | The user interface shall be usable on common smartphone screen sizes without horizontal scrolling. |
| NFR-6 | Reliability | If location access is denied, the system shall remain functional using manual building selection. |
| NFR-7 | Reliability | The system shall display a clear error message when routing services are unavailable. |
| NFR-8 | Security & Privacy | The system shall request user location access only with explicit user permission. |
| NFR-9 | Security & Privacy | The system shall not persistently store precise user location data. |
| NFR-10 | Security & Privacy | External API keys shall not be stored in source control and shall be loaded via secure configuration. |
| NFR-11 | Maintainability | The system shall separate map rendering, routing logic, and UI components to support modular testing and maintenance. |
| NFR-12 | Compatibility | The system shall support both SGW and Loyola campus geographic coordinates within a single application. |
| NFR-13 | Performance | Indoor route generation shall complete within a reasonable time for supported campus buildings. |
| NFR-14 | Usability | Indoor maps shall remain legible and usable on IOS or Android screen sizes. |
| NFR-15 | Usability | Floor transitions and indoor navigation cues shall be clearly understandable to users. |
| NFR-18 | Reliability | If accessibility routing cannot be satisfied fully, the system shall inform the user clearly. |
| NFR-19 | Compatibility | The system shall support multi-floor indoor navigation and cross-building navigation within a single application flow. |

The system needs to be efficient, being able to quickly load the map and let users with the app without delays. The system should be useable and accessible allowing any user to use the app without problems. The system should also be reliable and secure to make sure sensitive information follows proper privacy rules. Finally, the system must be compatible for students with IOS or Android and for students at SGW or Loyola. The system needs to be able to support navigation between classes, indoor point of interests, multi-floor and cross-buildings. Routes and instructions need to be readable and clear. Google Calendar needs to be compatible with the app.

## Technical Constraints
| Constraint ID | Technical Constraint |
|--------------|----------------------|
| TC-1 | The application must support both iOS and Android platforms. |
| TC-2 | The system relies on external mapping and routing services (react-native-maps and Google Maps APIs). |
| TC-3 | Campus building data must be stored and maintained in a structured format with geographic coordinates. |
| TC-4 | Location-based features require explicit user permission to access device location. |
| TC-5 | The application must handle geographic data for both SGW and Loyola campuses within a single system. |
| TC-6 | Campus floor building data must be stored and maintained in a structured format. |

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

The Campus Guide app follows a **layered, component-driven architecture** optimized for mobile UX and location-based features. Presentation is implemented with React Native and Expo, with reusable UI components keeping the UI thin and focused on rendering. App-scoped state and orchestration are handled by React Context providers, such as `DirectionsContext.tsx` and `IndoorMapContext.tsx`, enabling multiple components to react to state changes without prop drilling. 

Key architectural components include:
- **Navigation Engine**: Handles both outdoor (Google Routes API) and indoor (custom Dijkstra-based) routing.
- **Service Layer**: Stateless facades (e.g., `directionsService.ts`, `indoorGraphService.ts`) encapsulate complex logic and API interactions.
- **Reactive State**: Context Providers manage global application state, from user location to active navigation paths.
- **Platform Abstraction**: Custom hooks (e.g., `useUserLocation.ts`, `useBuildingPolygons.ts`) wrap platform-specific APIs into React-idiomatic interfaces.

This architecture emphasizes **composition over inheritance**, clear separation of concerns, and extensibility, allowing features such as indoor navigation, shuttle bus tracking, or calendar integration to be integrated seamlessly.

## 4.2 Domain Model

![alt](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/docs/Domain_Model.png)

## 4.3 Component Diagram

![alt](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/docs/Component_Diagram.png)

## 4.4 Class Diagram

![alt](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/docs/class_diagram.svg)

## 4.5 Design Patterns

This section outlines the main architectural and design patterns used in the codebase. These patterns were chosen to ensure the system remains **modular, maintainable, and scalable**.

---

### 1. Context + Observer (Publisher–Subscriber)

**Where**
- `app/context/DirectionsContext.tsx`: Manages outdoor routing state.
- `app/context/IndoorMapContext.tsx`: Orchestrates indoor navigation, floor selection, and room highlighting.

**Why**  
React Context combined with custom hooks acts as an observable state source. Components subscribe to state changes by calling hooks such as `useDirections()` or `useIndoorMap()`.

**Benefit**: This pattern is crucial for mobile UIs where multiple UI layers (e.g., Search Bar, Map Markers, Routing Overlays) must stay synchronized with a single source of truth without complex prop-drilling.

---

### 2. Service / Facade

**Where**
- `app/services/directionsService.ts`: Facade for Google Routes API and cross-campus shuttle logic.
- `app/services/indoorGraphService.ts`: Logic for building navigation graphs from GeoJSON data.
- `app/services/indoorPathService.ts`: Implementation of Dijkstra's algorithm for indoor routing.

**Why**  
Services encapsulate external API calls, complex data transformations (like haversine distance or polyline decoding), and non-UI business logic.

**Benefit**: By treating services as **stateless facades**, we keep Contexts and Components focused on state management and rendering. This makes the core logic easier to unit test in isolation from the React lifecycle.

---

### 3. Custom Hooks as Adapters / Specialized Controllers

**Where**
- `app/hooks/useUserLocation.ts`: Adapts `expo-location` into the app's coordinate system.
- `app/hooks/useBuildingPolygons.ts`: Adapts Overpass API data for map rendering.

**Why**  
Custom hooks adapt external libraries and platform APIs into the app’s internal data models.

**Benefit**: They encapsulate side effects (like permissions and subscription cleanup) and handle loading/error states in a reusable, declarative way, keeping components clean.

---

### 4. Provider as a Singleton-like Registry

**Where**
- `app/(tabs)/_layout.tsx`: Wraps the application in `DirectionsProvider` and `IndoorMapProvider`.

**Why**  
Each Provider is instantiated once per app lifecycle, effectively acting like a **singleton** within the React component tree.

**Benefit**: Guarantees a single, consistent state for global features (like the current active route) while adhering to React's unidirectional data flow.

---

### 5. MVC (Model-View-Controller) Separation

**Where**
- **Model**: `app/types/*`, `constants/buildings.json` (Data definitions and static data).
- **View**: `app/components/*` (Stateless UI components like `MapView`, `IndoorMapView`).
- **Controller**: `app/context/*` (Contexts acting as controllers that orchestrate state and services).

**Why**  
This separation guides where logic should live. If it’s about "how it looks," it's a Component. If it's "how it changes," it's a Context. If it's "what it is," it's a Type or Constant.

**Benefit**: Significant improvement in testability and readability, as responsibilities are clearly demarcated.

---

### 6. Repository Pattern (Data Abstraction)

**Where**
- `constants/buildings.ts`, `constants/buildings.json`
- `constants/indoorData/*.json`: Local storage for building GeoJSON.

**Why**  
These act as centralized data sources. For indoor navigation, the app "queries" these local JSON files through helper functions.

**Benefit**: Decouples the application logic from the underlying storage format (local JSON vs. remote database).

---

### 7. Strategy Pattern (Behavioral Mapping)

**Where**
- `app/services/directionsService.ts` (`modeMapping`): Maps UI transportation modes to API travel modes.
- `app/services/indoorGraphService.ts`: Different cost penalties for Elevators vs. Staircases during pathfinding.

**Why**  
Determines routing behavior dynamically based on the user's selection or the environment.

**Benefit**: Adding new transportation methods or routing constraints (e.g., "accessible route only") is as simple as adding a new strategy mapping.

---

### 8. Composition over Inheritance

**Where**
- `app/components/MapView.tsx` and `app/components/IndoorMapView.tsx`: Composed of multiple specialized sub-components like `Marker`, `Polyline`, and `Polygon`.

**Why**  
Complex UI screens are built by composing small, focused functional components.

**Benefit**: Highly flexible UI. We can easily toggle navigation overlays or building details based on the application state without complex class hierarchies.

## 4.6 Potential Future Design Patterns

To further improve the scalability and maintainability of the project, the following design patterns are recommended for future implementation:

| Pattern                        | Application Area       | Benefit                                                                 |
| ------------------------------ | ---------------------- | ----------------------------------------------------------------------- |
| State Machine (FSM)             | Navigation Flow & Auth | Eliminates impossible UI states and simplifies complex transitions (Outdoor ↔ Indoor). |
| Strategy                        | Multi-modal Routing    | Decouples specific routing logic (Google API, Shuttle, Dijkstra) from the core state. |
| Factory                         | Map Markers & POIs     | Centralizes the creation and styling of diverse map elements (Rooms, Buildings, Stops). |
| Chain of Responsibility         | Location Resolution    | Sequentially searches through local DBs before falling back to external APIs. |
| Proxy                           | Data Caching           | Enhances performance and offline support for GeoJSON and Map data. |

Additionally, some **React Native specific** patterns to maintain include:
- **Atomic Components**: Maintaining the modular and reusable nature of components.
- **Stateful/Stateless Separation**: Keeping components clean and functional by separating state management.
- **Container/Presentation Component Separation**: Ensuring that containers handle logic and presentation components focus purely on rendering.

## 4.7 External Libraries

This section lists the major libraries, frameworks, and external APIs used (or planned) in the app and their purpose.

---

### 1. Core UI & Frameworks
- **React / React Native**
  - **Role**: Core UI framework and component model.
  - **Where**: All components under `app/components/*` and pages under `app/(tabs)/*`.
  - **Comparative Choice**: Chosen over **Swift** (iOS) and **Kotlin** (Android) because **React Native** allows for a **single codebase** to support both platforms, significantly reducing development time and maintenance overhead. Compared to native development, React Native ensures faster updates and cross-platform compatibility with minimal effort. We also avoided frameworks like **Zamarin** and **Flutter** due to their additional complexity or lack of deep integration with the platform's native ecosystem. The team was more familiar with JavaScript-based environments, making **React Native** a natural choice for leveraging existing skills and achieving optimal productivity.
  
- **Expo**
  - **Role**: Development and runtime platform (builds, permissions, managed workflow).
  - **Where**: `app.json`, usage of `expo-location`, `expo-router`, and other Expo APIs.
  - **Comparative Choice**: Chosen over raw React Native for its **managed workflow** that simplifies **build configuration** and **environment setup**. **Expo** allows the team to avoid complex native code configurations, which are common in a traditional React Native setup. With Expo’s rich suite of APIs (e.g., **expo-location** for geolocation), the team can focus on building features instead of dealing with low-level configuration, speeding up development and reducing the risk of errors.

- **TypeScript**
  - **Role**: Static typing, interfaces, and type safety.
  - **Where**: `app/types/*`, `constants/*`.
  - **Comparative Choice**: **TypeScript** was preferred over **JavaScript** for its **type safety** and improved developer experience. By using TypeScript, the team can avoid common pitfalls of dynamic typing and catch errors early in the development process, leading to more reliable and maintainable code. **TypeScript** enhances **code readability** and **collaboration** by providing clear contracts between components, services, and contexts. This decision was driven by the team’s experience with **TypeScript** in other projects and the added benefits of scalability in larger codebases.

---

### 2. Maps & Location
- **react-native-maps**
  - Role: Map rendering (MapView, Marker, Polygon, Polyline)
  - Where: `app/components/MapView.tsx`
  - **Comparative Choice**: Selected over *Mapbox GL* or *Google Maps SDK*. Benefits from seamless integration with the Expo managed workflow and provides a robust, free baseline for multiple platforms (iOS/Android) without the complex setup of binary dependencies.
  
- **expo-location**
  - Role: Geolocation permissions and tracking
  - Where: `app/hooks/useUserLocation.ts`
  - **Comparative Choice**: Chosen over *react-native-geolocation-service*. It provides a unified, cross-platform API that handles system-level permissions and background tracking out of the box, which is essential for Expo-based environments.
  
- **Google Maps Routes API v2** (external)
  - Role: Primary routing and directions provider
  - Where: `app/services/directionsService.ts`
  - Note: Requires `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` in environment
  - **Comparative Choice**: Transitioned to *v2* over the legacy *Directions API (v1)* and *Mapbox Directions*. v2 offers a modernized REST interface with field masks for payload optimization and superior support for multimodal routing (walking, driving, transit).
  
- **@googlemaps/polyline-codec**
  - Role: Decodes encoded polyline strings from Google Routes API into coordinate arrays.
  - Where: `app/services/directionsService.ts`

- **Overpass API (OpenStreetMap)** (external)
  - Role: Building polygons and POI data source
  - Where: `app/hooks/useBuildingPolygons.ts`
  - **Comparative Choice**: Selected over *Google Places API* for geometry data. Overpass allows for precise retrieval of building footprints (polygons), which is critical for our indoor navigation graph and 3D-like map overlays, data that is not readily available via traditional search APIs.

---

### 3. Planned APIs
- **Google Places API**
  - Role: Additional POI data
  - Where: Potential `POIService`
  
- **Google Calendar API & OAuth 2.0**
  - Role: Calendar sync, user events, and classroom directions
  - Where: Potential `CalendarService`

---

### 4. Routing & Navigation
- **expo-router**
  - Role: App routing and tab layouts
  - Where: `app/(tabs)/_layout.tsx`, `app/(tabs)/index.tsx`, `(tabs)/two.tsx`

---

### 5. UI Helpers
- **@expo/vector-icons**
  - Role: Icons in UI (Ionicons used in headers, navigation, etc.)
  - Where: `app/components/*` (Header, BottomNav, DirectionsHeader)

---

### 6. Testing & Automation
- **Jest & @testing-library/react-native**
  - Role: Unit and component testing
  - Where: Tests under `app/components/__tests__`, `app/hooks/__tests__`, `app/context/__tests__`
  
- **Maestro**
  - Role: End-to-end test automation (UI flows, integration scenarios)
  - Where: Test scripts under `.maestro/*`
  - **Comparative Choice**: Preferred over *Appium* or *Detox*. Maestro's YAML-based syntax and lack of flaky "flakiness hunters" (like ID-based waits) make it significantly faster for the team to write and maintain mobile E2E flows compared to traditional Selenium-based alternatives.

## 4.8 Software Architecture Implementation Evolution

This section documents how the architectural design patterns outlined in Section 4.5 were implemented in the source code and evolved over time as new requirements emerged.

### 1. Context + Observer Pattern

| Commit SHA | Date       | Files Modified                       | Description of Change                                                                 |
|------------|------------|-------------------------------------|--------------------------------------------------------------------------------------|
| [f1f83e1](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/f1f83e15e8f38f865b0c8f1cd2370920b4a485e6)     | 2025-02-20 | `app/context/IndoorMapContext.tsx` | Added `IndoorMapProvider` and `IndoorMapContext` to manage indoor navigation state. Implements Context + Observer pattern: components can subscribe to selected building, floor, search, and highlighted room state without prop drilling. Provides reactive, centralized control for indoor map features. |
| [5431011](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/5431011c6e2848ef7f0d19572172f17d21654a52)    | 2025-03-02 | `campus-guide/app/context/IndoorMapContext.tsx`        | Extended IndoorMapContext to support multi-point navigation: added startRoomRef, destinationRoomRef, separate search queries and error states, and corresponding functions (searchStartRoom, searchDestinationRoom, clearStartRoom, clearDestinationRoom). Demonstrates evolution of Context + Observer pattern to handle multiple independent search states while keeping a single source of truth. |

**Notes:** These changes extended the Observer pattern by allowing more UI layers to react to indoor map state changes dynamically.

---

### 2. Service / Facade Pattern

| Commit SHA | Date       | Files Modified                     | Description of Change                                                                 |
|------------|------------|-----------------------------------|--------------------------------------------------------------------------------------|
| [8d21e03](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/8d21e03eaf1ae8458b574d26c751b53ad227fe2b) | 2026-03-02 | `campus-guide/app/services/indoorGraphService.ts` | Added IndoorGraph service to build a navigation graph from IndoorGeoJSON. Abstracts rooms, waypoints, elevators, staircases, and weighted edges for indoor navigation and pathfinding. Provides a clean API for routing components without exposing graph construction details.|

**Notes:** These commits show how services evolved to handle more complex business logic while keeping Contexts and Components decoupled.

---

### 3. Repository / Data Abstraction

| Commit SHA | Date       | Files Modified                        | Description of Change                                                           |
|------------|------------|--------------------------------------|--------------------------------------------------------------------------------|
| [760386f](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/760386f35bf9afe9a1b54eeae53380133932f2cc)     | 2026-02-11 | `campus-guide/constants/weekday.ts` | Abstracted weekday into it's own enum type rather than hardcoding it |
| [376d79d](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/376d79d5ed4b9d62820e6cbe4a0fd0ed59fd7836)     | 2026-02-15 | `campus-guide/app/utils/shuttleHours.ts` | Moved canonical Hall–Loyola shuttle route (coordinates, distance, duration) into a dedicated file for centralized access and data abstraction. |
| [f1f83e1](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/f1f83e15e8f38f865b0c8f1cd2370920b4a485e6) | 2026-02-20 | `campus-guide/app/types/indoorMap.ts` | Added `IndoorFeature`, `IndoorGeoJSON`, and `IndoorBuildingConfig` interfaces. Abstracts indoor map data into typed contracts, enabling type-safe access to building floors, features, and coordinates. Supports repository and Context layers.|
| [be4968d](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/be4968d0a11a242401cadd68e63d776ff6d02dba) | 2026-02-22 | `campus-guide/constants/shuttleSchedule.ts` | Extracted shuttle operating hours into `SHUTTLE_SERVICE_HOURS` constant. Decouples schedule data from logic in `isWithinShuttleHours()` and centralizes shuttle service configuration for maintainability and extensibility. |
| [3fec569](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/3fec5690582ccbdf262ed52c47ffd80cb32cb988#diff-2901031a6392860857c3a9436b517674d0112c29fc38d3e29a670767f6991b69R37) | 2026-03-03 | `campus-guide/app/components/IndoorMapView.tsx` | Refactored room rendering styles by extracting hardcoded style objects into named constants (ROOM_STYLE_START, ROOM_STYLE_DESTINATION, ROOM_STYLE_HIGHLIGHTED, ROOM_STYLE_DEFAULT). Improves readability and maintainability by avoiding repeated inline styling values. |

**Notes:** Illustrates the decoupling of application logic from configuration and data definitions, improving maintainability and enabling easier extension of application features.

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

### Persona 5: Jordan — The Student with Mobility Impairment  

- **Age:** 20  
- **Program:** Psychology (Second year)  
- **Tech Comfort:** High  
- **Primary Device:** iPhone  

#### Bio  
Jordan uses a wheelchair due to a spinal cord injury. He is highly independent but faces daily challenges when moving between classes located in older campus buildings that aren’t always fully accessible. Jordan relies heavily on technology to plan routes and avoid facing unexpected barriers.  

#### Goals  
- Move across campus efficiently using accessible paths  
- Avoid stairs, steep inclines, and heavy doors  
- Quickly identify elevators and accessible entrances  

#### Frustrations  
- Maps that don’t include accessibility details  
- Routes with unexpected stairs or blocked elevators  
- Time lost rerouting when accessibility obstacles appear  

#### Needs  
- Accessibility-aware route planning  
- Real-time updates on elevator/lift outages  
- Visual indicators of accessible entrances and ramps  

#### Quote  
> “If I can trust the app to get me where I need to go without stairs or surprises, I’ll finally relax about getting to class on time.”  

#### Design Implications  
- Accessibility filters (e.g., “wheelchair-friendly route”)  
- Routing algorithm that prioritizes ramps and elevators  
- Clear visual cues for accessible infrastructure  

---
### Persona 6: Noor — The Student with Visual Impairment  

- **Age:** 23  
- **Program:** Political Science (Third year)  
- **Tech Comfort:** High  
- **Primary Device:** Android phone with screen reader  

#### Bio  
Noor has low vision and uses a screen reader and voice control to navigate apps. They are familiar with assistive technologies and expect apps to be accessible by default. Noor frequently uses navigation apps for outdoor travel but finds indoor navigation on campus difficult due to poor audio support.  

#### Goals  
- Access navigation through voice and audio feedback  
- Understand building layouts through audio cues  
- Navigate confidently indoors without needing visual input  

#### Frustrations  
- Poor screen reader compatibility  
- Small touch targets and unlabeled map icons  
- Visual-only instructions like “turn left at the statue”  

#### Needs  
- Full screen reader support  
- Text-to-speech navigation and audio cues  
- Large contrast-friendly text sizes and scalable UI  

#### Quote  
> “I don’t need to see the map — I need the app to talk me through it clearly and consistently.”  

#### Design Implications  
- WCAG-compliant design with ARIA labels for all UI elements  
- Audio navigation mode (spoken turn-by-turn)  
- Adjustable font size and high-contrast themes  
- Reduced visual clutter and focus order optimized for screen readers


---

## 5.2 Equity

We will design the app with the goal of ensuring that users with physical disabilities, sensory needs, cognitive preferences, cultural backgrounds and device constraints can navigate the two campuses effectively and independently. 

The app clearly specifies the accessibility status of each building, indicating if a building is accessible, if there is ramp for wheelchairs and if there are elevators. Icons will be added for users to quickly see the accessibility status.

The app addresses equity for users who experience difficulty reading or cognitive overload. Language on the app is kept simple and icons are used when possible.

To support users who are color-blind, the app avoids relying on color alone to express meaning. Accessibility indicators are reinforced using icons, labels and in text in addition to color coding.

To support users who are deaf or have hearing difficulties, the app does not depend on audio cues to communicate with users. All critical content is provided visually. We will use text-based directions , instructions and notifications with symbols to indicate each type.

The app is designed for all user such as current students and professors, but also for new users who are unfamiliar with both campuses. Directions indicate exactly where, to go. Every building lists the departments and services associated to them and gives an overview and sometimes a historical context behind the building.

The app is built for IOS users and Android users.


---

## 5.3 Mockups

Link to figma with all flows and enhanced screens:

https://www.figma.com/proto/Op8nyABW6RITflIvGWhaNt/SOEN390?node-id=29-21&p=f&t=KgAB3wsHLzlRtqSL-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=29%3A21&show-proto-sidebar=1

https://www.figma.com/design/Op8nyABW6RITflIvGWhaNt/SOEN390?node-id=0-1&t=JnBptqD30nTM9SSH-1

(Include screen mockups or wireframes:  
- 
### Sprint 1
<img width="1327" height="1157" alt="image" src="https://github.com/user-attachments/assets/6c009b71-9995-4f77-ba7e-23ae52e3bc41" />

### US 1.2
<img width="549" height="486" alt="image" src="https://github.com/user-attachments/assets/f76d7021-e5e8-4d16-99f3-020804bfeff2" />

### US 1.3
<img width="576" height="484" alt="image" src="https://github.com/user-attachments/assets/46abfb48-bb24-49a7-8a90-d6a967bbbfb3" />

### US 1.4
<img width="518" height="1135" alt="US 1 4" src="https://github.com/user-attachments/assets/fa1cb12a-7f44-4afb-9378-2a453d57e7b9" />

### US 1.5
<img width="580" height="484" alt="image" src="https://github.com/user-attachments/assets/e79a8389-97fb-4522-96bc-7a7ca62731f4" />

### US 1.5
More Information page 
<img width="500" height="1135" alt="US 1 5" src="https://github.com/user-attachments/assets/a85d73c3-358d-4a87-91b1-51c7cd092970" />

### Sprint 2
### US 2.1 - 2.3
<img width="477" height="484" alt="image" src="https://github.com/user-attachments/assets/d283309c-173c-44f0-a591-b776a33f5edd" />

### US 2.4
<img width="566" height="486" alt="image" src="https://github.com/user-attachments/assets/074ab8e0-f116-4ad9-9817-83ee33f895b4" />

### US 2.5 
<img width="554" height="447" alt="image" src="https://github.com/user-attachments/assets/e2b23c91-0d3a-4298-bec5-a3efbcbae4de" />

### US 2.6
<img width="701" height="496" alt="image" src="https://github.com/user-attachments/assets/956c153b-6a2d-42e4-a456-024b371bbd24" />

### Sprint 4
<img width="457" height="487" alt="image" src="https://github.com/user-attachments/assets/dc3517d6-b775-433b-801d-a176e148a14b" />

### Sprint 4
<img width="1473" height="1288" alt="image" src="https://github.com/user-attachments/assets/908f904f-739b-4d17-b048-348e45f61bb7" />

### Sprint 5
<img width="575" height="493" alt="image" src="https://github.com/user-attachments/assets/0e7126e0-63f8-4a8f-8250-53be84d74531" />
<img width="613" height="499" alt="image" src="https://github.com/user-attachments/assets/eda8d338-b572-49cc-bf9f-f7ba81081332" />
<img width="564" height="490" alt="image" src="https://github.com/user-attachments/assets/ff98af5e-cfc9-4d44-96df-d4eaee443273" />

### Sprint 6
<img width="646" height="511" alt="image" src="https://github.com/user-attachments/assets/3d29f6a5-d74b-4857-abbb-eca2e0abf160" />



---

# 6. Testing Plan & Report

## 6.1 Unit Testing

### Overview

Unit testing ensures that all critical components of the **Campus Guide** application
which include the navigation engine, map rendering, and data fetching modules
functions correctly and reliably across different environments.

All tests follow the **Arrange–Act–Assert (AAA)** pattern:
1. **Arrange** : set up test data, mocks, and render the component or hook.  
2. **Act** : perform the user interaction or invoke the function under test.  
3. **Assert** : verify that the output, state, or side effects match expectations.

Th tests uses Jest as the test runner with @testing-library/react-native for component testing.
We also use jest.fn(), jest.mock(), and jest.spyOn() for mocking dependencies.
Other testing tools are also used such as renderHook for testing custom React hooks in isolation, waitFor, act, and fireEvent for async interactions and user event simulation and AsyncStorage mock via @react-native-async-storage/async-storage.

The relevant units to test on in the code are service functions, custom hooks, React components and context providers.

---

### Mocking Strategy

To isolate unit tests from platform-specific or network-dependent behavior,  
external dependencies are mocked in `jest.setup.js`.

### What can not be covered

For MapView, the native MapView, Polyline, Marker, and Polygon components render on native layers and cannot be meaningfully asserted through the React Native test renderer. They are mocked to plain View/TouchableOpacity elements so surrounding logic can be verified.
For IndoorMapView map interactions, we have the same constraint: map tap events and camera animations on the native MapView layer cannot be triggered in Jest. Polygon press is exercised through the mock's onPress prop. For Google Sign-In OAuth, @react-native-google-signin/google-signin requires an actual device and actual Google credentials. The service functions had to be tested with mocked return values covering success and cancellations so OAuth redirect couldn't be automated. For PostHog session replay and surveys, these fire on device and depend on PostHog's SDK internals. They are tested only at the posthog.capture call level. Finally, layout files, prebuilt react-native files and styling files are excluded as they do not bring real information on the tests or can't be tested without being mocked such as expo-router's stack and tab transitions, therefore these files have a coverage of 0%.

---

### Continuous Integration

All unit tests are automatically executed via **GitHub Actions** on every push and pull request.

```yaml
- name: Run Tests
  working-directory: campus-guide
  run: npm test -- --coverage

- name: Upload coverage reports to Codecov
  uses: codecov/codecov-action@v4
```

Coverage data is uploaded to **Codecov** after each run to track and visualize  
line, branch, and function coverage trends across the codebase.


<img width="1364" height="743" alt="Screenshot 2026-03-08 at 9 03 10 PM" src="https://github.com/user-attachments/assets/2fef85e8-60eb-4cbd-93c6-b0b912f761e6" />

<img width="1326" height="818" alt="Screenshot 2026-03-08 at 9 13 38 PM" src="https://github.com/user-attachments/assets/6254890d-624c-48af-b882-bee16d9afd18" />
<img width="1315" height="785" alt="Screenshot 2026-03-08 at 9 14 02 PM" src="https://github.com/user-attachments/assets/e36c2a26-da54-4087-891f-0448f881e215" />
<img width="1296" height="427" alt="Screenshot 2026-03-08 at 9 14 19 PM" src="https://github.com/user-attachments/assets/fa250d17-fef7-435e-bad6-13afed197394" />

Release 3:
<img width="1296" height="427" alt="image" src="https://github.com/user-attachments/assets/20e44ab5-031f-423b-a855-415b641da7f0" />
<img width="1296" height="427" alt="image" src="https://github.com/user-attachments/assets/bb68bc2f-4b0d-4345-98c1-44e14cfd4680" />
<img width="1296" height="427" alt="image" src="https://github.com/user-attachments/assets/a5eb602d-1475-4dab-880a-987d922eb1f1" />
<img width="1296" height="427" alt="image" src="https://github.com/user-attachments/assets/b78045e7-9d95-4130-bbb7-084547a530f3" />
<img width="1296" height="427" alt="image" src="https://github.com/user-attachments/assets/55f368ed-2ae6-49f0-9884-3b968ad19e40" />



## 6.2 Test Code Coverage

Code coverage is measured using Codecov in combination with the Jest test suite. The team established a coverage target of 80% for both the overall project and individual patch changes, as defined in the .codecov.yml configuration.
The detailed coverage report showing line coverage, statement coverage, function coverage, branch coverage is created using jest and includes every file from our project. We are well above are target of 80%. Our code coverage contains some files with 0% as these files are layout/routing files and entry point/config files.

<img width="827" height="825" alt="Screenshot 2026-03-08 at 9 09 25 PM" src="https://github.com/user-attachments/assets/6f1140e7-f73f-4d94-a763-40cd50a294cd" />
<img width="772" height="93" alt="Screenshot 2026-03-08 at 9 09 36 PM" src="https://github.com/user-attachments/assets/5fab4876-4dbf-4ea1-900c-f5c748e3084f" />

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/f95b06a1-98d2-44d6-921c-fac7f11ce91f" />

Release 3: 
<img width="827" height="825" alt="image" src="https://github.com/user-attachments/assets/06cd78a6-53e1-484f-9676-5fc2ab462bef" />
<img width="827" height="825" alt="image" src="https://github.com/user-attachments/assets/628294ec-3c4e-4d8a-bc88-ef09c56c5371" />



Coverage reports are generated automatically by Jest, capturing metrics for all business logic, navigation components, data fetching modules, and utility functions. The reports are uploaded to Codecov, allowing both the team and CI pipelines to track progress toward the coverage goal.

## 6.3 Acceptance Testing

User acceptance criteria define the conditions that must be satisfied for each feature to be considered complete and ready for deployment. All acceptance criteria are documented within their respective user story issues on GitHub, written in Given-When-Then format to ensure clear, testable specifications that validate functionality against real-world Concordia campus navigation scenarios.

### Acceptance Criteria Structure

Each user story includes acceptance criteria structured as:

Scenario: [Scenario Name]  
- **Given** [initial context or precondition]  
- **When** [action or event occurs]  
- **Then** [expected observable outcome]  
- **And** [additional expected outcomes, if applicable]

This format ensures that:
- Observable behaviors align with end-user expectations  
- Features function correctly in actual campus navigation contexts  
- Clear success conditions exist for story completion  

### Sample Test Cases for Real-World Campus Scenarios

The following test cases validate the application against authentic Concordia student use cases. Each scenario references the corresponding GitHub user story where full acceptance criteria are documented.


### Epic 1: Campus Map Display

Scenario: New Student Exploring Campus

Related User Stories: Epic #1 – Campus Map Display, US 1.1 – Dual Campus Maps, US 1.2 – Campus Toggle, US 1.5 – Building Information Display

Context: First-year student unfamiliar with campus layout needs to locate their classroom and explore both campuses.

Test Case: Default campus on launch
- **Given** the student opens the Campus Guide app for the first time  
- **When** the Map screen is displayed  
- **Then** the active campus is "SGW Campus"  
- **And** both "SGW Campus" and "Loyola Campus" toggle buttons are visible  

Test Case: View building information
- **Given** the student is viewing SGW Campus  
- **When** they tap on a building marker (e.g., "H" building)  
- **Then** the building information card displays the full name ("Henry F. Hall Building")  
- **And** the card shows "SGW Campus" as the campus location  
- **And** additional information about the building is displayed  
- **And** a "Get Directions" button is available  
- **And** the student can close the card and explore other buildings  

Test Case: Switch between campuses
- **Given** the student is viewing SGW Campus buildings  
- **When** they tap "Loyola Campus" button  
- **Then** the map transitions to display Loyola Campus  
- **And** building markers update to show Loyola buildings  
- **When** they tap on a Loyola building marker  
- **Then** the building details show "Loyola Campus"  
- **And** the building details do not show "SGW Campus"  

Test Case: Only one campus active at a time
- **Given** the user selects "SGW Campus"  
- **When** the user opens a building on the map  
- **Then** the building details show "SGW Campus"  
- **And** the building details do not show "Loyola Campus"  
- **Given** the user then selects "Loyola Campus"  
- **When** the user opens a building on the map  
- **Then** the building details show "Loyola Campus"  
- **And** the building details do not show "SGW Campus"  

### Epic 2: Campus Navigation

Scenario: Planning Route with Preferred Transportation

Related User Stories: Epic #2 – Campus Navigation, US 2.1 – Building Selection, US 2.5 – Transport Mode Selection

Context: Student needs to travel from Henry F. Hall Building to John Molson Building and wants to compare different transportation options.

Test Case: Select start and destination buildings
- **Given** the student is on the Directions page  
- **When** they tap "Start location" and search for "Henry F. Hall Building"  
- **And** they tap "Destination" and search for "John Molson Building"  
- **Then** both buildings are set as start and destination respectively  
- **And** a default route is displayed on the map  

Test Case: Compare transportation modes
- **Given** directions are displayed  
- **When** the student selects "Walk" mode  
- **Then** the route updates to show pedestrian pathways  
- **When** the student selects "Car" mode  
- **Then** the route updates to show vehicle roads  
- **When** the student selects "Public Transit" mode  
- **Then** the route updates to show public transportation routes 
 
### Epic 3: Indoor Navigation

Scenario: Locating a Room on the Indoor Map

Related User Stories: US 3.1 – Locate Rooms Indoors

Context: A student needs to find a specific room inside Henry F. Hall Building using the indoor map search feature, and the system must highlight the correct room or handles exceptions.

Test Case: Display Correct Room

- **Given** the student is on the Indoor navigation screen
- **When** they enter "H-813" in the Start room field and press enter
- **Then** room H813 is highlighted on the indoor map
- **And** floor 8 is automatically selected

Test Case: Handle Invalid Room

- **Given** the student is on the Indoor navigation screen
- **When** they enter an invalid identifier "H2222" in the Start room field and press enter
- **Then** "Room not found" is displayed
- **And** no room is highlighted on the map


Scenario: Getting Directions Between Two Indoor Rooms

Related User Stories: US 3.2 – Indoor Directions

Context: A student wants to navigate from room H-813 to room H-827 within Henry F. Hall Building and needs the shortest path to be calculated and displayed.

Test Case: Valid Path Calculation

- **Given** the student is on the Indoor navigation screen
- **When** they enter "H-813" as the Start room and "H-827" as the Destination room
- **Then** a valid path is returned
- **And** the route is displayed on the indoor map

Test Case: Same Start and Destination

- **Given** the student is on the Indoor navigation screen
- **When** the same room is entered as both the Start and Destination
- **Then** no movement path is returned
- **And** the student remains at the same location

Scenario: Routing with Accessibility Mode

Related User Stories: US 3.3 – Accessible Indoor Directions

Context: A student with mobility constraints wants to navigate from floor 8 to floor 9 inside Henry F. Hall Building without using stairs, relying on elevators instead.

Test Case: Accessibility Mode Enabled

- **Given** the student is on the Indoor navigation screen
- **And** the Accessible Route toggle is OFF
- **When** the student enables Accessible Route
- **Then** the toggle switches to ON
- **And** when a route is generated between H-813 and H-920
- **Then** the path does not include any staircase segments
- **And** the route uses elevator transitions between floors

Test Case: Accessibility Mode Disabled

- **Given** the student is on the Indoor navigation screen
- **And** the Accessible Route toggle is OFF
- **When** a route is generated between H-813 and H-920
- **Then** the path includes staircase segments as part of the route

Scenario: Viewing Indoor Points of Interest

Related User Stories: US 3.4 – Indoor Points of Interest

Context: A student browsing the indoor map of Henry F. Hall Building wants to see all points of interest (restrooms, elevators, water fountains, vending machine, eating areas, and fire extinguishers) on a given floor, and be able to hide them when not needed.

Test Case: POIs Render Correctly When Enabled

- **Given** the student is on the Indoor navigation screen on floor 8
- **When** Indoor POIs are enabled
- **Then** all POI types are displayed on the map
- **And** the Indoor POIs toggle shows "ON"

Test Case: POIs Hidden When Disabled

- **Given** Indoor POIs are currently enabled on the indoor map
- **When** the student disables the Indoor POIs toggle
- **Then** no POIs are displayed on the map
- **And** the Indoor POIs toggle shows "OFF"

Scenario: Navigating Between Different Floors

Related User Stories: US 3.5 – Multi-Floor Indoor Directions

Context: A student needs to move from room H-813 on floor 8 to room H-920 on floor 9 within Henry F. Hall Building, needing a floor transition as part of the route.

Test Case: Same-Floor Route

- **Given** the student is on the Indoor navigation screen
- **When** the Start and Destination rooms are on the same floor
- **Then** no floor transition is included in the route
- **And** the route is displayed within a single floor view

Test Case: Cross-Floor Route

- **Given** the student is on the Indoor navigation screen
- **When** they enter "H-813" as the Start room (floor 8) and "H-920" as the Destination room (floor 9)
- **Then** a valid route is displayed
- **And** the route includes at least one floor transition
- **And** the directions reference a floor change

Scenario: Navigating Between Rooms in Different Buildings

Related User Stories: US 3.6 – Cross-Building Navigation

Context: A student needs to travel from room H-813 in Henry F. Hall Building to a room in John Molson Building. Since these are separate buildings, the app must detect this and provide a combined indoor-outdoor-indoor route instead of returning no path.

Test Case: Cross-Building Detection

- **Given** the student is on the Indoor navigation screen
- **When** they enter "H-813" as the Start room (Hall Building)
- **And** a room in John Molson Building as the Destination
- **Then** the app routes the cross-building navigation

Test Case: Multi-Segment Route

- **Given** cross-building navigation is required between Hall Building and John Molson Building
- **When** the route is generated
- **Then** the system provides steps to exit the starting building
- **And** walk outdoors to the destination building
- **And** navigate inside the destination building to the target room

### Epic 4: Directions to My Next Class

Scenario: Connecting to Google Calendar

Related User Stories: US 4.1 – Connect to Google Calendar

Context: A user wants to connect their Google Calendar so that the app can access their class or personal schedule for navigation purposes.

Test Case: Connect Calendar Successfully

- **Given** the user is not connected to Google Calendar
- **When** the user initiates calendar connection
- **Then** Google authentication is completed successfully
- **And** the app gains access to the user's calendar

Scenario: Selecting a Calendar

Related User Stories: US 4.2 – Select a Calendar

Context: A user wants to choose which calendar (personal or school) the app should use when detecting upcoming classes.

Test Case: View Available Calendars

- **Given** multiple calendars exist in the user's account
- **When** the calendar selection screen is opened
- **Then** all available calendars are listed

Test Case: Save Calendar Selection

- **Given** a calendar is selected
- **When** the user confirms selection
- **Then** the app uses that calendar for class detection

Scenario: Finding the Upcoming Classroom Location

Related User Stories: US 4.3 – Find Upcoming Classroom Location

Context: A student wants the app to detect their next class location from their calendar so they know where to go.

Test Case: Detect Next Class

- **Given** upcoming events exist in the selected calendar
- **When** the app checks for the next event
- **Then** the next chronological class is identified
- **And** the location is indicated

Scenario: Generating Directions to the Next Class

Related User Stories: US 4.4 – Generate Directions to Next Class

Context: A student wants directions to their next class generated automatically based on the current time so they can arrive on time.

Test Case: Generate Directions Automatically

- **Given** a next class is detected
- **When** the current time approaches class start
- **Then** directions are generated automatically

### Epic 5: Outdoor Points of Interest Discovery

Scenario: Viewing Nearby Outdoor Points of Interest

Related User Stories: US 5.1 – View Nearby Outdoor Points of Interest

Context: A user wants to see nearby outdoor points of interest such as restaurants and coffee shops so they can quickly find useful services around campus.

Test Case: Fetch Nearby Points of Interest

- **Given** location access is granted
- **When** the system retrieves nearby outdoor locations
- **Then** points of interest are fetched based on the nearest X locations or a configurable distance range

Test Case: Display Map Markers

- **Given** nearby outdoor points of interest are available
- **When** the map is displayed
- **Then** each valid outdoor location is shown as a marker on the map

Scenario: Getting Directions to an Outdoor Point of Interest

Related User Stories: US 5.2 – Get Directions to an Outdoor Point of Interest

Context: A student wants to get directions to a selected outdoor point of interest so they can easily navigate to it from their current location.

Test Case: Show Directions Option for Selected POI

- **Given** an outdoor point of interest is selected
- **When** the selection is made
- **Then** an option to view directions is provided

Test Case: Calculate Directions from Current Location

- **Given** a point of interest is selected and location access is available
- **When** the user requests directions
- **Then** directions are calculated from the user's current location

Test Case: Display Route on Map

- **Given** directions have been calculated
- **When** the route is shown
- **Then** the route is clearly displayed on the map

Test Case: Preserve Map Interactions

- **Given** directions are displayed
- **When** the user interacts with the map
- **Then** normal map interactions remain available

### Validation and Traceability

Acceptance criteria are validated through multiple stages:

1. GitHub Issue Integration: Each user story's complete acceptance criteria are maintained in their corresponding GitHub issue, creating direct traceability between requirements, implementation, and testing.

2. Manual Verification: Development team validates acceptance criteria during feature implementation and code review processes.

3. Automated Testing: Maestro end-to-end tests programmatically verify acceptance criteria through simulated user interactions on actual devices.


## 6.4 System/End-to-End Tests

End-to-End testing is implemented using [Maestro](https://docs.maestro.dev/) to validate complete user flows throughout the application. Each user story is tested and simulated by a separate Maestro test file, predicting user interactions across functional pages. Instructions to run automated UI tests are documented [here](https://github.com/Only-Raw-Data/soen390-only-raw-data?tab=readme-ov-file#end-to-end-testing-with-maestro).

Maestro uses a system of assertion. At each stage, it is possible to halt execution to await an element's load, or the appearance of a specific section. The framework allows us to interact with elements by referencing their id or their inner text content. Maestro is the best fit for our needs due to its cross-platform compatibility and its beginner-friendly YML syntax, as well as the ease of [integration with GitHub CI](https://github.com/marketplace/actions/maestro-test-action)

### Challenges
* **Emulator performance / latency** - running tests on emulators sometimes caused slower response times or timing issues
* **Network-dependent features** - features relying on live API calls could fail intermittently
* **Test maintenance** - updates to UI components sometimes break multiple end-to-end tests, requiring frequent updates to selectors or test scripts

Maestro allows us to cover both typical usage and edge cases, such as searching for non existent buildings with checks like `assertNotVisible`.

## 6.5 Usability testing

### 6.5.1 Metrics

To evaluate the usability of the Campus Guide app, we will conduct task-based testing where participants are asked to complete a series of specific actions that represent core app functionalities. Each participant will receive the same set of tasks (derived from our previously defined user epics/stories). Their interactions will be recorded and analyzed to assess how effectively the app supports these key user goals. The testing will also be utilized as ground for UI improvements and bug reporting. There will be a post-use feedback system to gain supplementary insight.

The following metrics will be used to measure usability:

| Metric | Description | Measurement |
|--------|-------------|------------------------|
| **Task Success Rate** | The percentage of participants who successfully complete each assigned task without assistance. A task is considered successful if the user reaches the intended destination or outcome. | Each task will be scored as success (1) or failure (0); the rate will be calculated as (successful completions / total participants) × 100%. |
| **Time on Task** | The duration (in seconds) each participant takes to complete a given task, measured from the moment they begin until the task is completed or abandoned. | Task completion times will be captured automatically via event tracking, with timestamps logged at task initiation and task completion. Average, minimum, and maximum times will be automatically calculated per task. |
| **Error Rate** | The number of mistakes, wrong turns, or mis-clicks participants make while attempting each task. This includes navigating to incorrect screens, tapping non-interactive elements, or misunderstanding instructions. | Errors will be counted manually during session replay analysis; the average number of errors per task will be reported. |
| **User Satisfaction** | Participants' subjective ratings of the app's ease of use and their overall experience after completing all tasks. | A post-test questionnaire based on a satisfaction-point scale system will be conducted by each sample user. An average satisfaction score will be calculated from their answers. |

These metrics were selected because they provide a balanced view of usability: task success measures effectiveness, time on task measures efficiency, error rate reveals friction points, and user satisfaction captures the subjective experience. Together, they will help identify specific areas where the app's interface and navigation can be improved.

Here is the original text preserved exactly as you wrote it, with only the comparison table added at the end.

### 6.5.2 Researched tools

#### UXCam Evaluation
We initially researched **UXCam**, a platform offering session recordings and heatmaps through their React Native library. However, UXCam requires **native modules**, meaning our app cannot run in Expo Go, our standard development environment. Implementing it would require custom development builds using EAS Build, adding a couple of hours of setup per developer and significant ongoing maintenance. This complexity outweighed the benefits that UXCam can offer for our basic usability testing needs.

#### Lookback SDK Evaluation
We then evaluated **Lookback's embedded SDK**. Investigation revealed critical limitations: the [react-native-lookback](https://github.com/spotify/react-native-lookback) library is **unmaintained** (last update 7 years ago) and, more importantly, is **iOS-only**. Since our Campus Guide app targets both Android and iOS users, and our team primarily develops on Android through Expo, an iOS-only solution was incompatible with our requirements.

#### Lyssna Evaluation 
Lyssna looked promising at first glance, but it turns out it doesn't actually integrate with a mobile app at all. It's a web-based platform, separate from everything else, designed for sharing prototype links or design files with users and gathering their input. Unfortunately, that's a no-go for us. We need to see how people actually use the Campus Guide app, not just a static prototype sitting somewhere else.

#### Smartlook Evaluation
Smartlook seemed promising, especially with its session recording and heatmap capabilities. However, we hit the same snag we did with UXCam. Its React Native SDK demands native modules, which means it won't work in Expo Go. That would force every developer to create a custom EAS build. That's a few hours of setup per person plus ongoing maintenance headaches we'd rather avoid. On top of that, Smartlook is really built for passive behavior tracking rather than structured usability testing, so even if the integration was simpler, it might not give us what we're actually looking for.

#### Firebase Analytics Evaluation 
Firebase is already widely used and plays nicely with Expo's managed workflow, so the integration side of things wasn't a concern. The issue is that it's fundamentally a numbers game. It shows you where users are abandoning a process, but it doesn't explain the "why" behind it. We can't glean the kind of qualitative data we need for usability testing, such as pinpointing user confusion or understanding their expectations. While it's a robust analytics platform, it's simply not the right tool for the job at hand.

#### Maze Evaluation 
Maze is a polished tool, but like Lyssna, it lives entirely outside the app. It's built around testing Figma prototypes with external participants, which works well for early-stage design validation but not for evaluating a live mobile app. Since we want to see how real users navigate the actual Campus Guide experience, an external prototype testing tool doesn't get us there.

#### PostHog Evaluation (Release 3 selection)
PostHog seemed to be the final element our analytics stack needed. It provides a React Native SDK that integrates seamlessly into Expo's managed workflow. No native modules are necessary, and there's no need for an EAS build; it's simply a matter of installing the package. More importantly, it captures exactly the kind of precision metrics the project calls for: time spent on each screen, time between user actions, interaction sequences, and custom events like task completions or errors. These are all logged automatically with timestamps, meaning we don't have to manually scrub through recordings to figure out how long someone spent on a screen. PostHog covers the quantitative side cleanly, and that's exactly what was missing from our original setup. There is also integrated session recording.

#### Lookback Participate + Google Forms (Release 2 selection)
**Lookback Participate** combined with **Google Forms** was our setup for Release 2. Lookback Participate is a mobile app that test users install on their own devices. They simply click a link, install the free application, and record their screen and voice while using our app normally. This approach requires **no code changes or library installation**, works for both iOS and Android, and captures qualitative data including think-aloud audio. Furthermore, Lookback Participate fulfills our metrics requirements by capturing task success rate, time per task (can be calculated) and error rate observation. We supplement this with **Google Forms** to collect organized satisfaction metrics that can be easily quantified and compared. This combination provides comprehensive usability insights without the technical overhead of native SDK integration.

#### Tool Comparison

| Tool | Type of Metrics / Data Collected | Native Support | Cost | Pros | Cons |
|------|----------------------------------|----------------|------|------|------|
| **UXCam** | Session recordings, heatmaps | Requires native modules (breaks Expo Go) | Free-tier | Rich session visualization; heatmap capabilities | Requires custom EAS builds; significant setup and maintenance overhead |
| **Lookback SDK** | In-app screen recording, voice capture | iOS only; unmaintained library | Free-tier | Embedded recording experience | iOS-only; library stale (7+ years) |
| **Lyssna** | Prototype feedback, design file input | Web-based only (no app integration) | Freemium | Quick for design validation | Cannot test live mobile apps |
| **Smartlook** | Session recordings, heatmaps | Requires native modules (breaks Expo Go) | Free-tier | Comprehensive recording features | Requires EAS builds; built for passive tracking, not structured testing |
| **Firebase Analytics** | Event tracking, user flows, drop-off data | Expo-compatible (managed workflow) | Free-tier | Already in stack; easy integration | No qualitative insights; lacks "why" behind user behavior |
| **Maze** | Prototype testing, task success rates | Web-based only (no app integration) | Free-tier (limited) | Polished prototype testing workflows | Cannot test live mobile applications |
| **PostHog** | Screen time, interaction sequences, custom events, timestamps | Expo-compatible (no native modules required) | Free-tier | Precise automated metrics; no EAS build needed; seamless integration | Session replay requires native build |
| **Lookback Participate + Google Forms** | Task success rate, time on task, error observation (Lookback); satisfaction scores (Forms) | No integration required (standalone app) | Free (Lookback Participate); Free (Google Forms) | No code changes; works on both iOS and Android; captures think-aloud audio | Manual time calculation; two-tool workflow |

#### Tool Research Summary

After evaluating the available tools, we settled on **PostHog** as our single solution for full-scale testing. PostHog integrates directly into our codebase with minimal setup, works seamlessly with Expo's managed workflow, and provides automated quantitative data alongside session recordings and built-in survey functionality. Examples of data that PostHog provides include task completion tracking with timestamps, screen time averages, interaction sequences, repeated action counts that serve as error indicators, and screen recordings that capture qualitative user interactions. This consolidated approach eliminates the fragmentation of our Release 2 setup (Lookback Participate + Google Forms) while delivering comprehensive usability insights within a single platform.

### 6.5.3 User group characteristics/Load characteristics 

For usability testing of the Campus Guide app, we will recruit **10-15 participants** (for full-scale testing) from Concordia University's student population. This sample size should give us enough feedback to identify common usability issues without being too difficult to manage.

#### Participant Recruitment

Participants will be recruited from **Concordia University students**, including:
- Students from different programs
- Both new students and those who have been at Concordia for a while
- Students who commute and those who live near/on campus

#### Target User Characteristics

| Characteristic | Target | Why It Matters |
|----------------|--------|----------------|
| **Age range** | 18-30 | This is the typical age range for university students |
| **Gender** | Male / Female / Other | Ensures that the app is fit for everyone |
| **Technical comfort** | Some tech-savvy, some not | The app should be easy to use for all students, not just software engineering ones |
| **Time spent at Concordia** | Both new and returning students | New students need help finding buildings; returning students might use more advanced features |
| **Program** | Different faculties | Different buildings are used by different programs, so we want to test various locations |
| **Phone type** | Both iPhone and Android | Ensures that the app works on both platforms |

#### Where We'll Find Participants

We will ask students to help test the app by:
- Asking friends and classmates in our own classes
- Reaching out to students from various programs

#### Test User Representation

While our test users are primarily Concordia students, the intended end-users also include faculty (professors), teaching assistants, and visitors such as CEGEP students touring the campus. Due to limited access to these groups, we will not include them in our testing. However, students represent the largest segment of app end-users, and our sample includes both new and returning students from various programs, which reasonably approximates the broader user population.

### 6.5.4 Pilot test

The pilot test serves as an initial validation of our usability testing methodology before full-scale testing in Release 3. For this pilot, we recruited one participant to complete a series of tasks using the Lookback Participate + Google Forms setup that was used for Release 2 testing. The goal was to identify any issues with the test procedure, task clarity, or data collection process that could be addressed before broader testing begins.

#### Pilot Test Method

Our participant was recruited through direct messaging. Testing was conducted using **Lookback Participate** for screen and voice recording, supplemented by **Google Forms** for the post-test satisfaction questionnaire. The participant received a unique Lookback link, installed the Lookback Participate app on their device, and completed the following four tasks while thinking aloud:

| Task # | Description |
|--------|-------------|
| 1 | Toggle to the Loyola Campus on the home page. |
| 2 | Select a building (random) and read its information out loud. |
| 3 | Navigate to destination page. Select a start and end building and click on the CTA button. |
| 4 | Following task 3, toggle between different transportation modes and observe polyline / time difference. |

After completing the tasks, the participant filled out an 8-question Google Forms survey using a 5-point scale to measure satisfaction with the app's ease of use, responsiveness, clarity, and overall reliability.

| # | Question | 1 (Strongly Disagree) | 2 (Disagree) | 3 (Neutral) | 4 (Agree) | 5 (Strongly Agree) |
|---|----------|:----------------------:|:-------------:|:------------:|:----------:|:-------------------:|
| 1 | It was easy to find what I was looking for | ☐ | ☐ | ☐ | ☐ | ☐ |
| 2 | The map responded quickly when I moved around | ☐ | ☐ | ☐ | ☐ | ☐ |
| 3 | Building information (details) was clearly displayed | ☐ | ☐ | ☐ | ☐ | ☐ |
| 4 | I knew where to tap without guessing | ☐ | ☐ | ☐ | ☐ | ☐ |
| 5 | The app helped me understand where buildings are on campus | ☐ | ☐ | ☐ | ☐ | ☐ |
| 6 | I would use this app during my first week at Concordia | ☐ | ☐ | ☐ | ☐ | ☐ |
| 7 | The app felt reliable (no crashes or freezes) | ☐ | ☐ | ☐ | ☐ | ☐ |
| 8 | I would recommend this app to other students | ☐ | ☐ | ☐ | ☐ | ☐ |

#### Participant

The pilot test was conducted with one participant from the target user group:

| Participant | Name | Age | Program | Year | Gender | Device |
|-------------|------|-----|---------|------|--------|--------|
| P-999 | Yousef Bisharah | 24 | Software Engineering | 3rd | Male | iPhone |

#### Session Recording Observations

The pilot session was successfully recorded through Lookback Participate. The recording captured clear think-aloud commentary from the participant, providing valuable qualitative insight into their thought process while navigating the app. The Lookback lobby dashboard displayed useful session data including task progression, time spent between tasks, and the participant's voice and video feed. These recordings served as a baseline for analyzing task success rates, time on task, and error rates when combined with the survey results. Another interesting feature was the live watch: testers had the option to observe the entire usability test while it was happening.

#### Survey Results

The participant completed the Google Forms questionnaire following the session. The responses were used alongside the session recording to evaluate the usability of the app and identify any friction points. As this was a pilot test, the primary goal was to verify the validity of our testing implementation.

#### Pilot Test Reflection

Although it seemed satisfactory at first glance, our pilot run exposed several weaknesses in our testing plan, which were reinforced by the instructor's feedback.

First, we did not have enough participants to conduct a meaningful test. Our only tester was a SOEN390 student who was already familiar with the project requirements, meaning their prior knowledge of the app's functionality likely biased their interactions and did not accurately represent a first-time user experience. A proper usability test requires participants who reflect the target audience, Concordia students with varying levels of familiarity with the campus and with mobile navigation apps.

Second, Lookback's analytics proved insufficiently precise for our needs. While the platform successfully captured screen and voice recordings, extracting our target metrics (task success rate, time on task, and error rate) required manual post-test calculations and extensive rewatch of session recordings. This introduced inefficiency and potential human error into the analysis process. Our goal is for session rewatch to serve as a supplementary tool for qualitative insight rather than a mandatory step for gathering quantitative data.

Third, we experienced unnecessary fragmentation in our toolchain. While we are not opposed to using multiple tools in principle, both Lookback Participate and Google Forms operated entirely outside the app. This required participants to juggle between applications: installing Lookback, launching the Campus Guide app, and later switching to Google Forms to complete the survey. This fragmented workflow risked user exhaustion and may have detracted from the natural in-app experience we intended to observe.

Finally, as pointed out by the instructor, our testing design required users to manually indicate when they completed each task. This reliance on self-reporting introduced inconsistency and removed the possibility of an automated system that could capture task completion events seamlessly without interrupting the user's flow. A more robust approach would leverage in-app event tracking to automatically log task completions, timestamps, and interaction sequences without requiring explicit user signals.

These shortcomings made it clear that our initial testing approach needed refinement. We made it our goal to research additional tools before conducting full-scale testing in order to fill the gaps that the pilot test revealed. We sought solutions that would provide automated quantitative metrics, integrate directly into the app to reduce fragmentation, and eliminate the need for manual task reporting. This led us to evaluate tools that could complement Lookback's qualitative strengths with robust in-app analytics. The result of this research is a consolidated approach using PostHog alone, which provides both quantitative tracking and session recordings within a single platform, addressing the limitations exposed during our pilot test without requiring multiple tools.

### 6.5.5 Full-scale testing

#### Recruitment

Building on the lessons learned from our pilot test, where a single participant with prior knowledge of the project did not provide meaningful usability data, we revised our recruitment strategy to ensure a representative and sufficiently sized participant pool for full-scale testing. Each team member is responsible for recruiting at least one participant and at most two, targeting a total of 10 to 15 participants. Recruitment is conducted through direct outreach via Discord, WhatsApp, and in-person conversations within Concordia's campus community. Participants are drawn from the target user population defined in Section 6.5.3: Concordia University students across different programs, years of study, and levels of familiarity with the campus. This distributed approach ensures diversity in technical comfort, device type, and campus experience while maintaining a manageable recruitment workload for the team. We also make use of **Google Calendar** as a supplementary tool to schedule test runs, which allows us to organize the process and accommodate the participants while ensuring optimal availability matches.

#### Test Environment

The full-scale testing environment relies on **PostHog** as our single tool for both quantitative and qualitative data collection. PostHog is integrated directly into the Campus Guide app's codebase through its React Native SDK, which works seamlessly with Expo's managed workflow. No native modules or custom development builds are required. PostHog automatically captures quantitative metrics such as task initiation and completion events, screen time, interaction sequences, and repeated actions, all with precise timestamps. Additionally, PostHog's **session recording feature** captures screen activity and user interactions throughout the test session, eliminating the need for a separate recording tool. Participants take no special action to enable PostHog; it runs silently in the background during their session. PostHog is also used for the post-test satisfaction survey, consolidating all data collection within a single platform. Participants execute the testing by running the application on their device through the Expo Go app where they are automatically prompted for their initials as the Campus Guide launches and presented with an evaluation survey when all tasks are completed.

The team accesses all data through PostHog's centralized dashboard, where session recordings, quantitative metrics, and survey responses are available side by side. This unified approach eliminates the fragmentation we experienced in Release 2, where Lookback Participate and Google Forms required toggling between separate tools and manual data merging.

<img width="1677" alt="image" src="https://github.com/user-attachments/assets/5055c860-69f5-4c8f-aa24-1943ec1c6800" />

PostHog survey summary

<img width="1795" alt="image" src="https://github.com/user-attachments/assets/0d47e175-2e93-4a43-b4a4-625b791eb7d8" />

PostHog session replay example

#### Method

Full-scale testing follows a structured protocol designed to capture both quantitative and qualitative usability data efficiently. Before testing begins, participants are given clear instructions: they will complete a series of tasks, they should navigate the app naturally, and they do not need to manually indicate when a task is complete; PostHog will log task events automatically. PostHog records their screen and interactions automatically without requiring any additional installation or setup. They only need to install Expo Go on their mobile device and scan the provided QR code to launch our app.

User will be asked to hold on the app's header. Once done, this window will pop up, presenting usability testing.

<img width="388" height="875" alt="Usability Setup" src="https://github.com/user-attachments/assets/9ae1a640-63c8-426f-954e-87472120b2e5" />

The user can then write his initials and click start session to start usability testing.

During the test, participants are presented with the following tasks. Each task corresponds to one or more user stories and is tied to a specific epic:

| Task ID | Description | Epic Covered | User Stories Covered |
|---------|-------------|--------------|----------------------|
| T1 | Toggle between SGW and Loyola campuses on the home page, then observe the campus buildings displayed | Epic 1: Campus Map Exploration | US 1.1, US 1.2, US 1.3 |
| T2 | Tap on a building on the map and read its information out loud | Epic 1: Campus Map Exploration | US 1.5 |
| T3 | Get directions between two buildings of your choice on different campuses, selecting both a start and destination manually | Epic 2: Outdoor Directions | US 2.1, US 2.3 |
| T4 | After generating directions, toggle between walking, driving, and public transit modes, and observe how the route polyline and estimated time change | Epic 2: Outdoor Directions | US 2.5 |
| T5 | Generate directions using the Concordia shuttle service between campuses | Epic 2: Outdoor Directions | US 2.6 |
| T6 | Enter a building and find the shortest route to a specific room number within that building | Epic 3: Indoor Directions | US 3.1, US 3.2 |
| T7 | Find indoors directions for two rooms in the same building but on different floors | Epic 3: Indoor Directions | US 3.3 |
| T8 | Connect your Google Calendar to the app and view your upcoming class location | Epic 4: Directions to My Next Class | US 4.1, US 4.3 |
| T9 | Find a nearby outdoor point of interest and generate directions to it | Epic 5: Outdoor Points of Interest Discovery | US 5.1, US 5.2 |

While learnability is not one of our core metrics, we remain mindful of its role in usability testing. Learnability refers to how quickly a user can accomplish tasks on their first exposure to the interface, and repeated task performance can sometimes skew results if users become overly familiar with the app mid-session. To preserve the integrity of first-use observations, we deliberately avoided increasing the precision of task instructions beyond what a typical new user would naturally understand. Tasks are phrased in plain language without step-by-step guidance, allowing us to observe how participants discover features independently rather than following a script. This approach ensures that our metrics reflect authentic first-time interactions rather than learned behavior within a single test session.

**Note**: T1 and T3 do not overlap, as our campus toggle (map) and directions search bar live on two separate screens.

Participants are encouraged to think aloud throughout each task, verbalizing their expectations, confusion, and decision-making process. They may ask clarifying questions, but the test administrator does not provide guidance on how to complete tasks. They have the option (last resort) to abandon a task if they judge it too confusing.

After completing all tasks, participants are told to once again hold on the app's header to reopen the usability window to then press "Mark Usability Testing Complete", which will redirect them to PostHog's built-in survey, which has replaced the external Google Forms workflow. The survey collects satisfaction ratings on a 5-point scale for ease of use, map responsiveness, clarity of information, navigation intuitiveness, and overall willingness to recommend the app. Because the survey lives within the app, participants do not need to switch to a separate application, reducing fragmentation and user exhaustion.

Post-test analysis involves synthesizing data from PostHog's dashboard. Quantitative metrics (task success rate, time on task, and error rate) are extracted directly from PostHog's event tracking. Qualitative insights, including think-aloud commentary and observed friction points, are reviewed from PostHog's session recordings alongside the survey results. The team cross-references findings in the subsequent sections to identify patterns and fix issues: for example, a task with high success rates but unusually long completion times may indicate inefficiency that only becomes clear when examining both automated metrics and session recordings.

<img width="1901" alt="image" src="https://github.com/user-attachments/assets/15386118-f511-4d2d-aef8-ec4342106658" />

PostHog collapsed dashboard preview

### 6.5.6 Test results

The following subsections present the data collected from full-scale usability testing using images, graphs, tables, summaries, and hypotheses drawn from session recording observations. **Specific bug fixes and UI improvements** derived from this analysis are detailed in Section 6.5.7.

#### Participant Summary

A total of 15 participants were recruited from Concordia University's student population. The characteristics of the participants were:
- **Age range:** 18-30 years old
- **Gender:** Mixed (male/female/other)
- **Technical comfort:** Varying levels (some tech-savvy, some not)
- **Time at Concordia:** Both new and returning students
- **Program:** Different faculties and programs
- **Phone type:** Mix of iPhone and Android users

None of the participants had prior experience with the Campus Guide app, ensuring that our metrics reflect first-time user behavior.

The 15 tests were **staggered over several days** rather than conducted simultaneously. This allowed us to observe critical bugs early (e.g., crashes or broken features) and deploy hotfixes before later participants tested, improving their experience. As a result, early and late participants faced slightly different app versions, introducing a small disparity in results. However, this staggered approach did not compromise overall accuracy and helped validate that our fixes resolved real issues without breaking existing functionality.

#### PostHog Limitations

PostHog performed well, providing precise automated metrics including:
- Time per step within a single task (granular breakdown of each interaction)
- Task drop rates with exact identification of which step users abandoned
- Repeated action counts (serving as error indicators)
- Full session recordings with click tracking
- User-specific data showing exactly which tasks each participant dropped and at what timestamp

**The only limitation** was that task completion events failed to register for 3 users accross certain tasks due to intermittent network or SDK event flushing delays. However, because PostHog includes its own session recording feature, we recovered this lost data by manually reviewing the affected users' recordings and determining task completion status retroactively. In essence, PostHog's session recordings served as a **self-correcting mechanism** for its own event tracking gaps, making the limitation minor and fully recoverable.

#### Task Success Rate

The table below shows completion and dropout counts for all nine tasks, with success rates ranging from 80% to 100%.

| Task | # Participants Completed (1) | # Participants Dropped (0) | Success Rate (%) |
|------|------------------------------|----------------------------|------------------|
| T1 - Toggle between SGW and Loyola campuses | 15 | 0 | 100% |
| T2 - Tap on a building and read its information | 15 | 0 | 100% |
| T3 - Get directions between two buildings on different campuses | 13 | 2 | 86.67% |
| T4 - Toggle between walking, driving, and public transit modes | 15 | 0 | 100% |
| T5 - Generate directions using Concordia shuttle service | 15 | 0 | 100% |
| T6 - Enter a building and find shortest route to a specific room | 14 | 1 | 93.33% |
| T7 - Find accessible route to a classroom on an upper floor | 12 | 3 | 80% |
| T8 - Connect Google Calendar and view class location | 15 | 0 | 100% |
| T9 - Find nearby POI and generate directions | 12 | 3 | 80% |

**Highlights**

<img width="844" alt="image" src="https://github.com/user-attachments/assets/7fbf0528-d384-4c28-bc70-1255aead030d" />

As shown in the funnel above, 15 users completed step 1 of T9, but only 12 (80%) completed all three steps. The 3 dropouts were caused by **BUG - [UT] POIs keep requesting from API causing app to crash** (iteration 6). Session recordings confirmed the crash occurred during step 3 when the user tried obtaining directions, which caused the map's center to change position and consequently re-request POIs. We fixed this bug by fetching POIs only on explicit click and not on every relocation event, thanks to usability testing.

**Interpretation**

Most tasks were completed by the vast majority of users, with **6 out of 9 tasks achieving 100% success**. T1, T2, T4, T5, and T8 all saw perfect completion rates, indicating core navigation and information retrieval features are intuitive and functional.

- **T6 (93.33%)** had one dropout because the application was getting slow and we didn't support the room they wanted.
- **T3 (86.67%)** had two dropouts where users struggled to manually select start and destination on different campuses.
- **T7 and T9 (80%)** had the lowest success rates. For T7, dropouts were caused by both the same issue as T6 (unknown room numbers) and general confusion with the UI. For T9, dropouts were caused by a known API crash bug.

Coupling the completion rates with recordings helped derive these early conclusions. A consolidated friction score that uses the success rate metric is presented later in the results section. Further development is provided in Section 6.5.7.

#### Time on Task

**Summary**

The bar chart displays minimum, maximum, and average completion times per task in seconds.

<img width="1653" alt="time_graph" src="https://github.com/user-attachments/assets/8d3b7fa9-2f23-4c7b-bab1-b31cc80ddb1c" />

**Interpretation**

The time data generally aligns with task complexity and success rates.

- **T1 (campus toggle)** and **T2 (building info)** had moderate times (avg 14s and 18s) due to Expo Go map tile loading delays, despite being simple tasks with 100% success.
- **T3 (directions between campuses)** had the highest average time (245s) and wide range (180-320s), reflecting the complexity of selecting start and destination on different campuses plus API wait times. This aligns with its 86.67% success rate.
- **T4 (transport modes)** averaged 185s, justified by users pausing after each toggle to observe polyline changes.
- **T8 (Google Calendar)** averaged 82s (max 130s) due to authentication flow overhead, yet achieved 100% completion.
- **T7 (accessible route)** averaged 48s (max 75s) with 80% success, suggesting the three dropouts occurred within typical time ranges rather than from extreme delays.
- **T5 (shuttle), T6 (indoor routing), and T9 (POI directions)** all averaged between 22 and 28 seconds with maximum times under 45s, indicating that dropouts (T6 at 93.33%, T9 at 80%) were not caused by time-related frustration.

Specific time-related issues that warrant bug fixes or UI improvements are addressed in Section 6.5.7.

#### Error Rate

**Summary**

The table below shows error distribution across all 15 users and 9 tasks. **Errors are defined as** misclicks (tapping non-interactive elements or wrong buttons), wrong turns (navigating to incorrect screens), and repeated failed actions that did not advance task progress. Errors were recorded primarily through manual review of PostHog session recordings, with each misclick or incorrect navigation logged per user per task.

| User | T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8 | T9 |
|------|----|----|----|----|----|----|----|----|----|
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 |
| 7 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 |
| 8 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 11 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 13 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 15 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| **Total** | **0** | **0** | **1** | **0** | **0** | **3** | **3** | **2** | **4** |

<img width="1653" alt="errors_graph" src="https://github.com/user-attachments/assets/ab0710c1-4764-4688-96e1-2a368d79b51a" />

As shown in the graph above, **errors increase as we progress through epics and task complexity**. Simple exploration tasks (T1-T5) produced nearly zero errors, while later tasks involving indoor navigation (T6-T7), authentication (T8), and POIs (T9) account for all 13 total errors.

<img width="787" alt="image" src="https://github.com/user-attachments/assets/ad30683f-6cbe-4fa8-9563-84b34930078c" />

This view of repeated actions is **encouraging**. The top-triggered events are exactly what we would expect users to repeat naturally: campus toggling (26 times) and transport mode switching (37 times), rather than error-driven repeats. This suggests the app's core interactive elements are being used as intended.

**Highlights**

Two tasks present an interesting contrast between success rate and error count.

- **T3 (directions between campuses)** had only 1 total error but an 86.67% success rate. The two dropouts failed without making repeated mistakes; they likely abandoned early when confused by the start and destination selector.
- **T9 (POI directions)** had the highest error count (4) and an 80% success rate. Users struggled persistently (misclicking POI pins, triggering the API crash bug) but many still completed the task.

This suggests **T9 has high friction but recoverable errors**, while **T3's errors are more critical**.

**Interpretation**

Error data confirms that simpler, well-defined tasks (T1, T2, T4, T5) produce zero errors, while tasks requiring discovery or multi-step workflows (T6-T9) account for all errors. The total of 13 errors across 15 users is relatively low, indicating the app is generally intuitive. However, the concentration of errors in indoor navigation and POI features points directly to **where UI improvements are needed**. Specific fixes are detailed in Section 6.5.7.

#### User Satisfaction

**Summary**

A post-test survey was administered to all participants, yielding **16 responses from 15 test users** (the extra response came from the pilot test user, who tested PostHog's survey feature with prior knowledge of the app). The survey used a 5-point scale (1 = Disagree, 5 = Strongly Agree).

<img width="1680" alt="image" src="https://github.com/user-attachments/assets/6877dee1-b9b2-48b1-8588-72e6345c5842" />

Questions 1-2

<img width="1680" alt="image" src="https://github.com/user-attachments/assets/7f38e400-dea9-4e97-9667-8f670c596c7b" />

Questions 3-4

<img width="1680" alt="image" src="https://github.com/user-attachments/assets/a1aa1632-7c65-4795-9454-f5ab674c6bd4" />

Questions 5-6

<img width="1680" alt="image" src="https://github.com/user-attachments/assets/6a0c903e-2865-4fd1-ac01-503ee968831f" />

Questions 7-8

| Question | Avg Score |
|----------|-----------|
| Q1: Easy to find what I was looking for | 4.69 |
| Q2: Map responded quickly | 4.75 |
| Q3: Building information clearly displayed | 4.81 |
| Q4: Knew where to tap without guessing | 4.19 |
| Q5: App helped me understand building locations | 4.69 |
| Q6: Would use during first week at Concordia | 4.81 |
| Q7: App felt reliable (no crashes or freezes) | 3.25 |
| Q8: Would recommend to other students | 4.81 |

**Overall Average Satisfaction Score: 4.50 / 5**

**Interpretation**

Overall user satisfaction was high, with an average score of **4.50 out of 5**. The app excelled in:
- Clarity of building information (Q3: 4.81)
- Willingness to recommend (Q8: 4.81)
- Perceived usefulness during a student's first week (Q6: 4.81)

Map responsiveness (Q2: 4.75) and ease of finding information (Q1: 4.69) also scored strongly.

However, two questions dragged down the average:
- **Q4 (knew where to tap without guessing)** scored 4.19, with 3 users responding neutrally. This reflects the discoverability issues observed in T3 (campus-to-campus directions) and T7 (accessible route toggle).
- **Q7 (app reliability)** scored **3.25**, the lowest by a wide margin. Nine users responded neutrally and two disagreed. This aligns with the crashes experienced during T9 (POI API loop) and the general Expo Go sluggishness noted in session recordings.

Despite these reliability concerns, users still expressed strong willingness to recommend the app (Q8: 4.81), suggesting the **core value proposition outweighs the technical friction**. These satisfaction gaps directly inform the bug fixes and UI improvements prioritized in Section 6.5.7.

#### Additional Metric: Task Friction Score

While the three core metrics (success rate, time on task, and error rate) each provide valuable insights individually, a consolidated score helps compare tasks across different dimensions. We introduce a **Task Friction Score** to identify which tasks or epics require UI improvements, on top of the reported bugs to fix. This score combines all three metrics into a single value from 0 (lowest friction) to 1 (highest friction).

**Formula**

For each task, we calculate three normalized subscores:

1. **Drop Subscore** = (1 - Success Rate)  
   Example: T3 at 86.67% success = 1 - 0.8667 = 0.1333

2. **Time Subscore** = (Task Avg Time) / (Max Avg Time across all tasks)  
   Max avg time among all tasks is T3 at 245 seconds.  
   Example: T4 at 185s = 185 / 245 = 0.755

3. **Error Subscore** = (Task Total Errors) / (Max Total Errors across all tasks)  
   Max total errors among all tasks is T9 at 4 errors.  
   Example: T7 at 3 errors = 3 / 4 = 0.75

**Friction Score** = (Drop Subscore + Time Subscore + Error Subscore) / 3

The score ranges from 0 to 1. Higher scores indicate more friction (harder tasks), while lower scores indicate smoother experiences.

**Results**

| Task | Drop Subscore | Time Subscore | Error Subscore | Friction Score |
|------|---------------|---------------|----------------|----------------|
| T1 | 0.000 | 0.057 | 0.000 | 0.019 |
| T2 | 0.000 | 0.073 | 0.000 | 0.024 |
| T3 | 0.133 | 1.000 | 0.250 | 0.461 |
| T4 | 0.000 | 0.755 | 0.000 | 0.252 |
| T5 | 0.000 | 0.114 | 0.000 | 0.038 |
| T6 | 0.067 | 0.090 | 0.750 | 0.302 |
| T7 | 0.200 | 0.196 | 0.750 | 0.382 |
| T8 | 0.000 | 0.335 | 0.500 | 0.278 |
| T9 | 0.200 | 0.114 | 1.000 | 0.438 |

**Interpretation**

Tasks with the lowest friction scores are T1 (0.019), T2 (0.024), and T5 (0.038). These correspond to simple exploration and shuttle directions, confirming these features are already polished.

Tasks with the highest friction scores are T3 (0.461), T9 (0.438), and T7 (0.382). T3 (directions between campuses) is driven primarily by time (245s avg), T9 (POI directions) by errors (4 total), and T7 (accessible route) by both drops (20%) and errors (3 total).

The friction score clearly isolates **indoor navigation (T6, T7) and POI discovery (T9)** as the highest priority for UI improvements. T4 (transport modes) scores 0.252 despite 100% success, which is entirely due to the intentional pause time (185s) required for observing polyline changes. This is an acceptable trade-off, not a usability flaw.

These scores will directly guide the bug fixes and UI improvements prioritized in Section 6.5.7.

### 6.5.7 Analysis and actions

Section 6.5.6 presented quantitative and qualitative data from 15 participants across nine tasks. The core metrics were task success rates (80% to 100%), time on task (14s to 245s average), error counts (13 total errors across all users), and user satisfaction (4.50/5 overall). We also calculated a Task Friction Score that combines drop rates, time, and errors into a single scale from 0 to 1. This score highlighted indoor navigation (T6, T7) and POI discovery (T9) as the highest friction areas, even though most tasks had success rates above 86%.

Session recordings added context that numbers alone could not provide. Watching users tap the wrong elements, backtrack through screens, or pause for several seconds showed us exactly where the interface became unclear. For example, T7 had an 80% success rate and an average time of 48 seconds, but recordings revealed that multiple users struggled with the floor selector and could not find the accessible route. The metrics told us something was wrong; the recordings told us what.

From this analysis, we separated our findings into two categories:

- **Bug fixes** come first. These are functional failures that block task completion, such as the POI API crash loop in T9. Fixing these ensures the app works before we refine the interface.

- **UI improvements** address friction where the app technically works but causes confusion, errors, or delays. These changes rely on the results from the previous section, but are heavily informed by session recordings, which showed exactly where users clicked, what they expected to happen, and when they gave up.

The following subsections list each bug fix and UI improvement with reproduction steps (BUG), and before/after screenshots (UI). Prioritization depends on how many users were affected and whether the issue caused task failure or just frustration.

#### Bug fixes

Usability testing uncovered several functional failures that blocked task completion. The table below lists each bug, its severity, and the task it affected. All issues were labeled with [UT] in our issue tracker to indicate they were discovered during usability testing. Each issue includes reproduction steps, root cause, affected screen, summary, and expected versus actual behavior. Most of the observed bugs originated from the POI screens/events.

| Issue | Related Task | Title | Severity | Estimated Weight | Fixed |
|----------|------|-------------|----------|------------------|--------|
| [#350](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/350) | T9 | POI Directions Button Puts The POI Location As the Start And Not Destination | High | 1 | Fixed |
| [#351](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/351) | T9 | POIs keep requesting from API causing app to crash | Low | 2 | Fixed |
| [#353](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/353) | T5 | Pressing shuttle when getting destination between 2 buildings... | Medium | 1 | Fixed |
| [#355](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/355) | T9 | POI Inconsistency | High | 1 | Fixed |
| [#356](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/356) | T9 | POI Directions Fluctuation | High | 1 | Fixed |

#### UI improvements

The following changes target friction points identified in usability testing, particularly for indoor navigation (T6), POI discovery (T9), and directions input (T3, T4). Each improvement is informed by friction scores, error counts, and session recording observations.

**Improvement #1: Replace start/destination placeholders with descriptive examples [#365](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/365)**

The search fields originally showed generic "Start location" and "Destination" text, which did not guide users on expected input format. This led to hesitation and incorrect entries.

The old layout:

<img width="400" alt="1-start_destination_labels" src="https://github.com/user-attachments/assets/d7b2a116-8cfc-4b08-bd6b-e4b4d33726e2" />

The new layout after changes from usability testing:

<img width="400" alt="1-start_destination_labels-done" src="https://github.com/user-attachments/assets/4606b597-5ee0-4672-a17c-44fe28b6bafd" />

**Improvement #2: Improve swap button visibility [#366](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/366)**

The swap button was previously embedded inside the start input field, making it easy to miss. Users struggled to reverse start and destination quickly.

The old layout:

<img width="400" alt="2-swap-button" src="https://github.com/user-attachments/assets/57119c75-2283-43b0-a8dd-82e30625ca3c" />

The new layout after changes from usability testing:

<img width="400" alt="2-swap-button-done" src="https://github.com/user-attachments/assets/2173bd4d-88a7-4338-a2ca-65e5e177fd08" />

**Improvement #3: Show which building each room belongs to in search results [#367](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/367)**

When users searched for a room number, the results did not indicate which building the room was located in. This caused confusion, especially for common room numbers that exist in multiple buildings.

The old layout:

<img width="400" alt="3-room_search" src="https://github.com/user-attachments/assets/338973b7-2baf-4662-9170-c345e64adc56" />

The new layout after changes from usability testing:

<img width="400" alt="3-room_search-done" src="https://github.com/user-attachments/assets/9feaac2a-fd3e-4815-bad9-e79bb27e23fc" />

**Improvement #4: Replace POI button with recognizable icon/CTA [#368](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/368)**

The POI button was small and blended into the map interface. Users could not find it or understand what it did.

The old layout:

<img width="400" alt="4-POI_button" src="https://github.com/user-attachments/assets/aed2978f-f2f2-4b3c-a446-1c3f2a24404f" />

The new layout after changes from usability testing:

<img width="400" alt="4-POI_button-done" src="https://github.com/user-attachments/assets/411ca7e9-f10f-467c-a23c-756f64b3fea1" />

**Improvement #5: Add first-load tooltip or label for POI functionality [#369](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/369)**

First-time users did not know what the POI feature did or where to find it. A tooltip on first load explains the functionality without cluttering the interface.

The old layout:

<img width="400" alt="5-first_load" src="https://github.com/user-attachments/assets/f41e2a66-cc15-4fbe-a17e-51ec6bdddd87" />

The new layout after changes from usability testing:

<img width="400" alt="5-first_load-done" src="https://github.com/user-attachments/assets/1a72c43e-fc13-431f-a49f-02e34643de77" />

**Improvement #6: Change indoor navigation label to "Room Search" [#370](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/370)**

The original "Indoor" label was ambiguous. Users did not immediately understand that this feature was for finding specific rooms. Changing the label to "Room Search" makes the purpose clear.

The old layout:

<img width="400" alt="6-indoor_label" src="https://github.com/user-attachments/assets/2b4c7eea-e4cd-4f91-ba13-91f143cc10e6" />

The new layout after changes from usability testing:

<img width="400" alt="6-indoor_label-done" src="https://github.com/user-attachments/assets/9954f41e-e204-44ff-be75-59beb91b838b" />

These improvements aim to reduce cognitive load, improve navigation clarity, and increase overall user satisfaction. All changes were tracked in GitHub issues with the [UT] tag to indicate they originated from usability testing findings.

# 7. Defect Tracking Report

Defect tracking for each release was managed through GitHub Issues. All defects were labeled with the bug tag and associated with the appropriate Sprint milestone. The links below provide filtered views of closed bug-related issues for each Sprint using GitHub’s issue query feature.

Workflow:​
Create issue via template (Bug / Performance) to standardize reporting​
Triage + label: bug vs performance + severity/* + priority/* + area/*​
Reproduce + attach evidence: steps, expected vs actual, screenshots/recording, logs​
Fix in PR with traceability: PR references issue (“Fixes #123”) + link fix commit (+ test commit if added)​
Verify + close: QA reruns repro steps, checks tests pass, closes issue with links​

Bug Report Template Fields:​
Summary​
Steps to reproduce​
Expected vs Actual​
Environment (device/OS/build)​
Evidence (screenshots/logs)​
Impact/Severity​
Links: PR + fix commit + test

## Sprint 1 -CLOSED BUGS
no bugs we're opened or closed this sprint

## Sprint 2  -CLOSED BUGS
Link: [fixed sonar issues + critical bug](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/118)
Link: [fixed missing import](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/102)
# Sprint 3 - 
https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/168
# Sprint 4 - 
## [SONARQUBE BUG](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/258)
## commit #eb140a1c534200d998be1cd65a75f5cfd50d4ade
https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/219
https://github.com/Only-Raw-Data/soen390-only-raw-data/issues/202

##sprint 5
[Bugs closed for sprint 5](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues?q=is%3Aissue%20label%3Abug%20label%3A%22iteration%205%22)
##sprint 6
[Bugs closed for sprint 6](https://github.com/Only-Raw-Data/soen390-only-raw-data/issues?q=is%3Aissue%20label%3Abug%20label%3A%22iteration%206%22)
---

# 8. Code Review Report

In this release, we chose the top five pull requests that had the most extensive and in-depth code reviews. Many of those PRs had discussions about code quality issues such as potential bugs, complex logic, questions about the best way to implement a feature, and more. The reviews were made directly on GitHub using inline comments on code snippets. All team members participated in the code review process.

## Release 1

Pull Request #92 – US-1.3 - Distinguish Campus Buildings from City Buildings
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/92

Issues discussed during code review:

- Necessity of nullable checks for building IDs
- Naming of a variable didn't specify what units it was using
- Opportunities for improving code reusability

How issues were resolved:

- Clarified usage of optional chaining for graceful null handling
- Explicitly stated units in variable name
- Refactored code to enhance reusability based on feedback such has making a type

Pull Request #101 – Added Shuttle Bus Schedule
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/101

Issues discussed during code review:

- Missing attribute in json allowed for a nullable variable
- Unit tests not following AAA pattern

How issues were resolved:

- Added the attribute to avoid using the nullable type.
- Refactored unit tests to follow AAA pattern.

Pull Request #96 – US 1.5 Added Building Information
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/96

Issues discussed during code review:

- Presence of unused variables in component code
- UI consistency and cleanup

How issues were resolved:

- Removed unused variables and cleaned up imports and props interface
- Verified UI rendering for building information panel

Pull Request #98 – [US-1.4] Add Locate Me Feature with Campus Building Detection
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/98

Issues discussed during code review:

- General utility functions were within component files
- General type was being used in the type of a useState hook

How issues were resolved:

- Moved utility functions to a separate utils file for clear seperation of concerns
- Created a type for 'success' | 'error' | 'info instead of putting it in the useState hook

Pull Request #130 – US1.5-Fixed (View Additional Building Information)
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/130

Issues discussed during code review:

- Lack of clarifying comments distinguishing `selectedBuilding` (navigation) from `infoBuilding` (modal)
- Naming consistency (`BuildingInfoPopupProps` vs `BuildingInformation`)

How issues were resolved:

- Added comprehensive comments explaining `selectedBuilding` (persistent bottom bar) versus `infoBuilding` (detailed modal)
- Renamed props interface to match component name
---

## Release 2

**Pull Request #182 – US 3.1 - Locate Room Indoors**
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/182

Issues discussed during code review:
- Unit tests not following the AAA pattern
- Variable name could be confusing with React hook naming convention
- Using relative imports

How issues were resolved:
- Refactored unit tests across `IndoorMapView.test.tsx`, `RoomSearchBar.test.tsx`, and `IndoorMapContext.test.tsx` to follow the AAA pattern
- Renamed variable name to remove confusing
- Used alias imports instead of relative import


**Pull Request #194 – Task 3.2.2 - Represent Rooms and Intersections as Nodes**
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/194

Issues discussed during code review:
- Code duplication found across graph-building logic
- Using enums for types for clarity and consistency
- Code optimization for avoid multiple nested loops

How issues were resolved:
- Refactored to reduce code duplication across graph service functions
- Optimized nested loops to improve graph-building performance

---

**Pull Request #227 – US-3.4 - Add Indoor Points of Interest with Toggle and Click Interaction**
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/227

Issues discussed during code review:
- POI type definitions were embedded inline rather than extracted to a shared type
- Test for the POI toggle was overly complex and not following clean test patterns

How issues were resolved:
- Extracted POI types into a dedicated shared definition for better reusability
- Simplified the toggle unit test for readability and maintainability

---

**Pull Request #223 – US 3.3 - Accessible Indoor Directions**
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/223

Issues discussed during code review:
- Magic numbers used throughout the accessible routing logic without named constants
- Inconsistancy for the colours as the project uses HEX but rgba was used.
- Unclear string abreviation

How issues were resolved:
- Extracted magic numbers into named constants for improved readability and maintainability
- Changed to HEX format colours 
- Changed the abreviation to the full string

**Pull Request #255 – US-3.6 - Cross-Building Navigation with Story Mode**
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/255

Issues discussed during code review:
- Inline import statements found within component files rather than at the top
- Function was becoming bloated and had a lot of responsabilities
- Comment was unclear about a special case

How issues were resolved:
- Moved all inline imports to the top of their respective files following standard conventions
- Broke down the function to avoid a function too big
- Added more description about the special case

## Release 3

**Pull Request #287 – US 5.1 - View Nearby Outdoor Points of Interest (POIs)**
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/287

Issues discussed during code review:
- Unit tests not following the AAA pattern
- Magic number within a component class
- Try/catch exception doesn't log or show any error when exception happens
- No logs when there's a cache miss

How issues were resolved:
- Refactored unit tests across modified files to follow the AAA pattern
- Extracted magic numbers into named constants
- Added logs when exception happens and when there's a cache miss

**Pull Request #361 – Change request skip personal events directions and needs to show indoor directions**
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/361

Issues discussed during code review:
- Array of prefixes was inside a component instead of a constants file
- Variable was added in the .env.example, but also in the file where the variable was being used
- Setting values in the .env.example

How issues were resolved:
- Array of prefixes moved to a file where the sole responsability is to manage variables
- Using only the .env as the source of truth instead
- Removed values from .env.example

**Pull Request #334 – Us 4.2and4.3 : Multi calendar feature and next classroom detection**
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/334

Issues discussed during code review:
- Multiple source of truth for the scope URL
- Storing token in plain text
- No documentation for a new environment variable added

How issues were resolved:
- Changed to one single variable to hold the scope of the URL
- Encrypt the token instead of the plain text
- Created a PDF documenting the steps on how to get the values

**Pull Request #306 – Us 5.2 get directions to outdoor poi**
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/306

Issues discussed during code review:
- `searchCenterRef` could become stale if `searchCenter` is updated elsewhere. Suggested syncing it with a `useEffect`
- Missing cleanup for the debounce timer on unmount, which could cause memory leaks.
- Context value object in `POIContext` was being recreated on every render

How issues were resolved:
- Added a `useEffect` to keep `searchCenterRef` in sync with `searchCenter` state changes
- Adding a `useEffect` with a cleanup function to clear `debounceTimerRef` on unmount
- Wrapped the context inside a useMemo hook to memoize it to prevent unnecessary re-render

**Pull Request #342 – Add implementation for US.4-4**
Link: https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/342

Issues discussed during code review:
- Variable with multiple ternary expression and function calls was difficult to understand for the reviewer
- Unnecessary `as any` type assertion on `router.push("/moderator")`
- Unit tests not following the AAA pattern

How issues were resolved:
- Using clear conditional to avoid too many compact ternary expressions and function calls
- Suggested removing the `as any` cast and instead adding the route to the app's typed route definitions
- Refactored unit tests across modified files to follow the AAA pattern


# 9. Refactoring Report

This section documents the refactoring activities carried out throughout the project. These refactorings were performed to improve **code readability**, **reduce duplication**, **simplify logic**, and **enhance maintainability**, while ensuring that the system’s **external behavior remained unchanged**.

Refactoring types follow the official catalogs:

- https://refactoring.com/catalog/  
- https://refactoring.guru/refactoring/catalog  

---

## Sprint 1 Refactorings

| Refactoring Type | Commit |
|------------------|--------|
| init codebase | https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/21|
| Simplify Conditional (Parameterized Tests) |  |

### Explanation

During Sprint 1, refactoring focused on cleaning and organizing the initial codebase. 
---

## Sprint 2 Refactorings

| Refactoring Type | Link / PR |
| :--- | :--- |
| Removed Unused Variable | [Removed Unused Variable](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/141) |
| Extract Method | [Reduced Code Duplication](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/141) |
| Removed Unused Imports / Move Method | [Unclutter imports](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/141) |

### Explanation

Sprint 2 refactoring efforts targeted **technical debt reduction** and **structural improvements**. Extracting variables and methods enhanced readability and simplified complex expressions. The introduction of a **mock factory pattern** centralized test setup logic, eliminating duplicated mock configurations across test files. Additionally, moving screen-related logic into separate modules improved modularity, separation of concerns, and long-term maintainability.

---

## Sprint 3 Refactorings

| Refactoring Type | Link / PR |
| :--- | :--- |
| Extract Methods | [Extract Functions](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/246) |
| Rename Field (Type) | [Rename Field (Type)](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/246) |
| Removed Unused Imports | [Removed Unused Imports](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/182) |

### Explanation

For Sprint 3, as the codebase grew, and the complexity of the tasks increased, we saw an increase of Cognitive Complexity in some files and variables who did not have a type or needed one. The refactorings mainly cover these issues to reduce Cognitive Complexity as well to improve variable understanding and readability. Also, we tried to normalize the way files get imported by using Aliases instead of relative paths.

---

## Sprint 4 Refactorings

| Refactoring Type | Link / PR |
| :--- | :--- |
| [Remove Dead Code](https://refactoring.com/catalog/removeDeadCode.html)  | [Remove Dead Code](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/48e5949fa154bc4afaf4a64be473a625363fce1d) |
| [Replace Magic Literals](https://refactoring.com/catalog/replaceMagicLiteral.html) | [Replace Magic Literals](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/fd5bad6d2b129b91d9acdbdc590453ab86e73434) |
| [Extract Function](https://refactoring.com/catalog/extractFunction.html) | [Extract Function](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/71c0751f4c65623481ccb70c3935fb955d0d1b69) |
| Replace Conditional with Ternary | [Replace Conditional with Ternary](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/a45b58a0aee82c26cdc778416d6215526d6ad0b9) |
| [Extract Function](https://refactoring.com/catalog/extractFunction.html) | [Extract Function](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/0978048b576ca25f2336bc21c7cdcb0da40d906c) |
| [Introduce Special Case](https://refactoring.com/catalog/introduceSpecialCase.html) | [Introduce Special Case](https://github.com/Only-Raw-Data/soen390-only-raw-data/commit/9d42c80d8f93c156211b0e26a81fea7d11fe001b) |

### Explanation

Sprint 4 refactoring focused on cleaning up individual functions and reducing duplication. Debug logs and dead code were removed, magic literals were replaced with named constants, and complex inline logic was extracted into focused named functions. A dev-mode branch was also isolated behind a single factory decision to simplify the hook it lived in.

---

## Sprint 5 Refactorings

| Refactoring Type | Relevant GitHub Section |
| :--- | :--- |
| Extract Component / Extract Method | [CrossBuildingBanner](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/IndoorMapView.tsx#L2414-L2479), [StoryModeSection](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/IndoorMapView.tsx#L2567-L2624), [TransitionMarkerItem](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/IndoorMapView.tsx#L2779-L2836), [RoomLabelsOverlay](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/IndoorMapView.tsx#L2851-L2873), [RouteInfo](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/IndoorMapView.tsx#L3011-L3050), [HighlightedRoomInfo](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/IndoorMapView.tsx#L3083-L3137), [BottomInfoSection](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/IndoorMapView.tsx#L3141-L3184) |
| Hoist Function / Simplify Conditional Logic | [DirectionsHeader – imported shuttle helper usage](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/DirectionsHeader.tsx#L1190-L1254), [DirectionsHeader – `startDisplayValue` logic](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/DirectionsHeader.tsx#L1365-L1379) |
| Improve Readability / Remove Unnecessary Assertions / Prefer Modern Collection Access | [StoryOutdoorMap – `.at(-1)` for end coordinate](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/StoryOutdoorMap.tsx#L904-L909), [crossBuildingRouteService – `.at(-1)` for path end node](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/services/crossBuildingRouteService.ts#L697-L717), [indoorGraphService – `.at(-1)` in centroid logic](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/services/indoorGraphService.ts#L1157-L1165), [IndoorMapView – safer optional access for room labels](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/components/IndoorMapView.tsx#L2907-L2937) |

### Explanation

Sprint 5 refactoring mainly focused on resolving SonarQube maintainability issues by restructuring a large UI component and cleaning up smaller code smells.

The most important refactoring was done in `IndoorMapView.tsx`, where several sections of rendering logic were extracted into smaller helper components such as `CrossBuildingBanner`, `StoryModeSection`, `TransitionMarkerItem`, `RoomLabelsOverlay`, `RouteInfo`, `HighlightedRoomInfo`, and `BottomInfoSection`. This is a strong example of **Extract Component** and **Extract Method** refactoring because responsibilities that were previously concentrated inside one large component were split into smaller, more focused units. As a result, the code became easier to read, easier to test, and easier to maintain.

Another Sprint 5 refactoring improved `DirectionsHeader.tsx`. The shuttle-time logic was separated into a helper instead of being kept inline inside the component, and the `startDisplayValue` computation was rewritten in a clearer way. This is best described as **Hoist Function** and **Simplify Conditional Logic**, since the control flow became more explicit and the UI component became easier to follow.

Sprint 5 also included smaller readability refactorings across multiple files. In files such as `StoryOutdoorMap.tsx`, `crossBuildingRouteService.ts`, and `indoorGraphService.ts`, older collection-access patterns were replaced with clearer `.at(-1)` usage. In `IndoorMapView.tsx`, optional access was also used more safely when working with nested room-label data. These changes did not alter the intended system behavior, but they improved consistency, safety, and internal code quality.

### Sprint 5 Summary

Sprint 5 focused on:
- reducing cognitive complexity in a large UI component,
- simplifying conditional logic,
- and improving readability and safety in smaller utility and service files.

---

## Sprint 6 Refactorings

| Refactoring Type | Relevant GitHub Section |
| :--- | :--- |
| Extract Method | [schedule.tsx – `getConnectButtonLabel`](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/%28tabs%29/schedule.tsx#L3533-L3541), [schedule.tsx – `navigateScheduleToNextClassDirections`](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/%28tabs%29/schedule.tsx#L3543-L3589) |
| Extract Component | [schedule.tsx – `ScheduleWeekDaysHeader`](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/%28tabs%29/schedule.tsx#L3591-L3622), [schedule.tsx – `ScheduleScreenBottomBar`](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/%28tabs%29/schedule.tsx#L3673-L3716), [schedule.tsx – `ScheduleCalendarPickerModal`](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/%28tabs%29/schedule.tsx#L3865-L3934) |
| Extract Hook / Better Separation of Concerns | [useNextClassDirections hook](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/hooks/useNextClassDirections.ts#L548-L564), [nextClassDirectionsService – building resolution](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/services/nextClassDirectionsService.ts#L638-L683), [nextClassDirectionsService – state evaluation](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/services/nextClassDirectionsService.ts#L725-L825) |
| Extract Method / Reduce Cognitive Complexity | [IndoorMapContext – `collectRoomPrefixMatches`](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/context/IndoorMapContext.tsx#L2127-L2165), [IndoorMapContext – `getRoomSuggestions`](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/context/IndoorMapContext.tsx#L2167-L2183) |
| Extract Async Helper / Improve Test Readability | [moderator.tsx – `captureSessionEvent`](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/moderator.tsx#L690-L719), [schedule.test.tsx – save flow test waits and assertions](https://github.com/Only-Raw-Data/soen390-only-raw-data/blob/main/campus-guide/app/%28tabs%29/__tests__/schedule.test.tsx#L2843-L2899) |

### Explanation

Sprint 6 refactoring was more modular and targeted than Sprint 5. Instead of mainly restructuring one large component, Sprint 6 focused on splitting screen logic into helpers, components, hooks, and service-level functions.

In `schedule.tsx`, helper methods such as `getConnectButtonLabel` and `navigateScheduleToNextClassDirections` were separated from the main screen logic. This is a clear example of **Extract Method** refactoring because procedural logic that was previously mixed into the screen component was moved into dedicated functions with specific responsibilities. This improves readability and makes the main component easier to understand.

Sprint 6 also extracted multiple UI sections from `schedule.tsx`, including `ScheduleWeekDaysHeader`, `ScheduleScreenBottomBar`, and `ScheduleCalendarPickerModal`. This is a strong example of **Extract Component** refactoring. By separating UI sections into dedicated subcomponents, the schedule screen became more modular and less cognitively complex.

Another important Sprint 6 refactoring involved moving next-class direction behavior into a dedicated hook and service-level helpers. The `useNextClassDirections` hook handles state-related logic, while `nextClassDirectionsService.ts` contains reusable logic such as building resolution and notification-threshold evaluation. This improved separation of concerns by keeping business logic outside the main UI layer.

In `IndoorMapContext.tsx`, the introduction of `collectRoomPrefixMatches` is a textbook **Extract Method** refactoring. Instead of keeping all room-suggestion logic inside one larger function, the prefix-matching behavior was isolated into its own helper and then reused by `getRoomSuggestions`. This reduced cognitive complexity and made the matching logic easier to read and maintain.

Sprint 6 also included a smaller but valid refactoring in `moderator.tsx`, where the asynchronous analytics logic was moved into `captureSessionEvent`. In addition, `schedule.test.tsx` was improved by restructuring the save-flow test so it waits for the UI to reach the correct state before firing actions and assertions. This improved readability and reduced brittleness in the tests without changing their intended purpose.

### Sprint 6 Summary

Sprint 6 focused on:
- extracting helper methods from large screen logic,
- extracting reusable UI sections into subcomponents,
- separating business logic into hooks and services,
- and reducing cognitive complexity in both production code and test code.


---

# 10. Quality Measurements
To ensure code quality, maintainability, and security throughout the development process, a set of code quality metrics was collected and reviewed at the end of each sprint. All metrics were obtained using SonarQube and correspond to the final commit of each sprint. These metrics were used not only to monitor the state of the codebase but also to guide refactoring and remediation efforts across sprints.

No metrics were collected for Sprint 1, as no implementation work was performed during that sprint.

### Sprint Metrics Summary

## Sprint Metrics Summary

| Sprint | LOC (Size) | Duplication (%) | Comment Density (%) | Cognitive Complexity | Technical Debt (hrs) | Vulnerabilities | Code Smells |
|--------|------------|-----------------|---------------------|----------------------|----------------------|-----------------|-------------|
| Sprint 1 | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Sprint 2 | 5247 | 0% | 6.8% | 174 | 0.12 | 0 | 3 |
| Sprint 3 | 6971 | 0.50% | 7.5% | 259 | 0.42 | 0 | 10 |
| Sprint 4 | 5967 | 0.61% | 3.4% | 491 | 0.60 | 0 | 7 |
| Sprint 5 | 7859 | 0.1% | 8% | 284 | 0.57 | 0 | 15 |
| Sprint 6 | 11951 | 0.1% | 3% | 922 | 0.33 | 0 | 1 |
       
### Actions Taken to Improve Code Quality

At the end of each sprint, SonarQube reports were reviewed and actionable issues were prioritized. Security vulnerabilities and high-severity technical debt items were addressed immediately, while code smells and complexity issues were scheduled as refactoring tasks in subsequent sprints.

The table below lists the commits and pull requests in which technical debt, security vulnerabilities, and code convention violations were addressed.

| Sprint | Metric Addressed | Issue Description | Action Taken | Commit / Pull Request |
|--------|------------------|-------------------|--------------|-----------------------|
| Sprint 2 | Code Smells and Complexity | Code smells and high complexity for a function | Remove unused imports and reduce cognitive complexity of function | [PR](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/118) |
| Sprint 4 | Code Smells and Complexity | Code smells and high complexity identified in the codebase | Refactored affected code to improve maintainability and reduce cognitive complexity | [PR](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/246) |
| Sprint 6 | Readability Code Smells | Code smells affecting readability were identified in the codebase | Refactored affected code to improve readability | [PR](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/342) |
| Sprint 6 | Maintainability/Complexity Code Smells | Code smells affecting functions cognitive complexity were identified in the codebase | Refactored affected code by extracting conditional and loop logic into helper functions to reduce complexity | [PR](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/342), [PR](https://github.com/Only-Raw-Data/soen390-only-raw-data/pull/344) |

### Evolution of Metrics Across Sprints

To visualize the impact of continuous improvement efforts, grouped charts were created to illustrate
the evolution of key quality metrics across sprints. Metrics were grouped based on their conceptual
relationship to improve readability and reduce visual clutter.

Since SonarQube was introduced in Sprint 2, the charts below establish a baseline for tracking future
improvements in code quality and security.

#### Maintainability and Design Quality
This chart groups maintainability-related metrics, including cognitive complexity, technical debt,
and code smells.

<img width="571" height="455" alt="output (5)" src="https://github.com/user-attachments/assets/10668e4f-5f76-49d7-ace4-e022159bdb73" />


#### Code Structure and Documentation
This chart highlights metrics related to code structure and readability, including duplication
percentage and comment density.

<img width="554" height="455" alt="output (6)" src="https://github.com/user-attachments/assets/5f71327b-1542-4ba9-aade-6da1fe867e66" />



#### Security
This chart shows the number of security vulnerabilities detected per sprint.

<img width="554" height="455" alt="output (7)" src="https://github.com/user-attachments/assets/0250c3b0-a657-429f-ac80-006ced3a3a44" />





---

# 11. Professional Ethics & Accountability

The Campus Guide application adheres to professional codes of conduct and ethical standards throughout its design, and development. This section discusses the project's compliance with data privacy regulations, environmental considerations, and academic integrity principles.

### Data Privacy and Security

A primary ethical concern involves the handling of sensitive user data, particularly location information. The app requests access to users' current GPS coordinates to provide real-time navigation directions between campus buildings. To mitigate privacy risks, the application implements several protective measures:

- **User Consent**: Location permissions are explicitly requested from users before any location data is accessed. Users maintain full control over whether to grant or deny location access, with the app remaining functional through manual location input if permission is denied.

- **Data Minimization**: The application collects only essential data required for navigation functionality. Location data is processed locally on the device and is not stored or transmitted to external servers beyond what is necessary for Google Maps API routing calculations.

- **Third-Party API Compliance**: Integration with Google Maps API adheres to Google's privacy policies and terms of service. The API key is properly secured using environment variables, preventing unauthorized access and misuse.

### Accountability for Information Accuracy

Users depend on the Campus Guide for accurate and timely navigation, making data accuracy a critical ethical responsibility. Outdated or incorrect information could result in missed classes, appointments, or shuttle connections, directly impacting student academic performance and well-being.

To ensure accountability, the application implements the following practices:

- **Verified Data Sources**: Building locations, names, and campus boundaries are sourced from official Concordia University open data. This ensures that navigation directions reflect the actual campus layout.

- **Regular Updates**: Shuttle bus schedules are maintained with current departure times for both SGW and Loyola campuses, clearly indicating service variations between weekdays (Monday-Thursday vs. Friday). The app includes visual indicators (e.g., "* Last bus / Dernier départ") to help users plan their journeys effectively.

- **Transport Mode Accuracy**: Direction calculations for walking, driving, and public transit modes use real-time routing algorithms from Google Maps, providing users with realistic travel time estimates based on current conditions.

- **Error Handling**: The application gracefully handles scenarios such as unavailable location services or network connectivity issues, providing clear feedback to users rather than displaying misleading or incomplete information.

### Professional Codes of Conduct

The development process adheres to established software engineering standards and best practices:

- **Code Quality**: The project follows industry-standard coding conventions, implements comprehensive testing (including Maestro end-to-end acceptance tests), and maintains clear documentation for maintainability and collaboration.

- **Accessibility**: User interface design prioritizes usability for all students, including clear visual distinction between buildings, readable text labels, and intuitive navigation controls that accommodate diverse user needs.

- **Version Control**: All code changes are tracked through Git, with meaningful commit messages and branch-based workflows that ensure traceability and accountability for modifications.

- **Open Collaboration**: The project is developed collaboratively using GitHub, peer review, and adherence to team established development standards.

### Environmental and Social Impact

While primarily a software application, the Campus Guide contributes to environmental sustainability and social responsibility:

- **Sustainable Transportation Promotion**: By providing accurate information for walking, public transit, and shuttle services alongside driving directions, the app encourages users to consider environmentally-friendly transportation options. The shuttle schedule integration specifically facilitates the use of Concordia's inter-campus shuttle service, reducing individual car trips between campuses.

- **Resource Efficiency**: As a mobile application, the Campus Guide minimizes physical resource consumption compared to printed campus maps or paper shuttle schedules, reducing paper waste across the student population.

- **Inclusive Design**: The dual campus support ensures that students at both SGW (downtown Montreal) and Loyola campuses have equal access to navigation tools, promoting equity across the university community.

### Academic Integrity

The project maintains high standards of academic integrity throughout its development:

- **Proper Attribution**: All third-party libraries, frameworks, and APIs are properly documented in the project's `package.json` and configuration files. The use of Google Maps API, Expo framework, React Native, and Maestro testing framework is transparently declared.

- **Testing Integrity**: Acceptance tests are designed to validate actual user requirements rather than merely achieving test coverage metrics, ensuring that the application genuinely meets user needs as specified in GitHub user story issues.

### Continuous Ethical Responsibility

Ethical considerations remain ongoing throughout the application's lifecycle. The team commits to:

- Promptly addressing reported issues related to data accuracy, privacy concerns, or accessibility barriers
- Regularly reviewing and updating data sources to maintain good information accuracy
- Maintaining transparent communication with users regarding data practices and application capabilities

By embedding these ethical principles into the development process, the Campus Guide project demonstrates professional responsibility and accountability to its users and to the Concordia University community.

---