# 🎓 AI-Integrated Study Pilot

> **Course:** CSC-225 -- Software Engineering\
> **Department:** Department of Computer Science, Namal University,
> Mianwali\
> **Instructor:** Ms. Asiya Batool\
> **Academic Year:** 2026--2027\
> **Project:** AI-Integrated Study Pilot\
> **Current Deliverable:** Milestone 3 -- Design Report (Version 1.0)\
> **Submission Date:** 28 December 2026

------------------------------------------------------------------------

## 📌 Project Overview

The **AI-Integrated Study Pilot** is an academic task management
application designed to help university students organize assignments,
quizzes, presentations, lab submissions, and other study activities in
one place.

Students often keep track of deadlines through WhatsApp group messages,
handwritten notes, and phone alarms. Important tasks and dates can be
missed when this information is spread across different places. Our
project aims to make this process easier by allowing students to add
tasks using normal text, voice input, or a manual form. An AI service
extracts useful task details, and the student reviews the information
before saving it.

After a task is saved, it appears in the task list, dashboard, and
calendar. The application also schedules reminders before the deadline.
High Priority tasks receive an additional phone alarm at the one-hour
reminder.

The project is being developed in stages. **Milestone 1** established
the project idea, problem, objectives, scope, and proposed development
approach. **Milestone 2** documented the requirements in the Software
Requirements Specification (SRS). **Milestone 3** converts those
requirements into a system design, diagrams, and an interactive Figma
prototype.

------------------------------------------------------------------------

## 🎯 Project Objectives

The project aims to:

-   Provide one place to manage university academic tasks and deadlines.
-   Allow students to enter tasks through text, voice, or a manual form.
-   Use AI to identify task titles, course names, task types, and
    deadline details from natural-language input.
-   Allow students to review and correct extracted information before
    saving.
-   Provide task management features such as viewing, editing, deleting,
    sorting, filtering, and marking tasks as completed.
-   Display academic workload through a dashboard and calendar.
-   Send reminders before deadlines and provide an alarm for High
    Priority tasks.

------------------------------------------------------------------------

## 🧩 Main Features

  -----------------------------------------------------------------------
  Feature                             Description
  ----------------------------------- -----------------------------------
  **Text Input**                      Students can describe a task in
                                      normal words.

  **Voice Input**                     Students can speak a task
                                      description. The recognised
                                      transcript is displayed so it can
                                      be corrected.

  **AI Task Extraction**              The AI service extracts the task
                                      title, course, type, deadline date,
                                      and time where available.

  **Confirmation Form**               Students review and edit extracted
                                      details before the task is saved.

  **Manual Task Entry**               A manual form remains available if
                                      the AI service, internet, or
                                      microphone is unavailable.

  **Task Management**                 Students can view, edit, delete,
                                      complete, reopen, sort, and filter
                                      tasks.

  **Dashboard**                       Displays upcoming tasks and
                                      pending, completed, due-today, and
                                      overdue counts.

  **Calendar**                        Displays tasks in monthly and
                                      weekly views.

  **Reminders and Alarm**             Provides reminders 24 hours and 1
                                      hour before a deadline. High
                                      Priority tasks also trigger an
                                      alarm at the one-hour reminder.

  **Settings**                        Allows the student to change the
                                      default reminder timings.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 📚 Project Development by Milestones

### 🌟 Milestone 1 -- Project Proposal

Milestone 1 introduced the project and established the direction of the
work. The proposal identified the problem of managing academic deadlines
through scattered communication channels, personal notes, and separate
reminders.

It presented the proposed solution: an AI-integrated academic task
management application through which students can enter tasks, organize
deadlines, and receive reminders. The proposal also established the
project objectives, initial scope, development plan, and the need to
take feedback from the Requirement Provider.

The project was planned as a team software engineering project using an
iterative development approach. The proposal provided the foundation for
the requirements documented in Milestone 2.

### 🌟 Milestone 2 -- Software Requirements Specification (SRS)

Milestone 2 translated the project proposal into a formal **Software
Requirements Specification (SRS), Version 1.0**.

The SRS documented:

-   Project scope, purpose, product functions, and user characteristics.
-   Functional requirements for task input, AI extraction, task
    management, dashboard, calendar, and reminders.
-   External interface requirements and system constraints.
-   Performance, security, and other non-functional requirements.
-   Assumptions, dependencies, and limitations.
-   Use cases and Requirement Provider meeting records.

The SRS defines the current project scope as a **mobile application**.
It does not include a website or desktop version, multiple user
accounts, task sharing, integration with university systems or WhatsApp,
email/SMS reminders, or full offline support.

### 🌟 Milestone 3 -- System Design and Prototype

Milestone 3 uses the approved SRS as the basis for the system design.
The Design Report includes:

-   Three-layer system architecture: mobile application, Flask backend,
    and SQLite database, with external AI and phone speech-recognition
    services.
-   Component responsibilities, data storage design, REST interface
    design, and deployment assumptions.
-   Design assumptions, constraints, and key design decisions.
-   Use case diagram and Data Flow Diagrams (DFD) from Level 0 to Level
    2.
-   Five sequence diagrams and three activity diagrams.
-   UML class diagram and component diagram.
-   Paper-based prototype and interactive Figma prototype.
-   Requirement Provider meeting records and a traceability matrix
    connecting use cases, requirements, diagrams, and prototype screens.

The paper prototype contains eight hand-drawn screens. The interactive
Figma prototype contains **103 screens**, including supporting states
and variations. The report presents 16 main screens to show the major
application flows.

The design is intended to guide the implementation work in the next
stage.

------------------------------------------------------------------------

## 🏗️ System Architecture

The design separates the application into three main layers:

1.  **Mobile Application (Frontend):** Contains the Dashboard, Add Task,
    Task List, Calendar, and Settings screens. It also handles voice
    input, communicates with the backend, and manages phone
    notifications and alarms.
2.  **Backend (Flask):** Provides REST API endpoints and handles task
    management, AI task understanding, dashboard and calendar data,
    reminders, validation, and data access.
3.  **Database (SQLite):** Stores task records, reminder records, and
    application settings.

Two external services support the application:

-   **AI Service:** Extracts task details from the text submitted by the
    backend.
-   **Phone Speech Recognition Service:** Converts spoken task
    descriptions into text.

The mobile application communicates with the backend through HTTPS using
JSON REST APIs. The backend communicates with the AI service over HTTPS.
The AI API key remains on the server and is not included in the mobile
application.

### Task Entry Flow

1.  The student enters a task using text or voice, or opens the manual
    form.
2.  For voice input, the phone speech-recognition service converts
    speech into text. The student can correct the transcript.
3.  For text and voice input, the backend sends the task text to the AI
    service for extraction.
4.  The application displays the extracted details in an editable
    confirmation form.
5.  The student reviews the details, sets the priority, and confirms.
6.  The backend validates and saves the task in SQLite.
7.  The system schedules the reminders and displays the saved task in
    the application.

If AI extraction is unavailable or too slow, the student can use the
manual form.

------------------------------------------------------------------------

## 🛠️ Technology Stack

  -----------------------------------------------------------------------
  Component               Technology / Tool       Purpose
  ----------------------- ----------------------- -----------------------
  **UI/UX Design and      Figma                   Designing screens and
  Prototype**                                     interactive application
                                                  flows

  **Frontend**            Mobile App Framework    Building the mobile
                                                  application interface

  **Backend**             Python, Flask           API endpoints and
                                                  application logic

  **Database**            SQLite                  Storing tasks,
                                                  reminders, and settings

  **AI Processing**       External AI API         Extracting task
                                                  information from
                                                  natural-language text

  **Speech Input**        Phone Speech            Converting speech into
                          Recognition Service     text

  **Notifications and     Phone Notification and  Delivering deadline
  Alarms**                Alarm Services          reminders and High
                                                  Priority alarms

  **Version Control**     Git and GitHub          Source control and team
                                                  collaboration

  **Development           Visual Studio Code      Project development
  Environment**                                   
  -----------------------------------------------------------------------

*The design specifies the mobile framework as part of the planned stack;
the final framework selection/implementation is not claimed in this
design README.*

------------------------------------------------------------------------

## ⏰ Reminder Rules

-   Two reminders are scheduled for each pending task: **24 hours** and
    **1 hour** before its deadline.
-   A **High Priority** task also triggers a phone alarm at the one-hour
    reminder.
-   Students can snooze or dismiss reminders.
-   Completing or deleting a task cancels its reminders.
-   Students can change the default reminder timings through Settings.
-   Dates and times are handled using the **Asia/Karachi** timezone.

------------------------------------------------------------------------

## 🗂️ Repository Structure

The repository is organized to keep the milestone documents and design
materials together.

``` text
AI-Integrated-Study-Pilot/
│
├── README.md
│
│
└── report/
    ├── Milestone 1 – Project Proposal
    ├── Milestone 2 – Software Requirements Specification
    └── Milestone 3 – Design Report
```
------------------------------------------------------------------------

## 🎨 Figma Interactive Prototype

The interactive Figma prototype demonstrates the main application
screens and user flows, including task entry, AI processing,
confirmation, task management, calendar, reminders, and settings.

**[Open AI-Integrated Study Pilot -- Figma
Prototype](https://www.figma.com/design/5ytdPI0iAvqkvtQgheGukz/AI-Integrated-Study-Pilot---Prototype?node-id=1-663&t=s8Mo6xl2Pw2L8Jxv-1)**

The prototype includes supporting screens for errors, date and time
selection, and Urdu and Roman Urdu text. The design report displays 16
main screens out of the full 103-screen prototype.

------------------------------------------------------------------------

## 🤝 Requirement Provider and Meetings

**Requirement Provider:** Mr. Haseeb Ahmad Khan\
**Designation:** Lab Engineer, Department of Computer Science\
**Organization:** Namal University, Mianwali\
**Email:** `haseeb.ahmad@namal.edu.pk`

Two Requirement Provider meetings were held during Milestone 3:

  -----------------------------------------------------------------------
  Meeting                 Date                    Main Activity
  ----------------------- ----------------------- -----------------------
  **Meeting 1**           8 December 2026         Review of the
                                                  paper-based prototype
                                                  and discussion of
                                                  screen improvements.

  **Meeting 2**           22 December 2026        Review of the
                                                  interactive Figma
                                                  prototype and its main
                                                  application flows.
  -----------------------------------------------------------------------

Feedback included making the voice transcript editable, keeping the
manual form available as a fallback, making the alarm Snooze and Stop
controls easy to use, improving Urdu text display, and keeping dashboard
counts and navigation clear. The feedback was incorporated into the
interactive prototype.

Scanned handwritten meeting minutes are included in the
`meeting-minutes/` folder.

------------------------------------------------------------------------

## 👥 Project Team

   No.  Name             Registration No.     Email
  ----- ---------------- -------------------- --------------------------
    1   Amna Bibi        `NUM-BSCS-2025-07`   `bscs25f07@namal.edu.pk`
    2   Dua              `NUM-BSCS-2025-14`   `bscs25f14@namal.edu.pk`
    3   Huma Aslam       `NUM-BSCS-2025-20`   `bscs25f20@namal.edu.pk`
    4   Muhammad Bilal   `NUM-BSCS-2025-34`   `bscs25f34@namal.edu.pk`

------------------------------------------------------------------------

## 📌 Project Constraints and Scope Notes

The Milestone 3 design follows the assumptions and constraints
documented in the SRS. These include:

-   The current design is for a mobile application, not a website or
    desktop application.
-   The prototype assumes one student profile and does not implement
    multiple user accounts.
-   There is no LMS, QOBE, or WhatsApp integration.
-   Email and SMS reminders and full offline support are outside the
    current scope.
-   The project uses an existing AI API; the team is not training its
    own AI model.
-   API keys are kept on the backend, communication uses HTTPS, and
    voice recordings are not saved.
-   The design is a semester project prototype, not a claim of a
    completed production system.

------------------------------------------------------------------------

## 📍 Project Status

  -----------------------------------------------------------------------
  Milestone               Deliverable             Status
  ----------------------- ----------------------- -----------------------
  **Milestone 1**         Project Proposal and    Completed
                          initial project         
                          planning                

  **Milestone 2**         Software Requirements   Completed
                          Specification (SRS),    
                          Version 1.0             

  **Milestone 3**         System Design Report,   Completed
                          diagrams, and Figma     
                          prototype               

  **Next Stage**          Implementation and      Upcoming
                          testing based on the    
                          approved design         
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 🔗 Project Repository

**GitHub:**
[AI-Integrated-Study-Pilot](https://github.com/duapervaiz/AI-Integrated-Study-Pilot)

The repository contains the project documentation and supporting design
materials for the milestones. Team members should contribute through
their own GitHub accounts and use clear commit messages.

------------------------------------------------------------------------

## 📝 Conclusion

The AI-Integrated Study Pilot aims to make academic task and deadline
management easier for university students. Across the first three
milestones, the team has moved from the initial project proposal to a
documented set of software requirements and then to a detailed system
design.

Milestone 3 provides the architecture, database and API design,
behavioral and structural diagrams, prototype screens, Requirement
Provider feedback, and traceability between requirements and design.
These materials provide the foundation for implementing and testing the
application in the next stage.

------------------------------------------------------------------------

**Course:** CSC-225 -- Software Engineering\
**Department:** Computer Science, Namal University, Mianwali\
**Instructor:** Ms. Asiya Batool\
**Academic Year:** 2026--2027
