# 🎓 AI-Integrated Study Pilot — Milestone 2

> **Course:** CSC-225 - Software Engineering  
> **Department:** Department of Computer Science, Namal University, Mianwali  
> **Instructor:** Ms. Asiya Batool  
> **Academic Year:** 2026–2027  
> **Deliverable:** Software Requirements Specification (SRS) — Version 1.0  
> **Submission:** November 2026

---

## 📌 Project Overview

The **AI-Integrated Study Pilot** is an intelligent academic task management mobile application designed to help university students organize their assignments, quizzes, presentations, lab submissions, and other academic activities in one centralized platform.

Students often manage multiple deadlines using different channels such as WhatsApp group chats, physical notes, and phone alarms. This project aims to make academic task management easier by offering:

* **Voice & Text Input:** Add academic tasks by typing or speaking. English voice input is supported, while Urdu and Roman Urdu support will be explored where the speech service allows it.
* **AI-Powered Parsing:** Extract task titles, course names (if provided), task types, deadline dates, and deadline times from task descriptions using an external AI service.
* **Task Management:** Add, view, edit, delete, sort, filter, and mark academic tasks as completed.
* **Visual Dashboard & Calendar:** View pending, completed, due-today, and overdue tasks through a dashboard, and track deadlines in monthly and weekly calendar views.
* **Automated Reminders:** Receive reminders 24 hours and 1 hour before task deadlines. High Priority tasks also trigger a phone alarm at the 1-hour reminder.

---

## 🛠️ System Architecture & Tech Stack

| Component | Technology / Tool | Primary Purpose |
| :--- | :--- | :--- |
| **UI/UX Design** | Figma | Designing the mobile app interface, screens, and user interactions |
| **Frontend** | Mobile App Framework (to be selected) | Building the mobile application and its user interface |
| **Backend** | Python, Flask | Handling application logic, routing, and API integration |
| **Database** | SQLite | Storing tasks, reminders, and settings |
| **AI Processing** | External AI API | Extracting task details and deadlines from text input |
| **Speech Engine** | Phone Speech Recognition Service | Converting spoken task descriptions into text |
| **Alerts System** | Phone Notifications & Alarm Features | Showing deadline notifications and ringing alarms for High Priority tasks |
| **Version Control** | Git & GitHub | Code collaboration, issue tracking, and version management |
| **IDE** | Visual Studio Code | Primary development environment |

---

## 📅 Software Development Life Cycle (Agile / Scrum)

The project follows the **Agile methodology using the Scrum framework**, with a 12-month development timeline divided into 2-week sprints. The team maintains a Product Backlog and selects work for each Sprint Backlog based on priorities and feedback from the Requirement Provider.

### Key Project Milestones

* 🌟 **Milestone 1 (Month 1):** Project Proposal Submission & Requirement Provider Agreement
* 🌟 **Milestone 2 (Month 6):** Working Prototype (Core UI, Task Manager & Basic AI)
* 🌟 **Milestone 3 (Month 12):** Fully Integrated System, Field Testing & Final Delivery

### Milestone 2 Deliverable

This folder contains the **Software Requirements Specification (SRS), Version 1.0**, prepared for Milestone 2. It documents the system scope, product functions, user characteristics, constraints, assumptions, functional requirements, external interface requirements, performance requirements, design constraints, system attributes, sample use cases, and Requirement Provider meeting records.

The agreed platform for the current scope is a **mobile application**. The prototype does not include a website or desktop version, multiple user accounts, task sharing, university-system integration, WhatsApp integration, email/SMS reminders, or full offline support.

---

## 👥 Project Team & Requirement Provider

### Team Members

* **Dua** | `NUM-BSCS-2025-14` | `bscs25f14@namal.edu.pk` (Team Representative)
* **Huma Aslam** | `NUM-BSCS-2025-20` | `bscs25f20@namal.edu.pk`
* **Amna Bibi** | `NUM-BSCS-2025-07` | `bscs25f07@namal.edu.pk`
* **Muhammad Bilal** | `NUM-BSCS-2025-34` | `bscs25f34@namal.edu.pk`

### Requirement Provider (RP)

* **Name:** Mr. Shah Haseeb Ahmad Khan
* **Designation:** Lab Engineer, Department of Computer Science
* **Organization:** Namal University, Mianwali
* **Email:** `haseeb.ahmad@namal.edu.pk`

---
