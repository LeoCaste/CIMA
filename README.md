# CIMA - Confidential Intervention & Mentorship Analytics

An empathetic, privacy-first Early Warning System for academic risk management without stigmatization.

**Universidad de La Frontera · December 2026**

**Links:** [Figma file](https://www.figma.com/design/YpZ6V9DTizmdQKXiYsQVcw) · [Navigable prototype](https://www.figma.com/proto/YpZ6V9DTizmdQKXiYsQVcw?node-id=64-100&starting-point-node-id=64%3A100) · [HD interfaces (PDF)](files/mockups_v2/CIMA_HD_interfaces.pdf)

---

## Index

- [1. Team Identification and Roles](#1-team-identification-and-roles)
- [2. Problem Statement & Proposed Solution](#2-problem-statement--proposed-solution)
  - [2.1. Problem Statement](#21-problem-statement)
  - [2.2. Solution Overview](#22-solution-overview)
- [3. Layer: Strategy](#3-layer-strategy)
  - [3.1. UX Personas](#31-ux-personas)
  - [3.2. Value Proposition Canvas](#32-value-proposition-canvas)
- [4. Layer: Scope](#4-layer-scope)
  - [4.1. Scope Delimitation & Justification](#41-scope-delimitation--justification)
  - [4.2. Benchmarking](#42-benchmarking)
- [5. Layer: Structure](#5-layer-structure)
  - [5.1. Navigation Flow](#51-navigation-flow)
  - [5.2. Customer Journey Map](#52-customer-journey-map)
- [6. Layer: Skeleton](#6-layer-skeleton)
  - [6.1. Paper Low-Fi Sketches](#61-paper-low-fi-sketches)
  - [6.2. Consolidated Wireframes](#62-consolidated-wireframes)
  - [6.3. Key Modification Reasons](#63-key-modification-reasons)
  - [6.4. Explored and Discarded Ideas](#64-explored-and-discarded-ideas)
  - [6.5. Next Iteration](#65-next-iteration)
- [7. Layer: Surface](#7-layer-surface)
  - [7.1. Interface Evolution](#71-interface-evolution)
  - [7.2. Visual System](#72-visual-system)
  - [7.3. High-Fidelity Interfaces](#73-high-fidelity-interfaces)
  - [7.4. Confirmations and Feedback](#74-confirmations-and-feedback)
  - [7.5. Navigable Prototype](#75-navigable-prototype)
  - [7.6. Changes after Milestone 1 Feedback](#76-changes-after-milestone-1-feedback)
- [8. Milestone 2: Human-AI Layer](#8-milestone-2-human-ai-layer)
  - [8.1. AI Feature: Assisted Draft](#81-ai-feature-assisted-draft)
  - [8.2. Autonomy Contract](#82-autonomy-contract)
  - [8.3. Errors and Uncertainty](#83-errors-and-uncertainty)
  - [8.4. Heuristic and Accessibility Evaluation](#84-heuristic-and-accessibility-evaluation)
  - [8.5. Human-AI Guidelines Self-Audit](#85-human-ai-guidelines-self-audit)
  - [8.6. AI Behavior Evaluation Plan (Wizard of Oz)](#86-ai-behavior-evaluation-plan-wizard-of-oz)
- [9. AI Usage Log](#9-ai-usage-log)

> The artifacts above follow the five layers of Jesse James Garrett's
> *The Elements of User Experience* (Strategy → Scope → Structure → Skeleton → Surface).

---

## 1. Team Identification and Roles

* **Leonardo Castellón** — Team Lead
* **Cristobal Ramos** — Analyst
* **Héctor Rosales** — UX/UI Designer

---

## 2. Problem Statement & Proposed Solution

### 2.1. Problem Statement
Educational institutions calculate academic risk indicators based on attendance, grades, and platform usage. However, algorithmically labeling a student as "at risk" carries significant social side effects: public stigmatization, self-fulfilling prophecies, and unintended disciplinary actions.

The challenge involves two main stakeholders with distinct needs—academic directors seeking timely intervention without labeling students, and students seeking discreet support without feeling judged or exposed. Furthermore, the underlying algorithmic model is inherently fallible and contains uncertainty. The design must resolve what information is shown to whom, how algorithmic uncertainty is transparently expressed, and what concrete, empathetic actions are enabled.

### 2.2. Solution Overview
We propose an empathetic, privacy-first academic support platform. Instead of exposing public risk tags or automated disciplinary notices, the solution provides academic directors with uncertainty-aware contact suggestions and non-stigmatizing communication templates. Students gain access to a private self-management portal where they can check their status and discreetly request tutoring support without fear of public exposure.

---

## 3. Layer: Strategy

### 3.1. UX Personas
Each persona was developed to map the needs of our three core stakeholders, ensuring that our intervention model focuses on privacy and reduces the friction to seek help.

#### Claudio Novarro — Academic Director
* **Goal:** Early, confidential intervention without stigmatizing students.
* **Needs:** Clear risk dashboards with explicit uncertainty indicators.
[![UX Persona - Claudio Novarro](files/ux_persons/claudio_novarro.png)](files/ux_persons/claudio_novarro.pdf)

#### José Pérez — First-Year Student
* **Goal:** Pass his initial math and science subjects while privately getting help when he needs it.
* **Needs:** A non-judgmental portal to request discreet tutoring.
[![UX Persona - José Pérez](files/ux_persons/jose_perez.png)](files/ux_persons/jose_perez.pdf)

#### León Castillo — Peer Tutor
* **Goal:** Help junior students and reduce help-seeking friction.
* **Needs:** A privacy-preserving mechanism to receive tutoring requests.
[![UX Persona - León Castillo](files/ux_persons/leon_castillo.png)](files/ux_persons/leon_castillo.pdf)

### 3.2. Value Proposition Canvas
The Value Proposition Canvas bridges user pains/gains with system features, emphasizing algorithmic transparency, discreet support, and non-stigmatizing communication templates.

![Value Proposition Canvas](files/UX-Template-Value-Proposition-Canvas-final.png)

---

## 4. Layer: Scope

### 4.1. Scope Delimitation & Justification
To maintain architectural consistency, traceability, and prevent functional overload, the system scope is strictly delimited to **one primary flow** and **two secondary flows**.

**Included Flows:**
* **Primary Flow:** *Early Risk Identification & Confidential Empathetic Outreach (Academic Director).* The Academic Director reviews contact suggestions together with their evidence and uncertainty, decides whether to contact, keep observing or dismiss with a reason, sends a reason-based message from a template, records the support agreed after a conversation, and follows up only on the contact's status.
* **Secondary Flow 1:** *Getting Support for a Subject (Student).* The student's goal is to get help with a subject without being exposed. The flow has two entry points: on their own initiative, from their private grades and attendance, or from the director's message. Both lead to the same outcome: a meeting with a peer tutor of the program, or the university's PAAU tutoring through an external link. Replying "not now" ends the flow at any point.
* **Secondary Flow 2:** *Attending Meeting Requests (Peer Tutor).* The tutor's goal is to attend the meetings students request. Tutors publish the subjects they help with and their weekly availability, accept or decline each request, and close each meeting recording the topics worked, without ever seeing a student's academic record or why a meeting was requested.

**Assumptions:**
* Every student in the program has access to CIMA, not only those who receive a suggestion, so having the app never signals risk.
* Every contact requires a reason from a closed catalog of observable academic signals; without a reason there is no contact.
* Peer tutors are upper-year students of the program who volunteer to help, including in basic science and math subjects; tutor onboarding happens outside the prototype.
* The university's academic support program (PAAU) stays outside CIMA: CIMA never shares student data with it, and students enroll themselves through an external link.
* CIMA complies with Chile's data protection law in force (Ley 19.628) and is designed according to Ley 21.719, which comes into force on 15 October 2027: every suggestion is decided by a person, tutors see only the subject and topic, and students can ask to correct a record.
* Success is measured by how many students take up the support offered and whether they feel cared for rather than judged, not by a promised increase in retention.
* Academic signals come from existing institutional systems; CIMA does not modify them.
* The Academic Director works on desktop; students and tutors use mobile.

**Out of Scope (Justification):**
* **Direct Course Teacher View:** Excluded to prevent potential classroom bias, unintentional labeling, and privacy leaks during lectures.
* **Automated Sanctions:** The system deliberately omits automated disciplinary notices or penalty workflows to avoid punitive outcomes.
* **Direct Grade Book Modification:** The platform does not alter institutional grade registers or official transcripts.
* **In-App Real-Time Chat between Director and Student:** The first contact is an asynchronous message with guided replies, to avoid pressure on the student and extra load on the director. The face-to-face conversation is kept: the student books it from the director's office-hours agenda.

### 4.2. Benchmarking
The complete competitive benchmark (Civitas Learning, EAB Navigate360, and Salesforce Education Cloud) is consolidated in a single deck, which is the source of truth for this layer.

📄 **[View the Complete Competitive Benchmark Analysis (PDF)](files/benchmark/Benchmark.pdf)**


The deck includes the feature map (map of ideas), the synthetic comparative matrix (9 core UX dimensions), annotated screenshots per tool, key findings, and the design decisions adopted/adapted/avoided. The exploration criteria are summarized in its *Evaluation Dimensions* slide.

#### Feature Map
The feature map defines our market differentiators, including our unique approach to qualitative certainty wording and discreet help channels. Click the image to view the PDF version.

[![Feature Map](files/benchmark/assets/feature_map.png)](files/benchmark/assets/feature_map.pdf)

#### Comparative Matrix
The evaluation covers 9 core UX dimensions. Click the image to view the PDF version.

[![Comparative Matrix](files/benchmark/assets/comparative_matrix.png)](files/benchmark/assets/comparative_matrix.pdf)

> Note: the exploratory benchmark working notes were consolidated into `Benchmark.pdf`, so there is no separate written exploration guideline document.

---

## 5. Layer: Structure

### 5.1. Navigation Flow
The navigation flow covers **all functionalities of the defined scope** (primary flow + two secondary flows), including the sitemap of every screen and the cross-contact points between roles.

**📄 [View the Navigation Flow — Sitemap & Flow (PDF)](files/structure/navigation_flow.pdf)**

[![Navigation Flow — Sitemap & Flow](files/structure/navigation_flow.png)](files/structure/navigation_flow.pdf)

The diagram traces the role-based entry (with a role selector for users who are both student and tutor) and the three flows in scope: Academic Director (Suggestions → Case Review → Contact / Keep Observing / Dismiss → Message → Follow-up, plus the office-hours Agenda where the agreed support is recorded), Student (My Subjects → Subject Detail → Support for the Subject → Request a Meeting → My Meetings, the Director's Message with three replies, the Director's Proposal with a tutor or a PAAU referral, and Profile) and Peer Tutor (My Meetings → Meeting Detail, My Availability and Profile). Six numbered cross-contact points connect the roles: (1) the director's message reaches the student; (2) the student's reply returns to the director's follow-up; (3) choosing to talk books a slot in the director's agenda; (4) the support agreed in the conversation reaches the student as a proposal; (5) a meeting request reaches the tutor without revealing its origin; and (6) closing a meeting updates the director's follow-up only as a status. PAAU is drawn as an external service: CIMA only links to its enrollment. Irreversible actions (sending a message or a proposal, dismissing a case, cancelling a request, marking a no-show) ask for confirmation first.

### 5.2. Customer Journey Map
Traditional Early Warning Systems map only the administrative flow, ignoring the psychological impact on the student. To ensure CIMA remains empathetic and non-stigmatizing, we developed a **Dual-Track Customer Journey Map** to define the necessary touchpoints and interaction requirements before structuring the application.

This map explicitly traces the emotional and actionable parallel paths of both Claudio (Academic Director) and José (First-Year Student), demonstrating the exact moment where the system cross-contacts them without public exposure.

* **Claudio's Track:** Moves from the tension of evaluating a risk alert to the satisfaction of executing a contextual, empathetic outreach without disciplinary friction.
* **José's Track:** Moves from the anxiety of academic struggles to the relief of receiving a supportive message, culminating in the empowerment of using the discreet self-request channel for tutoring.

**📄 [View the Dual-Track Customer Journey Map (PDF)](files/Customer_journey_map.pdf)**

#### Associated Interfaces

Each stage of the journey maps to the high-definition screens that serve it (section 7).

| Journey stage | Claudio (Director) — touchpoint → screens | José (Student) — touchpoint → screens |
|---|---|---|
| Risk detection | Receive a contact suggestion and review the list → **D1** Contact suggestions | Attends classes, unaware of the system → **E1** My subjects, **E2** Subject detail |
| Case assessment | Open the case and decide whether to contact, keep observing or dismiss → **D2** Case review | — |
| Empathetic outreach (cross-contact) | Choose a reason-based template and send it → **D3** Write message (+ confirmation) | Receives a private, supportive message → **E6** Director's message |
| Follow-up support | Follows the contact as a status, holds the conversation and records the agreed support → **D4** Follow-up, **D5** Office-hours agenda | Finds support or confirms the proposal → **E3** Support for the subject, **E4** Request a meeting, **E5/E5b** My meetings, **E7/E7b** Director's proposal |
| Follow-up support (tutor side) | — | The meeting reaches the peer tutor without its origin → **T1** My meetings, **T2** Meeting detail, **T3** My availability |

---

## 6. Layer: Skeleton

### 6.1. Paper Low-Fi Sketches

During Workshop 4, each team member sketched two CIMA processes on paper, with at least two UIs per process. The professor's feedback on these sketches drove the consolidated wireframes in 6.2.

| # | Process | Author | Professor's feedback (summary) | Outcome in the wireframes |
|---|---|---|---|---|
| P1 | Contact a student (Director) | Cristobal Ramos | Unclear reason for contacting the student; sensitive data shown on a phone although directors work at a desk. | Moved to desktop. Every contact now requires a reason from a closed catalog (D1–D3). |
| P2 | Book tutoring (Student) | Cristobal Ramos | Makes sense on mobile; size inconsistencies in the schedule table. | Kept. The table became a day strip with full-width time slots (E3–E4). |
| P3 | Notify a student (Director) | Leonardo Castellón | The first UI gives a quick overview when attending a student; the second barely differs from it. | Quick access to other cases kept as previous/next navigation (D2); the case summary stays above the message (D3). |
| P4 | Update a tutee's progress (Peer Tutor) | Leonardo Castellón | The UIs look alike and the functionality is unclear. | Grade/attendance editing and tutor alerts dropped. The tutor only records the topics worked (T2). |
| P5 | Student overview (Director) | Héctor Rosales | Adequate functionality, clean but basic; cramped controls. | Suggested filters kept as quick filters (D1). Charts and direct referral to a tutor dropped. |
| P6 | Student tips (Student) | Héctor Rosales | When would tips apply? Risk of generic, motivational content and loss of belonging. | Dropped (outside the 1 + 2 flow scope). |

**Cristobal Ramos — P1 and P2**

![P1 Contact a student](files/wireframes/paper/ramos_p1_contact-student.jpg)
![P2 Book tutoring](files/wireframes/paper/ramos_p2_book-tutoring.jpg)

**Leonardo Castellón — P3 and P4**

![P3 Notify a student](files/wireframes/paper/castellon_p1_notify-student.jpg)
![P4 Update a tutee's progress](files/wireframes/paper/castellon_p2_tutor-progress-update.jpg)

**Héctor Rosales — P5 and P6**

![P5 Student overview](files/wireframes/paper/rosales_p1_student-overview.jpg)
![P6 Student tips](files/wireframes/paper/rosales_p2_student-tips.jpg)

### 6.2. Consolidated Wireframes

The sketches were consolidated into 18 wireframes, grouped by role: the Academic Director on desktop and the student and peer tutor on mobile. Rules that are not visible in the interface are kept as design notes outside the frames.

**Figma file:** [CIMA — Wireframes (Figma)](https://www.figma.com/design/YpZ6V9DTizmdQKXiYsQVcw/CIMA-%E2%80%94-Wireframes?node-id=0-1&t=9v6pvlgVqwL3OPY9-1)
**PDF:** [CIMA — Wireframes (PDF)](files/wireframes/CIMA_wireframes.pdf)

| ID | Screen | Role | Purpose |
|---|---|---|---|
| G1 | Sign in | All | Institutional login; each role lands on its own home. |
| G2 | Role selector | Student + tutor | Choose how to enter when a user holds both roles. |
| D1 | Contact suggestions | Director | Cases with reason, trend and level of evidence; incomplete-data cases apart; quick filters. |
| D2 | Case review | Director | Observed signals, sources, period and missing data; contact, keep observing or dismiss with a reason. |
| D3 | Write message | Director | Case summary, editable reason-based template, language check and student preview. |
| D4 | Follow-up | Director | Contact status only (sent, scheduled, support in progress, closed, "not now"); search by name. |
| D5 | Office-hours agenda | Director | Weekly slots that students book when they choose to talk; after the conversation, the director records the agreed support and sends it as a proposal. |
| E1 | My subjects | Student | Own grades and attendance; "find support" on each subject. |
| E2 | Subject detail | Student | Grades, attendance, submissions and "report a wrong record". |
| E3 | Tutoring | Student | Tutoring for the selected subject: tutor, topic, format and seats. |
| E4 | Booking | Student | Day strip and time slots; confirmation summary. |
| E5 | My tutoring · Upcoming | Student | Upcoming sessions; reschedule or cancel. |
| E5b | My tutoring · Past | Student | Past sessions and optional private feedback. |
| E6 | Director's message | Student | Private message with three replies: see tutoring, talk with the director, or "not now". |
| E7 | Director's proposal | Student | Support agreed in the conversation, to confirm or decline ("not now") without consequences. |
| T1 | My sessions | Peer tutor | Booked sessions, without academic data or origin. |
| T2 | Session detail | Peer tutor | Session data; mark as done or no-show and record the topics worked. |
| T3 | My offer | Peer tutor | Subjects, topics, format, seats, weekly availability and most-requested topics. |

![Case review (D2)](files/wireframes/preview_d2_case-review.png)
![Director's message (E6)](files/wireframes/preview_e6_director-message.png)
![Session detail (T2)](files/wireframes/preview_t2_session-detail.png)

### 6.3. Key Modification Reasons

| Change (sketches → wireframes) | Origin | Reason |
|---|---|---|
| Director interface moved from mobile to desktop | P1 feedback | The director's work happens at a desk, and sensitive data should not be handled on a phone. |
| Every contact requires a reason from a closed catalog | P1 feedback | A contact without a reason reads as surveillance; the reason defines the template and the support offered. |
| Contact, keep observing or dismiss only after reviewing the case | Navigation flow review | Human review before intervention (Value Proposition Canvas); "keep observing" is the honest answer to uncertainty. |
| Charts and scores removed from student cards | P1, P5 | They turn students into scores; the benchmark showed numeric risk without margins of error promotes bias. |
| In-app chat replaced by a message with guided replies; the face-to-face conversation is booked from the director's agenda (D5) | P1 | Less pressure on the student and less load on the director; "not now" is always available. |
| Assignment inbox replaced by a tutoring catalog the student books | P2 | Gives the student control and avoids anyone "assigning" help to them. |
| Tutors never see academic data or why a session was booked | P4 | The tutor is a third party; knowing the origin would expose who was flagged. |
| Quick filters (D1) and previous/next case navigation (D2) | P5, P3 | Faster review for a director with little time. |
| The director records the agreed support after a conversation and the student confirms it (D5, E7) | Team review, Customer Journey Map (opportunity 4) | Gives the conversation a concrete outcome; the student keeps the final decision and the tutor still cannot tell the booking came from the director. |
| Topics worked recorded when closing a session (T2) | P4 | Keeps the useful part of "progress update" without exposing grades; feeds the anonymous most-requested topics. |
| Schedule table replaced by a day strip with full-width slots (E4) | P2 feedback | Fixes the size inconsistencies of the table on mobile. |
| Explanatory texts removed from the frames | Team review | Text that only explains the design to the reader would not ship; rules moved to design notes outside the frames. |

### 6.4. Explored and Discarded Ideas

* **Tutor edits grades or attendance and raises alerts (P4):** contradicts the scope (no changes to institutional records) and lets a third party label the student.
* **Direct referral from the director to a tutor (P5):** the tutor would learn who was flagged; replaced by offering the subject's tutoring inside the message.
* **Global student search for the director (P5):** browsing any student is surveillance; the director only sees reason-based suggestions and searches only among contacted students.
* **Rich-text toolbar for messages (P3):** reason-based templates already cover the need.
* **Student tips board (P6):** outside the 1 + 2 flow scope, and at risk of generic, motivational content.

### 6.5. Next Iteration

Ideas evaluated by the team after the low-fi delivery. All of them were carried into the high-fidelity interfaces (section 7.1):

* A tutor-meeting request model → meetings requested by the student and accepted by the tutor (E4, E5, T1).
* Linking the university's existing tutoring (PAAU) instead of duplicating it → PAAU card and referral (E3, E7b).
* Sample subjects aligned with the real curriculum → Object-Oriented Programming, Differential Equations and Calculus across all screens.
* Navigable prototype links in Figma → section 7.5.

---

## 7. Layer: Surface

### 7.1. Interface Evolution

Each key screen went through three stages: the paper sketch (6.1), the consolidated wireframe (6.2) and the high-fidelity interface. The table summarizes what changed between the wireframes and the HD interfaces, and why.

| Change (wireframes → HD) | Screens | Reason |
|---|---|---|
| The tutoring catalog became **Support for the subject**: peer tutors of the program plus a PAAU card | E3 | The university already runs tutoring (PAAU); linking it avoids duplicating it. Program tutors cover what PAAU does not. |
| "Booking a seat" became **requesting a meeting** with a topic and a time, which the tutor accepts | E4, E5, T1 | A request is more honest than a booking: the tutor still has to accept, so the student sees it as *pending* until then. |
| "My offer" became **My availability**; sessions became meetings | T1–T3 | Tutors publish subjects and time blocks, not a product. "Meeting" is the word the director and students already use. |
| The director's proposal splits into **meeting with a tutor** or **PAAU referral** | E7, E7b, D5 | The agreed support has two real outcomes. For PAAU, CIMA only links to enrollment and never shares data. |
| **Profile** screens added | E8, T4 | The bottom navigation and the role selector already pointed to a profile; T4 lets a tutor switch to the student view. |
| Privacy reminders removed from the screens | E6, E7, T1, T2 | Repeated "only you can see this" notes would saturate a real app. Privacy is built into what each role can see instead of being announced. |
| Confirmation dialogs and snackbars added | C1–C5, S1–S10 | Prevent errors before irreversible actions and confirm the result after lighter ones (Nielsen heuristics #5 and #1). |
| Sample subjects aligned with the real curriculum | All | Object-Oriented Programming, Differential Equations and Calculus come from the Computer Engineering curriculum, so the story is consistent across screens. |
| The director's message opens with its purpose, names a concrete fact, invites the student to correct a wrong record and is signed by the director | D3, E6, E7, E7b | Letters with these traits reduced shame in academic-probation studies, and personal outreach works better than institutional notices. |
| Evidence tags show counts instead of adjectives | D1 | "2 unrecorded submissions · 3 weeks" can be checked; "consistent evidence" alone cannot. |
| "Dismiss" stays disabled until a reason is chosen | D2, D2b | The reason is mandatory, so the interface prevents the error instead of reporting it. |
| Tutors can decline a request, and students can propose another time to the tutor | T1, E7c | Both sides of a meeting can say no or suggest an alternative. |
| A **Meetings** tab was added to the student's bottom navigation, next to Profile | E1–E8 | Students had no way back to a request they had sent. Profile stays in the bar, as in the tutor's, so it does not move for someone with both roles. |
| Suggestions keep only status filters with counts, plus search by name and a subject selector | D1 | Two controls filtered by subject, and incomplete-data cases appeared twice. |
| Follow-up statuses use one color per filter group: waiting, in progress, closed | D4 | Statuses of different groups shared the same color. |
| Each grade shows its evaluation, and the whole subject card opens the detail | E1 | Grades were hard to read without opening the detail, and each card repeated two buttons. |
| Day and time are chosen with full-width options, and the chosen time goes inside the button; students choose the modality and tutors say which ones they offer | E4, E6, E7c, T3 | Larger targets, one less line to read, and modality was shown in meetings but could not be chosen. |
| No time comes preselected in the director's message | E6 | A preselected option pushes the student to accept, which contradicts "replying is optional". |
| "Retire request" replaced "cancel" everywhere | E5, E4, E7c, C4, S7, T2 | In a dialog, "Cancel" reads as closing the dialog. |
| Repeated pieces became local components with spacing and radius tokens | All | Tags, avatars, data rows and the stepper are now components, so the screens stay consistent when they change. |
| The teal palette was replaced by sage and sand, with near-white backgrounds | All | Reviewers found the teal version too blue. The team compared a toned-down teal with a sage palette from Adobe Color and chose sage: it reads more formal and supportive and leaves the case content as the focus. |

Each board shows one key flow across the three stages, with the key reasons for its changes:

![Evolution — review a case](files/mockups/evolution/evolution_review-case.png)
![Evolution — contact the student](files/mockups/evolution/evolution_contact-student.png)
![Evolution — find support](files/mockups/evolution/evolution_find-support.png)
![Evolution — peer tutor](files/mockups/evolution/evolution_peer-tutor.png)

### 7.2. Visual System

The screens use the official **Material 3 Design Kit** for Figma, so buttons, fields, dialogs and snackbars are community components with their standard states. Navigation, tags, avatars and the evidence indicator are CIMA's own components, built on the same tokens.

* **Color:** neutral grays with no tint (`#FAFAFA` background, white cards, `#171717` headings, `#525252` secondary text) and **one green, `#296557`**, reserved for actions, the active section and "in progress" states. Because the grays are pure, the green reads as a color instead of blending into them.
* **Colors with meaning:** status tags follow one scale.
  * Amber: needs attention ("No reply", "Pending").
  * Green: in progress.
  * Gray: closed.
  * Neutral: plain information (dates, modality, "Sent").
  * Violet: context ("You teach this course").
  * No screen uses red for a student's situation.
* **Evidence indicator:** three segments plus a label ("consistent", "partial", "incomplete data") show how consistent the data behind a suggestion is. It describes the data, not the student, and only the director sees it.
* **Avatars:** each person keeps a color of their own (violet, light blue, pink, sand, leaf green), as if they had chosen it. No avatar uses the brand green or the amber of "needs attention".
* **Typography:** Roboto with the Material 3 scale and three weights:
  * Regular for text.
  * Medium for labels and buttons.
  * Semibold for titles and the selected item.
  * Every text is linked to a CIMA text style.
* **Shape:** rounded buttons and cards keep the friendly tone the product needs.
* **Contrast:** text meets WCAG 2.1 AA (4.5:1 or higher), and the boundaries of fields, outlined buttons and the active navigation item reach at least 3:1.
* **Platforms:** desktop for the director (1440 × 1024) and mobile for students and tutors (412 × 917).

### 7.3. High-Fidelity Interfaces

**Figma file:** [CIMA — Interfaces HD](https://www.figma.com/design/YpZ6V9DTizmdQKXiYsQVcw)
**PDF:** [CIMA — HD interfaces (PDF)](files/mockups_v2/CIMA_HD_interfaces.pdf)

#### Academic Director (desktop) — primary flow

| ID | Screen | Purpose |
|---|---|---|
| D1 | Contact suggestions | Cases with reason, trend and level of evidence; status filters with counts, search by name and subject selector; a tag when the director teaches the course. |
| D2 / D2b | Case review | Observed signals, sources and period; contact, keep observing or dismiss with a reason (D2b: reason chosen, "Dismiss" enabled). |
| D3 | Write message | Reason-based template, language check, the options the student will see, and a live preview. |
| D4 | Follow-up | Contact status only, colored by group (waiting, in progress, closed); search by name. |
| D5 | Office-hours agenda | Weekly slots; after the conversation, record the agreed support (tutor or PAAU) and send it as a proposal. |

<p>
  <img src="files/mockups_v2/d1_contact-suggestions.png" alt="D1 Contact suggestions" width="49%">
  <img src="files/mockups_v2/d2_case-review.png" alt="D2 Case review" width="49%">
  <img src="files/mockups_v2/d2b_case-review-reason.png" alt="D2b Case review — reason chosen" width="49%">
  <img src="files/mockups_v2/d3-ia0_draft-off.png" alt="D3 Write message (without automatic draft)" width="49%">
  <img src="files/mockups_v2/d4_follow-up.png" alt="D4 Follow-up" width="49%">
  <img src="files/mockups_v2/d5_office-hours.png" alt="D5 Office-hours agenda" width="49%">
</p>

#### Access and Student (mobile) — secondary flow 1

The student's bottom navigation has four tabs: **Subjects** (*Asignaturas*: the student's subjects and the support for each one), **Messages**, **Meetings** and **Profile**.

| ID | Screen | Purpose |
|---|---|---|
| G1 | Sign in | Institutional account. |
| G2 | Role selector | For users who are both student and tutor. |
| E1 | My subjects (Courses tab) | Own grades, labeled by evaluation, and attendance; each card opens the subject detail; find support for each subject. |
| E2 | Subject detail | Grades, attendance and submissions. |
| E3 | Support for the subject | Peer tutors of the program and the PAAU card, opened from each subject. |
| E4 | Request a meeting | Topic, day, time and modality; option to open the meeting to other students. |
| E5 / E5b | My meetings | Pending requests and upcoming meetings, from the Meetings tab; past meetings with optional feedback. |
| E6 | Director's message | Private message with three replies: see support, talk with the director, or "not now". |
| E7 / E7b | Director's proposal | Meeting with a tutor to confirm, or a link to PAAU enrollment; "not now" always available. |
| E7c | Propose another time | The tutor's free slots, to suggest a different time for the proposed meeting. |
| E8 | Profile | Personal information and notifications. |

<p>
  <img src="files/mockups_v2/g1_sign-in.png" alt="G1 Sign in" width="24%">
  <img src="files/mockups_v2/g2_role-selector.png" alt="G2 Role selector" width="24%">
  <img src="files/mockups_v2/e1_my-subjects.png" alt="E1 My subjects" width="24%">
  <img src="files/mockups_v2/e2_subject-detail.png" alt="E2 Subject detail" width="24%">
</p>
<p>
  <img src="files/mockups_v2/e3_subject-support.png" alt="E3 Support for the subject" width="24%">
  <img src="files/mockups_v2/e4_request-meeting.png" alt="E4 Request a meeting" width="24%">
  <img src="files/mockups_v2/e5_my-meetings.png" alt="E5 My meetings" width="24%">
  <img src="files/mockups_v2/e5b_my-meetings-past.png" alt="E5b Past meetings" width="24%">
</p>
<p>
  <img src="files/mockups_v2/e6_director-message.png" alt="E6 Director's message" width="24%">
  <img src="files/mockups_v2/e7_proposal-tutor.png" alt="E7 Proposal — tutor" width="24%">
  <img src="files/mockups_v2/e7b_proposal-paau.png" alt="E7b Proposal — PAAU" width="24%">
  <img src="files/mockups_v2/e7c_propose-another-time.png" alt="E7c Propose another time" width="24%">
  <img src="files/mockups_v2/e8_student-profile.png" alt="E8 Profile" width="24%">
</p>

#### Peer Tutor (mobile) — secondary flow 2

| ID | Screen | Purpose |
|---|---|---|
| T1 | My meetings | New requests to accept or decline and this week's meetings, without academic data or origin. |
| T2 | Meeting detail | Meeting data; mark as done or no-show and record the topics worked. |
| T3 | My availability | Subjects, modalities offered, weekly time blocks, open meetings with a seat limit, and anonymous most-requested topics. |
| T4 | Profile | Personal information, notifications and switch to the student view. |

<p>
  <img src="files/mockups_v2/t1_tutor-meetings.png" alt="T1 My meetings" width="24%">
  <img src="files/mockups_v2/t2_meeting-detail.png" alt="T2 Meeting detail" width="24%">
  <img src="files/mockups_v2/t3_availability.png" alt="T3 My availability" width="24%">
  <img src="files/mockups_v2/t4_tutor-profile.png" alt="T4 Profile" width="24%">
</p>

### 7.4. Confirmations and Feedback

Two levels of feedback, using Material 3 components:

* **Dialog before an action that cannot be undone or that reaches another person:** send a message (D3), send a proposal (D5), dismiss a case (D2), retire a meeting request (E5) and record a no-show (T2). Each dialog names the action and its consequence, and its buttons say what they do ("Send message" / "Review") instead of "OK" / "Cancel".
* **Snackbar after a lighter action:** message or proposal sent, case kept under observation, request accepted or declined, request retired, new time proposed, meeting marked as done, no-show recorded and changes saved. Each one uses the same verb as the button that triggered it ("Send proposal" → "Proposal sent"). It disappears after 4 seconds, is announced to screen readers as a status message, and always repeats information that is also visible on the screen.
* **Accessibility notes in Figma:** dialogs, snackbars, back buttons and the stepper carry annotations for developers: initial focus on the least destructive option, Escape to close, status role for snackbars, accessible names for icon-only buttons and 48 × 48 dp touch targets.
* **No confirmation on "Not now, thanks":** declining must be as easy as accepting; asking "are you sure?" would turn it into pressure.

### 7.5. Navigable Prototype

**▶ [Open the navigable prototype (Figma)](https://www.figma.com/proto/YpZ6V9DTizmdQKXiYsQVcw?node-id=64-100&starting-point-node-id=64%3A100)**

The prototype covers every screen in scope and has five starting points:

1. **Academic Director (primary flow):** suggestions → case review → message → follow-up → agenda and agreed support.
2. **Student:** sign in → role → my subjects → support for the subject → request a meeting → my meetings; director's message, meetings and profile from the bottom navigation.
3. **Student — proposal with a tutor (E7)** and **4. Student — PAAU referral (E7b)**.
5. **Peer Tutor:** my meetings → meeting detail; availability and profile from the bottom navigation.

Links to the external PAAU site are not connected in the prototype.

A sixth starting point, **0 · Demo y evaluación (Mago de Oz)**, runs the AI feature with a simulated AI (see 8.6).


### 7.6. Changes after Milestone 1 Feedback

The Milestone 1 review pointed out three issues:
* The navigation bar felt out of place.
* The app looked like a wireframe with some green.
* Designing for two platforms means more work.

From the first two, we deduced a fourth: some text and components lacked contrast. We measured each point on the exported screens before changing anything.

The corrected screens are in `files/mockups_v2/` (HD screens, `feedback/` for dialogs and snackbars, and the updated PDF). The Milestone 1 originals stay in `files/mockups/` so the before and after can be compared.

| Feedback | What we changed | Screens | Why |
|---|---|---|---|
| The navigation bar felt out of place | The bottom bar and the side panel were rebuilt as CIMA components. Both are white with a thin border, and the active item has a filled green indicator, a white icon and a semibold label. | All | The old bar was a gray band taken from the kit, and the active indicator had a 1.05:1 contrast with it, so it was impossible to tell which section was open. |
| The student's bar had five tabs | **Home** and **Support** were merged into **Courses**, which leaves four tabs: Courses, Messages, Meetings and Profile. | E1–E8 | Support was already reached from each subject card, so the two tabs overlapped. |
| The app looked like a wireframe with green | Neutral grays with no tint, plus one saturated green used only for actions, the active section and "in progress". Status tags gained colors with meaning, cases show an evidence indicator, and each person has an avatar color. | All | Less than 1.3 % of the pixels had any color, and the greenish grays made the sage blend into the background. A first attempt with green-tinted surfaces looked "too green", and a sand navigation looked worse. |
| Text and component contrast (deduced from the comments above) | Secondary text went from `#868686` (3.64:1) to `#525252` (7.8:1). Secondary actions became outlined buttons. Field and button borders went to `#8A8A8A` (3.45:1). | All | Tonal buttons and gray chips had a 1.22:1 contrast with the card, and their shape could not be seen, especially when printed. |
| Typography (our own review) | Two parallel type systems were merged into one set of CIMA text styles, with three weights. Grade labels went from 11 to 12 px. | All | Titles mixed regular and semibold weights, and 29 % of the texts were not linked to any style. |
| Two platforms mean more work | We kept both platforms because each role uses one: the director works on desktop, and students and tutors on mobile. The AI feature, its error screens and the live demo of Milestone 2 live on the director's desktop flow. Mobile only received the corrections above. | — | Removing a platform would remove a role and break the contact points between roles. The colors and components are shared, so each correction was made once for both platforms. |

**Before and after**

![Review a case, director: before and after the review](files/mockups_v2/evolution/evolution_milestone1-review_director.png)

![Student navigation: before and after the review](files/mockups_v2/evolution/evolution_milestone1-review_student-nav.png)

**What improved**

| Element | Before | After |
|---|---|---|
| Active item in the navigation | Almost invisible | Clearly marked |
| Secondary buttons | Hard to tell from the card | Outlined, easy to spot |
| Secondary text | Too light | Darker and easier to read |
| Field borders | Faint | Visible |

---

## 8. Milestone 2: Human-AI Layer

Milestone 2 adds one AI feature to the director's flow and evaluates the whole product. The full documents are in `files/`; this section summarizes them.

### 8.1. AI Feature: Assisted Draft

When the director opens the message for a case (D3), CIMA writes a **personalized first draft** from the case's reason, its facts and the support available for the subject. Every fact is linked to its source, a tone check flags labeling language, and **only the director can send the message**. UI name: *Borrador asistido*.

**Why this feature.** In the Customer Journey Map, the director's lowest point is right before writing the message, and the barrier is *"lack of time to write personalized messages"*. Claudio's persona fears stigmatizing students. A template cannot combine this student's reason, facts and support options without manual editing every time; generating language from structured data is what a language model does well. The risk is contained by design: the AI only writes a draft, and a person reads every word before anything reaches the student.

**Data minimization.** The model receives the student's first name and year, the reason, a summary of the signals (e.g., *"2 entregas sin registrar · 3 semanas"*), the subject and its support, and the director's office hours. It never receives grades, student ID, RUT, email or data about other students.

**What the director sees**

| Screen | What it shows |
|---|---|
| D3-IA1 · Generando borrador | The draft is being written and its facts compared with the record; sending is disabled. |
| D3-IA2 · Borrador asistido listo | Draft labeled *"revísalo antes de enviar"*; underlined facts; *Ajustar borrador* (Más breve, Más cercano, Más formal, Otra versión, Deshacer último ajuste, Ajustes de IA) and *Usar plantilla base*. |
| D3-IA3 · Origen de un dato | Source and freshness of an underlined fact. |
| D3-IA4 · Evidencia parcial | When the evidence is partial, the draft only offers support and cites no data. |
| D3-IA0 · Borrador desactivado | Automatic drafts turned off: base template, with *Activar*. |
| D3-E1 to D3-E4 | The four error states (8.3). |
| D3-IA5 · Frase mantenida | After *Mantener la frase* in D3-E2: the alert closes, the text stays as it was and the message can be sent ([screen](files/mockups_v2/d3-ia5_phrase-kept.png)). |
| D6 · Ajustes de IA | Turn automatic drafts and style learning on or off; what the draft uses, what it does and what it never does. Reached from the side panel or the menu. |

The student receives the message as the director's own (E6), because he reviews, edits, signs and sends it. Disclosing the assistance to a student in a sensitive moment could make a personal message feel automated; the evaluation plan (8.6) tests this decision.

Full specification: [`files/ai-feature-spec.md`](files/ai-feature-spec.md)

<p>
  <img src="files/mockups_v2/d3-ia1_generating.png" alt="D3-IA1 Generating the draft" width="49%">
  <img src="files/mockups_v2/d3-ia2_draft-ready.png" alt="D3-IA2 Draft ready" width="49%">
  <img src="files/mockups_v2/d3-ia3_fact-source.png" alt="D3-IA3 Source of an underlined fact" width="49%">
  <img src="files/mockups_v2/d6_ai-settings.png" alt="D6 AI settings" width="49%">
</p>

### 8.2. Autonomy Contract

Each action is classified by the cost of an error and how reversible it is.

| Action | Level | Cost of an error | Reversible? | Justification |
|---|---|---|---|---|
| Generate the first draft when D3 opens | **Does it and notifies** | Low: only the director sees it | Yes: regenerate, undo, use the base template, or turn automatic drafts off (then it **asks**: *Activar*) | Saves a step on every case; the label makes clear it is a draft. |
| Link each fact to its source | **Does it alone** | Low | Not applicable | It only adds information; it never changes the message. |
| Flag labeling language and propose an alternative | **Asks permission** | Medium: an unneeded change can alter the director's meaning | Yes | The director uses the suggestion or keeps the phrase. |
| Block sending when a fact does not match the record | **Does it and notifies** | High if not blocked | Yes: fix or remove the fact | A false statement about a student cannot go out under the director's name. |
| Learn from the director's edits | **Asks permission** (opt-in) | Medium: tone could drift | Yes: off and reset in D6 | How someone writes is personal data and requires consent. |
| Send the message | **Never does** | Very high: irreversible, reaches the student | No | Contacting a student is a human decision. |
| Choose who to contact or change the reason | **Never does** | Very high | No | The director's judgment in D1/D2, outside the AI's scope. |
| Use grades or data about other students | **Never does** | Very high (privacy) | No | Excluded from the model's inputs. |

### 8.3. Errors and Uncertainty

**Error matrix.** Each AI error is placed by its cost for the director and the student (rows) and by the kind of response designed for it (columns). The higher the cost, the stronger the response, and only an unsupported fact can block sending.

| Cost ↓ · Response → | **Blocks sending** | **Suggests a change** | **Pauses and informs** | **Leaves the fact out** | **Lets the director undo** | **Falls back to the template** |
|---|---|---|---|---|---|---|
| **High** | 🔴 E1 · Unsupported fact *(D3-E1)* | 🟡 E2 · Labeling tone *(D3-E2)* | | ⚪ E6 · Partial evidence *(D3-IA4)* | | |
| **Medium–high** | | | ⚪ E3 · Outdated data *(D3-E3)* | | | |
| **Medium** | | | | | ⚪ E5 · Lost edits *(menu, D3-IA2)* | |
| **Low** | | | | | | ⚪ E4 · Service failure *(D3-E4)* |

**Detail of each error**

| # | Error | Type | Cost for the user | Designed response | Screen |
|---|---|---|---|---|---|
| E1 | The draft states a fact that is not in the record ("3 entregas" when there are 2) | Fabrication (hallucination) | **High:** the student receives a false statement and may feel watched; the director loses credibility | Red wavy underline and alert *"Dato sin respaldo"*, with *Corregir a 2*, *Eliminar la frase* and *Ver registro*. Sending stays disabled until it is resolved. | D3-E1 |
| E2 | The draft (or the director) uses labeling language: "te estás quedando atrás en la asignatura" | Harmful tone (social norms) | **High:** it triggers the shame CIMA exists to avoid | Amber wavy underline with an alternative and a one-line reason: *Usar la sugerencia* or *Mantener la frase* (D3-IA5). It never blocks sending. | D3-E2, D3-IA5 |
| E3 | The data changed after the suggestion (one work is now submitted) | Outdated information (uncertainty) | **Medium–high:** the student would be contacted for a problem that no longer exists | Notice *"Los datos cambiaron desde la sugerencia"*, draft paused, *Actualizar borrador* or *Volver al caso*. | D3-E3 |
| E4 | The draft cannot be generated | System failure | **Low:** it costs time, not trust | After 8 s the base template loads, with *Reintentar*; the director can still send. | D3-E4 |
| E5 | An adjustment (*Más breve*, *Otra versión*…) replaces the director's changes | Loss of user work | **Medium:** the director rewrites, or sends a text he did not review | *Deshacer último ajuste* in the *Ajustar borrador* menu brings back the previous version (added by the self-audit, 8.5). | D3-IA2 (menu) |
| E6 | The case has only partial evidence | Uncertainty in the input | **High** if the uncertain fact were cited as certain | The draft does not mention the uncertain fact and only offers support; the status line says so (added by the self-audit, 8.5). | D3-IA4 |

**Who raises the alerts.** Not the model that writes the draft: a model cannot be trusted to catch its own mistakes, and the director needs to know why something was flagged. The red alert is a **rule** that compares every number, period and subject with the record; the amber alert is a **list of expressions** reviewed with student-support staff; the gray notice is a **date check**. Flagged phrases use a wavy underline, so they can be told apart from verified facts (straight underline) without relying on color.

<p>
  <img src="files/mockups_v2/d3-e1_unsupported-fact.png" alt="D3-E1 Fact not supported by the record (red)" width="49%">
  <img src="files/mockups_v2/d3-e2_labeling-tone.png" alt="D3-E2 Phrase that may sound like a label (amber)" width="49%">
  <img src="files/mockups_v2/d3-e3_data-changed.png" alt="D3-E3 Data changed since the suggestion" width="49%">
  <img src="files/mockups_v2/d3-e4_generation-failed.png" alt="D3-E4 Draft could not be generated" width="49%">
</p>

### 8.4. Heuristic and Accessibility Evaluation

**Heuristic evaluation.** A peer group (Chávez, Arriagada, Colomera) evaluated the prototype with Nielsen's 10 heuristics, rating criticality as severity + frequency. Their evaluation was made on the Milestone 1 version, before the corrections in 7.6. We reviewed every finding against the current screens:

| | Applied | Applied partly | Already solved | Not applied |
|---|---|---|---|---|
| Consolidated findings (12) | 6 | 1 | — | 5 |
| Individual findings (13) | 6 | — | 3 | 4 |

Main changes:
* **D5 became a weekly calendar** with week navigation (D5b shows the next week).
* **New inbox E9 · Mensajes:** the student no longer lands inside the director's message, and is now told when a tutor accepts a request.
* **"Declinar" became "Rechazar"**, and the snackbar offers *Deshacer*.
* **Evidence levels explained** in a tooltip (D1b).
* **"Ahora no, gracias" first in the list**, marked *"\* Siempre incluida"*.
* **Confirming actions are filled buttons** in all dialogs (C1–C5).
* **Clearer labels:** *"Horarios disponibles"* in E4 and E7c, *Ctrl./Cert.* in E1.

Findings not applied are kept on purpose, with the reason in the response document. For example, actions stay next to the object they affect, and color in CIMA carries meaning, so subjects do not get their own colors. We also removed lines that repeated what the screen already said, and ran a final consistency review of names, dates and prototype links across all screens.

Full response: [`files/heuristic-evaluation-response.md`](files/heuristic-evaluation-response.md)

**Accessibility.** We applied the accessibility topics covered in the course to the whole product. Contrast was measured on all 54 screens in Figma, and the issues found (light button borders, gray actions in the AI alerts, a low-contrast dash in E1) were fixed before exporting.

| Need | What CIMA does | Result |
|---|---|---|
| Visual | Text contrast of at least 5:1 (secondary text `#525252`, 7.8:1); button and field borders of at least 3:1 (`Schemes/Outline`); one text style per role, 11 to 36 px | Measured on every screen |
| Visual (color) | Nothing relies on color alone: evidence = bars + word, AI alerts = icon + title + explanation, flagged facts = underline + color | Met |
| Cognitive | One word per concept (*asignatura* everywhere); short notices; confirmation before irreversible steps; *Deshacer* after rejecting a request | Met after the final copy review |
| Cognitive / emotional | The assisted draft flags phrases that may sound like a label; *"Ahora no, gracias"* is always offered to the student | Partly: it depends on the list of expressions |
| Motor | Buttons 40–48 px high; chips keep Material's 48 px touch area | Met on mobile; keyboard order is specified for the coded version |
| Hearing | CIMA uses no sound: every notice is visual | Met |
| Screen readers | Red alert as `role="alert"`, amber alert as `role="status"`, each linked to its phrase with `aria-describedby` | Specified for the coded version (not testable in Figma) |

![Before and after: office hours](files/mockups_v2/evolution/evolution_heuristic-evaluation_office-hours.png)

![Before and after: student messages](files/mockups_v2/evolution/evolution_heuristic-evaluation_student-messages.png)

All before-and-after images: [`files/mockups_v2/evolution/`](files/mockups_v2/evolution/)

### 8.5. Human-AI Guidelines Self-Audit

We audited the assisted draft against the 18 guidelines of Amershi et al. (2019), following the course's six-step procedure. Findings were prioritized by the error they enable.

| | Meets | Partial | Does not meet |
|---|---|---|---|
| First pass | 6 | 10 | 2 |
| After redesign | **15** | **2** | **1** |

Changes made in the prototype:
* **G2:** *"4 datos coinciden con el registro"* instead of "verificados", which read as a guarantee.
* **G7, G17:** *Ajustes de IA* became a permanent item in the side panel, with a switch to turn automatic drafts off (D3-IA0).
* **G8:** *Usar plantilla base* became a button.
* **G10:** new state D3-IA4 for partial evidence.
* **G1, G6:** D6 lists what the draft uses and what it never uses.
* **G9, G12:** *Deshacer último ajuste*, and real buttons in the alerts.

G15 (explicit feedback) and G16 (a reminder that it learns) stay Partial, and G18 (notify changes) stays Does not meet. All three are lower priority, and the reasons are declared in the audit.

Full audit: [`files/hai-self-audit.md`](files/hai-self-audit.md)

<p>
  <img src="files/mockups_v2/d3-ia4_partial-evidence.png" alt="D3-IA4 Partial evidence, added by the self-audit" width="49%">
  <img src="files/mockups_v2/d3-ia0_draft-off.png" alt="D3-IA0 Automatic drafts turned off, added by the self-audit" width="49%">
</p>

### 8.6. AI Behavior Evaluation Plan (Wizard of Oz)

We will validate the assisted draft with a moderated **Wizard-of-Oz** test on the Figma prototype. A team member plays the AI: he fires the responses from a fixed library with a numeric keypad (Figma keyboard triggers), following the same rules as the real system (8.3).

| | |
|---|---|
| Participants | 5 in the director role (academic staff who advise students) · 5 students |
| Director tasks | Send a first message; adjust and undo; resolve the red and amber alerts; review a draft with a problematic phrase **that CIMA does not flag**; explain partial evidence; turn automatic drafts off |
| Student session | How the message is perceived, before and after learning that an AI drafted it |
| Metrics | Completion rate, time on task, time-based efficiency, SUS, verification behavior, error catch rate, trust calibration |
| Key question | After seeing CIMA catch errors, do directors still read the text themselves? |

The prototype has a starting point **"0 · Demo y evaluación (Mago de Oz)"**. Its first screen states that the AI is simulated, and in that mode D3-IA1 waits for the wizard's key (1 normal draft · 2 red alert · 3 amber alert · 4 data changed · 5 failure). The same setup is used in the live demo of the presentation.

Full plan (hypotheses, wizard rules, scripts, metrics, consent and debrief): [`files/wizard-of-oz-evaluation-plan.md`](files/wizard-of-oz-evaluation-plan.md)

---

## 9. AI Usage Log

Declaration and traceability of AI-assisted decisions in Milestone 1 (high-fidelity interfaces) and Milestone 2 (human-AI layer and evaluation).

* **Log file:** [AI-usage-log.md](files/AI-usage-log.md) — tools, assisted artifacts and at least three reasoned decisions per artifact.