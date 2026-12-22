# AI Usage Log — CIMA

This annex declares the AI assistance used in the project, as required by the course's AI usage policy. In Milestone 1, AI assisted the **iteration of the high-fidelity (HD) interfaces**, starting from the low-fi wireframes delivered on 22 October 2026. After the Milestone 1 review, it assisted the **correction of the HD interfaces** requested in the feedback (artifact 8). In Milestone 2, it assisted the **design of the AI feature's screens** and the **corrections from the heuristic evaluation** (artifact 9).

For each assisted artifact we record the tool, the general instruction we gave, and what we accepted and corrected, with the reason.

---

## Tools

| Tool | What we used it for |
| --- | --- |
| **Claude** with the official **Figma connector** | Building the HD screens in our Figma file and applying the changes we approved. |
| **Claude with a built-in browser** | Measuring the colors, borders and type of a reference website (theirstack.com) that the team proposed as a model. |
| **Claude design skills:** `design-critique`, `accessibility-review`, `ux-copy`, `design-system`, `frontend-design` | Reviewing the HD screens: usability and hierarchy, WCAG accessibility, interface text, consistency of components and tokens, and visual direction. Their findings were proposals; we decided which ones to apply. |

Every change was proposed first and applied in Figma only after the team approved it.

## Assisted artifacts

| Artifact | Screens | General instruction |
| --- | --- | --- |
| 1. Academic Director screens | D1–D5, D2b | Turn the director's wireframes into desktop HD screens with Material 3 components, keeping the structure reason → evidence → human decision. |
| 2. Access and Student screens | G1–G2, E1–E8, E7c | Turn the student's wireframes into mobile HD screens, keeping every reply optional and "Not now, thanks" always available. |
| 3. Peer Tutor screens | T1–T4 | Turn the tutor's wireframes into mobile HD screens where the tutor never sees academic data or why a meeting was requested. |
| 4. Confirmations and feedback | C1–C5, S1–S10 | Add a confirmation before important actions and feedback after them, using Material 3 dialogs and snackbars. |
| 5. Navigable prototype | All HD screens | Connect every screen in scope into a prototype that covers the primary flow and both secondary flows. |
| 6. Visual system | Palette, components, tokens | Define a formal, non-alarming visual system on Material 3 and keep it consistent across all screens. |
| 7. Review against the Laws of UX | D1, D2, D4, E1, E4–E8, T2, T3, C4, S7 | Evaluate the HD screens against the Laws of UX, propose the changes worth making, and show them on a copy of the screens before deciding. |
| 8. Corrections after the Milestone 1 review | All HD screens, navigation components, color variables, text styles | Critique the screens against the review (navigation bar out of place, "wireframe with green") and the text and component contrast we deduced from it, propose fixes with measured contrast, and test them on a copy of the screens before applying them. |
| 9. Human-AI layer and evaluation (Milestone 2) | D3-IA0–IA5, D3-E1–E4, D6, menu, D1b, D5/D5b, E9, E3b, T1, C1–C5, flows page; heuristic response | Design the screens of the AI feature the team chose (assisted draft), with its error states and the changes from the team's self-audit; process the peer heuristic evaluation and propose corrections for the team to select; review all screens for consistency before exporting. |

---

## Decision trace

### 1. Academic Director screens (D1–D5, D2b)

**Accepted**
- **Evidence shown as counts** ("2 unrecorded submissions · 3 weeks") instead of adjectives. *Why:* the director can check a number; "consistent evidence" cannot be checked.
- **"Dismiss" disabled until a reason is chosen**, with its own state (D2b). *Why:* the reason is mandatory, so the screen prevents the mistake instead of reporting it.
- **A rewritten message template**: purpose first, one concrete fact, an invitation to correct a wrong record, and the director's signature. *Why:* a personal, specific message is less likely to make the student feel labeled.

**Corrected**
- The status "No reply · reminder sent" became **"No reply"**. *Why:* CIMA does not send automatic reminders, so the label promised something outside our scope.
- The unread-message badge was red (the Material 3 default); we changed it to **the primary color**. *Why:* red reads as an alert, and nothing in CIMA should look like a risk label.

### 2. Access and Student screens (G1–G2, E1–E8, E7c)

**Accepted**
- **"Propose another time" (E7c)** in the director's proposal. *Why:* the student gets an alternative besides accepting or declining.

**Corrected**
- We **removed the privacy reminders** that had been added to the screens ("Only you can see this message", "León will only see the subject and topic"). *Why:* repeated reminders would fill a real app; privacy comes from what each role can see, not from announcing it.
- A meeting request appeared in "My meetings" (E5) as a confirmed meeting; we changed it to **"Pending" with "Cancel request"**. *Why:* the tutor still has to accept it (T1), so the two screens contradicted each other.
- The proposed student profile (E8) was reduced to **a simple screen** with personal information and notifications. *Why:* the profile icon needed a destination, but no flow in scope needs more.

### 3. Peer Tutor screens (T1–T4)

**Accepted**
- **"Accept"** as the label for a new request (T1), after we questioned it. *Why:* it is the most formal word available for the action.
- **A "Decline" option** next to "Accept" (T1). *Why:* a tutor must be able to say no.
- **Stepper buttons enlarged to 48 × 48 dp** (T3), from the accessibility review. *Why:* the smaller buttons were below the recommended touch target size.

**Corrected**
- The open-meetings switch (T3) had extra elements around it; we asked for **a simpler switch**. *Why:* it added visual weight to a simple on/off setting.

### 4. Confirmations and feedback (C1–C5, S1–S10)

**Accepted**
- **Dialogs only before five actions** that cannot be undone or that reach another person; snackbars after lighter actions. *Why:* confirming everything adds friction without protecting anything.
- **No confirmation on "Not now, thanks".** *Why:* declining must be as easy as accepting; "are you sure?" would pressure the student.
- **The same verb in a button and its snackbar** ("Send proposal" → "Proposal sent"), from the text review. *Why:* the user can link each result to the action that caused it.

**Corrected**
- Snackbars closed after 3 seconds; we changed them to **4 seconds**. *Why:* 3 seconds was too short to read the message.
- The dark background behind dialogs was fully opaque; we set it to **32 % opacity**. *Why:* it hid the screen behind the dialog in the prototype.

### 5. Navigable prototype

**Accepted**
- **Five starting points**: director, student, proposal with a tutor, PAAU referral, and tutor. *Why:* each flow can be shown on its own in the presentation.
- **Dialogs and snackbars as overlays**, with snackbars closing by themselves. *Why:* the prototype shows the real feedback without extra screens.
- **Choosing a dismissal reason in D2 opens a separate screen (D2b)** where "Dismiss" is enabled, instead of simulating the change with variables. *Why:* a separate screen is simpler to maintain and shows the two states clearly when presenting.

### 6. Visual system (palette, components, tokens)

**Accepted**
- **The team's sage darkened** from `#658C7E` to `#4A6F62` for buttons and links. *Why:* the original gave 3.75:1 with white text; the darker tone reaches 5.61:1, above WCAG AA.
- **Sand used only for neutral information**, never for risk. *Why:* in an academic-alert app a warm color could be read as a warning.
- **Repeated pieces turned into local components** (status tag, avatar, data row, stepper) with spacing and radius tokens. *Why:* the screens stay consistent when a piece changes.

**Corrected**
- The first palette was a blue-toned teal ("Petróleo", `#23646F`); we replaced it with **a sage-and-sand palette we chose in Adobe Color**. *Why:* people outside the team found the app too blue, and we wanted a more formal look.
- Tonal buttons and the active menu item used the palette's khaki; we changed them to **a light sage tint**. *Why:* khaki did not feel formal enough for an institutional tool.
- The backgrounds were light gray (`#F2F2F2`, side menu `#EDEDEC`); we moved them **closer to white** (`#F8F8F8`, `#F3F3F2`). *Why:* we wanted lighter backgrounds in the main area and the side menu.

### 7. Review against the Laws of UX (D1, D2, D4, E1, E4–E8, T2, T3, C4, S7)

The review produced a catalog of proposed changes. We applied the accepted ones on a copy of the screens, checked them as a team, and only then moved them to the final screens.

**Accepted**
- **A "Meetings" tab** in the student's bottom navigation. *Why:* students had no way back to a request they had sent.
- **One filtering mechanism in Suggestions (D1)**: status filters with counts, search by name and a subject selector. *Why:* two controls filtered by subject, and incomplete-data cases appeared twice.
- **Grades labeled by evaluation and the whole subject card opening the detail (E1).** *Why:* grades could not be read without opening the detail, and each card repeated two buttons.
- **The chosen day and time inside the request button (E4, E7c).** *Why:* the selection stays visible at the moment of confirming, with one less line to read.
- **No preselected time in the director's message (E6).** *Why:* a preselected option pushes the student to accept, and replying is optional.
- **Help text under the dismissal reason (D2) and "Previous" disabled on the first case.** *Why:* a disabled button should say why, and a control without a destination breaks navigation.

**Corrected**
- The review proposed a different color for each Follow-up status group; after the first version, "waiting" and "closed" looked almost the same, so we **used sand for "waiting"**. *Why:* sand already means "waiting for someone else" in our usage guide.
- The review proposed renaming "Cancel request" only in the dialog; we used **"retire" everywhere** (E4, E5, E7c, C4, S7, T2). *Why:* a verb is only clear if it is the same in the whole product.
- Full-width day and time options were first added only to E4; we **applied them to E6 and E7c too**, and added **modality** to E4 and to the tutor's availability (T3). *Why:* the student should choose a time the same way on every screen, and tutors must be able to say which modalities they offer.
- The review proposed moving the student's profile to an avatar to make room for "Meetings"; we tested it and **kept Profile as a fifth tab, without an avatar**. *Why:* the tutor has Profile in the bar, so for someone with both roles the profile would change place.
- We **rejected removing "Open to other students" from E7c.** *Why:* other students only see the topic of the meeting, not that the director referred the student.
- We **rejected red buttons for destructive actions** in dialogs. *Why:* CIMA avoids alarm colors, and the dialogs already state the consequence.
- We **rejected privacy notes on E1 and E8.** *Why:* they are the kind of repeated reminders we had already removed.

### 8. Corrections after the Milestone 1 review (all HD screens)

The review said the navigation bar felt out of place and the app looked like a wireframe with green; from both we deduced that text and component contrast had to improve. We asked for a critique of the screens first, measured on the exported images, and tried every change on a copy of the screens before applying it.

**Accepted**
- **Navigation rebuilt as CIMA components** (bottom bar and side panel), with a filled green indicator on the active item. *Why:* the old indicator had a 1.05:1 contrast, so the current section could not be seen.
- **Courses (Ramos) replacing Home and Support** in the student's bar. *Why:* support was already reached from each subject, and four tabs are easier to scan than five.
- **Neutral grays with no tint and one saturated green (`#296557`)**, taken from how theirstack.com uses its green. *Why:* the reference showed that pure grays make a single green read as a brand color instead of a gray-green.
- **Colors with meaning**: a status scale (amber, green, gray, neutral), violet for context, an evidence indicator for the director and a color for each person's avatar. *Why:* color now carries information, so the screens are no longer only white and green.
- **Outlined secondary buttons** using the real Material 3 component instead of tonal buttons with borders added by hand. *Why:* the tonal buttons had a 1.22:1 contrast with the card, and a real component is easier to maintain.
- **One set of CIMA text styles with three weights**, replacing two parallel systems. *Why:* 29 % of the texts were not linked to a style, and titles mixed weights.

**Corrected**
- The first proposal tinted all surfaces with sage; we found it **"too green"** and asked for neutral grays instead. *Why:* the problem was how little color carried meaning, not the amount of green.
- Three navigation styles were tested: dark green, white with a border, and sand. We **rejected all three** and asked to look at a reference site. *Why:* none had its own identity, and sand looked the worst.
- Three alternative palettes (pine, plum, ink) were proposed; we **kept our green** and added colors with meaning instead. *Why:* changing the family again would not fix what the review pointed out.
- We tested **the leaf green of another app as the brand color**; we **kept `#296557`** and used the leaf green **only for one avatar**. *Why:* the difference was subtle, and the tutor's avatar should not share the app's color.
- We tested **straighter corners on every component** and **went back to rounded shapes**. *Why:* the straighter shapes looked sharper but colder, and rounded shapes keep CIMA friendly.
- The navigation components first had decorative variants (dark and sand); we **deleted the unused variants and test pages**. *Why:* only what the screens use should stay in the file.

### 9. Human-AI layer and evaluation (Milestone 2)

We designed the screens of the AI feature on the director's desktop flow and processed the peer heuristic evaluation. Every finding was listed first; only the ones we selected were applied in Figma.

**Accepted**
- **Alerts raised by a rule, a list of expressions and a date check, not by the model.** *Why:* a model cannot be trusted to catch its own mistakes, and the director needs to know why something was flagged.
- **Wavy underlines and real buttons in the red and amber alerts.** *Why:* the alerts must be told apart from verified facts without relying on color, and each one needs a clear next action.
- **A permanent *Ajustes de IA* item in the side panel, with a switch to turn automatic drafts off (D3-IA0).** *Why:* the director must be able to work without the AI; the self-audit found no global control (G17).
- **From the self-audit:** a state for partial evidence (D3-IA4), the list of what the draft uses in D6, and *Deshacer último ajuste*. *Why:* they close the high-priority gaps (G10, G1, G6, G9) that could let a wrong fact or a lost edit reach the student.
- **A state for *Mantener la frase* (D3-IA5).** It was found missing when checking the prototype for the live demo: the button did not lead anywhere. *Why:* the contract says the director has the last word on the amber alert, so keeping the phrase must be visible and lead to sending.
- **From the heuristic evaluation:** a weekly calendar in D5, an inbox for the student (E9), *Rechazar* with *Deshacer*, and the evidence tooltip. *Why:* they answered findings that the team considered valid on the current screens.
- **A consistency review before exporting:** names, dates and slots aligned across screens, broken or missing prototype links fixed, and texts moved to the CIMA styles. *Why:* the storyline is read across screens, and a contacted student could not appear as a new suggestion.
- **Keyboard triggers in the Figma prototype** to show each AI state on demand. *Why:* the simulated AI can be shown live without building the model.
- **A final copy review of every screen:** 13 changes that remove lines repeating what the screen already says (the hint under *Motivo* in D2, the counter in D4, *"Corrígelo para poder enviar"* in D3-E1) and give each thing one name (*Tono revisado*, *Inscribirte en PAAU*, *Tutorías PAAU*). *Why:* a repeated line competes with the action it explains, and two names for one thing make people wonder whether they are different.
- **"Asignatura" on every screen instead of "ramo".** *Why:* the interface used both words for the same thing; *asignatura* is the official term and was already in E1. *Curso* was discarded because CIMA already uses it for the year of study (*"cursos superiores"*).
- **Outlined buttons bound to the theme's outline token, and the actions of the AI alerts in the alert's own color.** *Why:* the kit's light border was about 1.5:1 and did not read as a button on gray panels; in D3-E1 the recommended action looked weaker than the secondary ones.

**Corrected**
- The first proposal put four buttons over the draft; we **reduced them to a menu (*Ajustar borrador*) and one button (*Usar plantilla base*)**, and kept the student options in the left column. *Why:* four buttons competed with the message itself.
- The status line said *"4 datos verificados"*; we changed it to **"coinciden con el registro"**. *Why:* "verified" read as a guarantee, and the field label explaining the underline was too technical.
- We decided that **keeping a flagged phrase needs no confirmation** and that **facts edited by the director are not checked again**. *Why:* the warning already did its job, and the director knows what he changed.
- Three versions of the side panel were tested; we chose **version 3c** and removed the thin divider lines. *Why:* the section titles alone were enough to group the items.
- We **kept no AI disclosure to the student**, and added a question to the evaluation plan to test that decision. *Why:* the director reviews, signs and sends every message; telling a student in a sensitive moment could make it feel automated.
- A reminder that the draft learns from edits (G16) was **tested and discarded**, and the guideline was declared Partial. *Why:* the switch is already named *"Aprender de mis ediciones"*, and repeating it on every message added noise.
- A week selector in E4 was tested in two versions and **discarded**. *Why:* the original screen already worked for the example, and the team preferred not to keep iterating on it.
- Five findings of the heuristic evaluation were **not applied** and are justified in the response document. *Why:* actions stay next to the object they affect, color carries meaning in CIMA, and red stays out of the dialogs.
- A copy of the support screen for POO (E3b) was **added**, but a matching request screen was **not**. *Why:* it would change only the subject's name; the request is shown in the Ecuaciones Diferenciales flow.
- The example phrase for the amber alert, *"estás en riesgo de reprobar"*, was **replaced with *"te estás quedando atrás en la asignatura"***. *Why:* it was too blunt for a director to write; a well-meant phrase shows better why the check is useful.
- Disabling *Enviar mensaje* in D3-E2 until the director answers the amber alert was **considered and not applied**. *Why:* the amber check is a suspicion and the director has the last word; only the red alert, which can be checked against the record, blocks sending.

