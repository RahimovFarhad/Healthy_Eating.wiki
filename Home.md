# 🌿GoodFood Wiki

## Project Brief
GoodFood is a dashboard for the user to track their meals, get personalised nutritional advice from a registered nutritionist, and discover healthy home-cooked recipes.

### Feature Overview

The personalised user dashboard is centred around two main themes: health overview and recommendations. Within the overview section, a summary of the components part of the system. These include a food diary, nutritional overview, professional support, and goals & progress. These main features meets the basic needs outlined in the specification. For subscribers, they are able to perform actions, such as recording their food intake and viewing trends, whereas health professionals can virtually manage their client (the subscribers for whom they are responsible) for check-in and provide advice where appropriate. As a secondary milestone, a recipes page was also implemented within the user dashboard. This feature was used to encourage subscribers to prepare their own meals, rather than relying on "ready-made meals". 

### Technical Stack
* Frontend: Vue
* Backend: Node.js (Javascript)
* Database: PostgreSQL
* Tests: Jest, Supertest
* Linter: ESLint (see [coding standards](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Coding-Standards#tools))

## Project Management

### Gathering Requirements

Before starting development, time was taken to plan and design out the system. This involved gathering requirements through user stories and creating acceptance criteria's. After gathering the requirements, the process of designing a suitable system started. During this process, UI wireframes, database schema and class diagrams were created. Throughout development, the designs were often revised. In this wiki, only the finalised designs were kept.

For more details about each, refer to the following links:
* [Personas and User Stories](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Personas-and-User-Stories)
* [Acceptance Criterias](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Acceptance-Criteria)
* [Database Schema](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Database-Schema)
* [Class Diagram](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Class-Diagram)

### Development Workflow

Development of the system was followed using a sprint-based approach, consisting of three sprint cycles. In each of the sprint cycles, at least one feature was developed or refined.

Frontend and backend development were carried out in parallel, splitting tasks across the team based on responsibilities. Frontend focused on developing the user interface and experience, whereas backend concentrated on server-side logic, database integration and APIs. Throughout the project, coding standards were followed to ensure consistency and maintainability.

For more details about specific development components, refer to the following links:
* Frontend
* Backend
* [Code Standards](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Coding-Standards)

### Testing

Testing was integrated during development, where components would be immediately tested after an implementation or improvement. This approach ensured that any issues were identified and quickly resolved. 

Frontend testing attended to user experience and interface quality. Simulations were conducted where other team members acted as different users, based on personas and user stories, to navigate the system and provide feedback for further improvements. Basic accessibility checks were also taken into account to ensure general WCAG guidelines were followed.

Backend testing involved both unit and integration testing to ensure modules functioned correctly. Unit tests were used to test through the controller and service layers in an isolation, whereas the integration tests verified if all layers, including the database layer worked together correctly as a complete system. Similar to frontend, the unit and integration tests were designed with the user stories and acceptance criteria's in mind (see [here](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Testing#testing-strategy-linked-to-user-stories) for more details).

For more details about detailed testing, refer to the following links:
* UI/UX testing
* [Unit Testing](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Unit-Testing)
* [Integration Testing](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Integration-Testing)

### Version Control Workflow

The project used a version control workflow based on Git, with a combination of both feature and developer branches. Each new feature or refinement was developed on a separate branch to ensure that main codebase was stable. Once development was completed and reviewed by another team-member, they would be pushed to the dedicated testing branch for keeping code and tests isolated. After passing tests, they would be merged into the main branch. 

### Communication

Communication was primarily handled through WhatsApp for day-to-day discussions and handle any immediate issues regarding the project. Weekly meeting were used to review development progress, discuss and plan next steps, such as sprints. On top of this, two retrospectives were conducted to reflect on: what went well, what didn't, and what to improve. All minutes of meeting and retrospectives notes are available [here](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Minutes-of-Meeting-and-Retrospective).

## Contributors (Our Team)
* Farhad Rahimov
* Alexander Nedyalkov
* Dingchen Miao
* Mimi Wong