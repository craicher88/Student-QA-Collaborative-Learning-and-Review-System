# Student Q&A — Collaborative Learning and Review System

Student Q&A is a collaborative Java desktop application
developed as an Arizona State University CSE 360 Introduction
to Software Engineering project in Spring 2025.

The application was designed to support student question-and-answer
interactions, trusted reviewer feedback, private communication,
content moderation, and role-specific application workflows.

The project was completed across four development phases,
progressively expanding application functionality through
requirements analysis, object-oriented design, implementation,
database integration, automated testing, and technical
documentation.

My individual contributions focused on Java and JavaFX application
development, relational database integration, account validation,
review management, content moderation, private messaging,
automated JUnit testing, software design, and collaborative
application integration.

**Project Type:** Collaborative academic software engineering project

**Technology Stack:** Java, JavaFX, H2, JDBC, SQL, JUnit 5,
JavaDoc, UML

**Repository Type:** Technical portfolio case study. Original
academic source code and coursework deliverables are not included.

**Application Screenshots:** The screenshots throughout this
repository illustrate selected examples of my individual
contributions and their integration into the completed team
application. They are representative examples rather than
a comprehensive visual record of my development, testing,
database, and software engineering contributions across
all four project phases.

## Technical Highlights

My individual contributions included:

- Developed more than 85 automated JUnit tests covering
  application logic, validation, database operations, and
  integrated application functionality.
- Implemented JavaFX interfaces and associated application
  logic across multiple user roles.
- Developed 30 additional database helper methods during
  the final development phase.
- Implemented and extended question-and-answer functionality,
  review management, account-role requests, content moderation,
  and private messaging.
- Developed the original Staff Private Messages interface for
  communication between staff and instructors.
- Developed reusable input validation functionality.
- Adapted and extended custom Java test automation.
- Completed user story implementation plans across multiple
  development phases.
- Developed and maintained technical documentation using
  JavaDoc and UML.
- Resolved integration issues and debugged collaboratively
  developed application components.
- Contributed individual implementations selected by the
  team as the foundation for three of the four development
  phases.

## Project Overview

The completed team application supports five primary user
roles:

- **Students** — submit questions and answers, request
  clarification, receive reviews, exchange private messages,
  and request additional account roles.

- **Reviewers** — provide feedback, manage reviews, and
  communicate privately with students.

- **Staff** — review student interactions, monitor content,
  flag inappropriate material, perform moderation activities,
  and communicate privately with staff and instructors.

- **Instructors** — oversee student and reviewer activity,
  review moderation-related information, and manage
  instructor-specific workflows.

- **Administrators** — manage user accounts, invitations,
  account roles, and administrative requests.

The application integrates role-specific desktop interfaces,
Java application logic, and persistent relational database
operations.

## Technologies

### Application Development

- Java
- JavaFX
- Object-Oriented Programming
- Event-Driven Programming
- Java Collections

### Database Development

- H2 Relational Database
- JDBC
- SQL
- Relational Database Integration
- CRUD Operations
- Prepared Statements

### Software Testing

- JUnit 5
- Automated Unit Testing
- Database Integration Testing
- Custom Java Test Automation
- Positive and Negative Testing
- Robustness Testing
- Functional Testing

### Software Engineering and Design

- Requirements Analysis
- User Stories
- UML Class Diagrams
- UML Sequence Diagrams
- Object-Oriented Design
- JavaDoc
- Iterative Software Development
- Collaborative Software Integration

### Development Tools

- Eclipse
- Git
- GitHub

## System Architecture

The application integrates a JavaFX desktop interface,
object-oriented Java application logic, and an H2
relational database.

The following diagram provides a high-level conceptual
overview of the completed team application.

```mermaid
flowchart TD
    U["Application Users"] --> F["JavaFX Desktop Interfaces"]

    F <--> A["Java Application Logic"]
    A <--> D["Database Access Layer"]
    D <-->|JDBC / SQL| DB[("H2 Relational Database")]

    T["JUnit and Custom Test Automation"] --> A
    T --> D
```

### User Interface

The JavaFX interface provides role-specific screens for
account management, questions and answers, reviewer
feedback, private communication, and content moderation.

Application interactions are handled through JavaFX
controls, event handlers, and dynamically updated views.

### Application Logic

The Java application layer coordinates user interactions,
input validation, domain objects, application workflows,
and database operations.

Object-oriented classes represent application entities
and encapsulate behavior associated with questions,
answers, reviews, users, and messages.

### Database Access

JDBC provides the connection between Java application
functionality and the H2 relational database.

Database access methods support persistent account
information, question-and-answer records, reviews,
private communication, role requests, and moderation
state.

### Automated Testing

JUnit and custom Java testing components exercise
application behavior independently of normal user
interaction.

The test suite includes both application-level
validation tests and database-backed integration tests.

## Individual Contributions by Development Phase

### Phase 1 — Account Management and Input Validation

The team selected my individual implementation as
the foundation for the initial development phase.

My contributions included developing and extending
account setup, user information validation, and
administrative user-management functionality.

I implemented and modified functionality involving:

- Administrator account setup.
- User account creation.
- Invitation-code validation.
- First-name and last-name validation.
- Email-address validation.
- Administrative user listing.
- Searching and sorting user information.
- Automated validation testing.

I also adapted and extended an existing Java test
automation component to evaluate input-validation
functions and database-related application behavior.

This phase established my experience integrating
JavaFX interface development, application validation,
and relational database functionality.

#### Administrative User Management

I developed administrative user-listing functionality, including
searching and sorting account information and navigation to user
profiles. The interface displays account details and assigned roles.

![Administrative user management interface](assets/Admin-User-Management.webp)

### Phase 2 — Question-and-Answer Functionality

The team selected my individual implementation as
the foundation for the second development phase.

The Student Q&A Dashboard was developed collaboratively.
My contributions focused on developing and extending its
functionality and integrating it with the relational database.
Other team members contributed additional CRUD, searching,
filtering, and related application functionality.

I implemented functionality allowing students to:

- Request clarification on existing questions.
- Submit question replies.
- Mark an answer as resolving a question.
- Create a new question based on an existing question.

I also modified associated database functionality
to support these application workflows.

Beyond my assigned implementation, I contributed
additional user stories, completed the implementation
plan, and spent substantial time resolving integration
issues and debugging the merged team code.

This phase required coordinating independently
developed classes, interface functionality, and
database operations.

### Phase 3 — Reviewer Functionality and Role Requests

During the third development phase, I independently
implemented the original reviewer review-management interface
and account-role request interface. The account-role request
functionality was subsequently extended by a teammate.

#### Reviewer Review Management

The reviewer interface allows reviewers to:

- Browse relevant questions and answers.
- View previously submitted reviews.
- Create new reviews.
- Modify existing reviews.
- Delete reviews.

I also extended the student question-and-answer
interface to incorporate review information and
developed supporting database functionality.

#### Account-Role Requests

I developed an interface that allows users to request
additional application roles and view the status of
previously submitted requests.

The implementation incorporates user selection,
application validation, database interaction, and
dynamic presentation of request information.

#### Automated Testing and Documentation

I developed JUnit tests covering reviewer
functionality and account-role requests.

My additional contributions included:

- Completing the user story implementation plan.
- Updating UML class and sequence diagrams.
- Producing JavaDoc documentation for 12 source files.
- Documenting and implementing automated test scenarios.
- Contributing to technical demonstrations.

### Phase 4 — Content Moderation and Application Integration

The team selected my individual implementation as
the foundation for the final development phase.

My contributions focused on staff moderation,
staff and student communication, reviewer functionality,
database integration, automated testing, and
application refinement.

#### Staff Content Moderation

I developed the original Staff Moderation Dashboard and
extended its functionality for reviewing interactions between
students and reviewers during the final development phase.

The moderation interface supports examination of:

- Submitted questions.
- Question clarification replies.
- Potential answers.
- Reviewer feedback.
- Private communication.

![Staff moderation dashboard with sample questions, answers, reviews, and private messages](assets/Staff-Moderation-Dashboard.webp)

Moderation functionality includes:

- Flagging inappropriate content.
- Hiding selected content.
- Flagging inappropriate private messages.
- Muting users.
- Restricting subsequent content creation by muted users.
- Updating content visibility based on moderation state.

These workflows required coordinating user-interface
behavior with persistent database state.

##### Flagging Content and Input Validation

When staff flag content, the application requires a reason.
An empty reason is rejected with a validation message. Once a
review is flagged, a visual indicator and tooltip communicate
the recorded reason.

![Dialog requesting a reason for flagging a review](assets/Staff-Flag-Review.webp)

![Validation error for an empty flag reason](assets/Staff-Flag-Validation.webp)

![Flagged review displaying a flag indicator and reason tooltip](assets/Staff-Flagged-Review.webp)

##### User Muting and Content Visibility

The staff interface requests confirmation before muting a user
and explains that an instructor must reverse the action.
Muted-user content is visually differentiated in the staff view,
and moderation state affects content visibility and posting
behavior in the student and reviewer interfaces.

![Staff confirmation dialog for muting a user](assets/Staff-Mute-User.webp)

![Staff view visually differentiating content from a muted user](assets/Staff-Muted-Content.webp)

#### Student Question-and-Answer Improvements

I extended student functionality to support:

- Private communication associated with questions.
- Unread answer tracking.
- Updated content visibility.
- Application behavior associated with muted users.
- Validation of actions affected by moderation state.

The following screenshot shows the collaboratively developed
Student Q&A Dashboard and my moderation-related improvements,
including the feedback displayed when a muted user attempts
to submit a question.

![Student Q&A Dashboard displaying a posting restriction](assets/Student-Posting-Restriction.webp)

#### Private Messaging Development and Improvements

##### Staff Private Messages

I independently developed the original Staff Private Messages
interface, allowing staff to communicate with other staff
members and instructors.

The original implementation supports:

- Viewing received and sent messages.
- Composing and sending private messages.
- Selecting staff or instructor recipients to pre-populate
  recipient information.
- Manually entering recipient information.
- Replying to received messages.
- Deleting received messages from the inbox.

The final team implementation incorporates subsequent teammate
improvements to inbox deletion behavior and reply-status indicators.

![Staff Private Messages interface with recipient selection, inbox, and message composition](assets/Staff-Private-Messages.webp)

##### Student Messaging Enhancements

I extended existing student messaging interfaces developed
during earlier team project phases.

My modifications included:

- Updating unread-message counts when messages are selected.
- Tracking unread private messages associated with individual
  questions.
- Resolving reply functionality and pre-populating recipient
  and subject fields.
- Adding message subject functionality.
- Supporting recipient selection based on associated questions
  and reviews.
- Expanding the display of available questions, answers, and
  reviews within the message composition interface.
- Integrating private messaging functionality into the Student
  Question-and-Answer Dashboard.

I also developed automated JUnit tests for these messaging
enhancements and their associated database operations.

The following screenshots demonstrate message composition,
successful submission, and unread-message information in the
integrated application.

![Student composing a private feedback message associated with a question](assets/Student-Compose-Message.webp)

![Successful message submission with updated unread count](assets/Student-Message-Sent.webp)

![Student private messages inbox displaying an unread-message count](assets/Student-Private-Messages.webp)

#### Reviewer Functionality Improvements

I extended my original reviewer dashboard implementation to
account for moderation restrictions, content visibility, and
user mute status. These changes prevent muted reviewers from
submitting reviews and exclude hidden content from relevant views.

![Reviewer Dashboard displaying a posting restriction](assets/Reviewer-Posting-Restriction.webp)

#### Database Development

I developed 30 additional database helper methods
during the final development phase.

These methods supported application functionality
related to content moderation, private messaging,
content visibility, user restrictions, and retrieval
of associated application data.

#### Testing and Technical Documentation

My final-phase contributions also included:

- Expanding the automated JUnit test suite.
- Testing functionality developed by other team members.
- Updating the user story implementation plan.
- Refining UML class and sequence diagrams.
- Updating JavaDoc documentation.
- Contributing to final application demonstrations.

## Automated Testing

Automated testing was a significant component of
my individual contributions throughout the project.

I developed more than 85 JUnit test methods covering
application behavior and database-backed functionality.

My testing contributions included scenarios involving:

- Input validation.
- Reviewer feedback management.
- Account-role requests.
- Student question-and-answer functionality.
- Private messaging.
- Unread message tracking.
- Content moderation.
- Content visibility.
- User muting.
- Database retrieval and modification operations.
- Instructor moderation-related functionality.

### Testing Techniques

The JUnit test implementations demonstrate:

- Positive test scenarios.
- Negative test scenarios.
- Normal and robustness testing.
- Expected-result assertions.
- Exception testing.
- Test fixtures.
- Test data initialization.
- Test lifecycle management.
- Database-backed integration testing.

Test setup and cleanup methods support the
initialization of shared test objects and database
connections.

The test suite uses assertions to evaluate returned
values, operation results, expected application state,
and database-backed behavior.

### Collaborative Testing

In addition to testing my own implementations, I
developed automated tests for functionality implemented
by another team member.

This required understanding independently developed
application logic, identifying expected behavior,
and evaluating its interaction with shared database
functionality.

### Custom Test Automation

Earlier in the project, I adapted and extended an
existing Java test automation component to evaluate
application input validation and database-related
operations.

This provided experience with both custom automated
testing and framework-based testing using JUnit.

## Database Development

The application uses an H2 relational database
integrated through JDBC.

Persistent application data includes:

- User accounts and account roles.
- Questions and clarification replies.
- Potential answers.
- Reviewer feedback.
- Private messages.
- Role requests.
- Moderation-related state.
- Content visibility information.
- Message read status.

My database contributions supported multiple
application workflows, including question-and-answer
functionality, reviewer management, private messaging,
and content moderation.

The implementation demonstrates:

- SQL data retrieval and modification.
- JDBC database connectivity.
- Prepared statements and parameterized SQL.
- Relational data management.
- Persistent application state.
- Mapping database results to Java objects.
- Integration between interface functionality and
  database operations.

## Object-Oriented Software Development

The project applies object-oriented programming
and design to model application entities and
organize application responsibilities.

Object-oriented development concepts include:

- Classes and objects.
- Encapsulation.
- Reusable application methods.
- Domain modeling.
- Java collections.
- Separation of application responsibilities.
- Interaction between independently developed
  software components.

JavaFX event handling connects user-interface
actions with application logic and database
operations.

UML class and sequence diagrams were maintained
throughout development to communicate system
structure and application behavior.

## Collaborative Software Engineering

The project required coordinating individual
implementations within a shared team application
across four development phases.

My collaborative contributions included:

- Contributing and refining user stories.
- Developing implementation plans.
- Implementing assigned functionality.
- Integrating independently developed classes.
- Resolving merged-code integration issues.
- Debugging application behavior across components.
- Developing automated tests for shared functionality.
- Testing another developer's implementation.
- Updating software architecture documentation.
- Contributing to project demonstrations and
  technical presentations.

The team selected my individual implementations
as the foundation for three of the four development
phases.

This required adapting my existing application
functionality to accommodate independently
developed team contributions.

### Individual and Shared Development Responsibilities

| Application Area | My Contribution |
| --- | --- |
| Administrator and user account setup | Extended existing interfaces and validation logic |
| Administrative user listing | Developed listing, search, sorting, and profile navigation functionality |
| Student Q&A Dashboard | Developed and extended functionality within a shared team implementation |
| Reviewer Dashboard | Developed original interface and later moderation enhancements |
| Account-role requests | Developed original interface; subsequently extended by a teammate |
| Staff Moderation Dashboard | Developed original interface and final-phase moderation functionality |
| Staff Private Messages | Developed original interface; subsequent deletion and reply-status enhancements were contributed by a teammate |
| Student private messaging | Extended existing team functionality, including unread tracking and context-specific communication |
| Instructor moderation functionality | Developed automated tests for teammate-developed functionality |

The accompanying screenshots illustrate selected functionality
that I independently developed or contributed to within the
integrated team application. Individual and collaborative
contributions are distinguished throughout this case study.

Additional contributions, including database development,
automated testing, software design, integration, debugging,
and technical documentation, are described in the relevant
sections even where corresponding screenshots are not included.

## Software Development Process

### Requirements Analysis

Contributed to identifying, refining, and organizing
application requirements and user stories.

During later development, requirements were
organized into functionality, bug fixes, and
enhancements to support implementation planning.

### Software Design

Contributed to object-oriented application design
and maintained UML class and sequence diagrams as
the application's functionality expanded.

### Implementation

Developed Java application logic, JavaFX interfaces,
validation functions, and JDBC database operations.

### Integration and Debugging

Integrated individual contributions with the team's
shared application and resolved issues arising
from merged implementations.

### Testing

Developed custom Java testing functionality and
automated JUnit tests to evaluate individual and
integrated application behavior.

### Documentation and Communication

Produced JavaDoc documentation, implementation
plans, architecture updates, and technical
demonstration materials.

## Technical Project Scope

The final team implementation included:

| Component | Scope |
| --- | --- |
| Development Phases | 4 |
| Application User Roles | 5 |
| Java Source Files | 75 |
| JUnit and Custom Test Source Files | 22 |
| JUnit Test Methods Across the Team | 166 |
| Relational Database Tables | 14 |

My individually attributed contributions included:

| Contribution | Scope |
| --- | --- |
| Individually Developed JUnit Tests | 85+ |
| Additional Database Methods During Phase 4 | 30 |
| Source Files Documented During Phase 3 | 12 |
| Individual Implementations Selected as Team Foundations | 3 Development Phases |

These metrics describe implementation scope and test development.
The test counts represent implemented test methods, not verified
current passing results or measured code coverage percentages.

## Engineering Skills Demonstrated

### Java Application Development

- Java programming.
- JavaFX desktop application development.
- Object-oriented programming.
- Event-driven application behavior.
- Java collections.
- Input validation.
- Role-specific application interfaces.

### Software Testing

- JUnit 5.
- Automated unit testing.
- Database integration testing.
- Custom test automation.
- Positive and negative testing.
- Robustness testing.
- Exception testing.
- Test assertions and fixtures.
- Test lifecycle management.
- Testing collaboratively developed functionality.

### Database Development

- H2 relational database integration.
- JDBC database connectivity.
- SQL CRUD operations.
- Prepared statements.
- Persistent application data management.
- Database result processing.

### Software Engineering

- Requirements analysis.
- User story development.
- Implementation planning.
- Object-oriented design.
- UML system modeling.
- Iterative development.
- Software integration.
- Debugging.
- Technical documentation.
- JavaDoc.
- Collaborative software development.

## What I Learned

This project strengthened my understanding of
collaborative software engineering across the
software development lifecycle.

Developing functionality within a shared codebase
required understanding the responsibilities and
dependencies of components implemented by
other developers.

The project reinforced the importance of clear
application requirements, maintainable software
design, database integration, and effective
technical documentation.

Developing automated tests for both my own
implementation and another team member's
functionality also strengthened my ability to
evaluate software behavior independently of
its original developer.

The experience provided practical exposure to
iterative development, collaborative integration,
systematic debugging, and automated testing
within a multi-role software application.

## Project Information

| Category | Details |
| --- | --- |
| University | Arizona State University |
| Course | CSE 360 — Introduction to Software Engineering |
| Semester | Spring 2025 |
| Project Type | Collaborative Academic Software Engineering Project |
| Development Phases | 4 |
| Application Type | Java Desktop Application |
| Database | H2 |
| Testing Framework | JUnit 5 |
| My Development Scope | Application Development, Database Integration, Automated Testing, Software Design, Documentation, and Team Integration |

## Source Code Availability

The original source code and academic deliverables
remain private because this application was
developed as collaborative university coursework.

This public repository is a technical portfolio
case study documenting the application's
functionality, technologies, high-level architecture,
and my individual engineering contributions
without publishing the original coursework solution
or my teammates' source code.
