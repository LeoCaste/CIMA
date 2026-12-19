# Heuristic Evaluation — Findings and Response

**Source.** Peer heuristic evaluation of the CIMA Figma prototype by Jonathan Chávez, Joaquín Arriagada and Lucas Colomera (Nielsen's 10 heuristics; criticality = severity + frequency, 0–8). The evaluation was made on the **Milestone 1 version, before the feedback corrections** (section 7.6), so some findings were already solved by then.

**How we decided.** The team reviewed every finding against the current screens and sorted it into one of three outcomes: **Applied** (the screen changed), **Not applied** (kept on purpose, with the reason) or **Already solved** (fixed in the Milestone 1 corrections).

## Consolidated findings

Average criticality is the mean of the three evaluators' scores (n = 3).

| ID | Finding | Heuristic | Avg. criticality | Decision | Change or reason |
|---|---|---|---|---|---|
| 01 | D3: the grey, checked option *"Ahora no, gracias"* is not understood. | Flexibility and efficiency of use | 3.7 | **Applied** | The option is now first in the list and carries an italic note, *"\* Siempre incluida"*: the student can always decline. |
| 02 | C4: the confirming action of an irreversible step does not stand out. | Error prevention | 6.7 | **Applied (partly)** | In all five dialogs (C1–C5) the confirming action is now a filled button, and the dismissive one stays as text. We did not move it to the left or make it red: Material places the confirming action on the right, and red was ruled out in Milestone 1 to avoid an alarming tone. Withdrawing a request is also reversible (the student can ask again). |
| 03 | E5: *Reprogramar* and *Retirar solicitud* should move to a settings section. | Error prevention | 4.7 | **Not applied** | Actions belong next to the object they affect; hiding them in settings makes them harder to find. Withdrawing already asks for confirmation (C4). |
| 04 | E2: *Reportar un dato* has no fill and goes unnoticed. | Consistency and standards | 4.3 | **Not applied** | Each screen keeps one primary action (*Buscar apoyo en esta asignatura*). Reporting is occasional; giving it a fill would make both compete. The help text was shortened instead (see I-9). |
| 05 | D3: several elements compete; the case summary is hard to read. | Aesthetic and minimalist design | 3.7 | **Applied** | The summary now shows the reason on one line and, below it, the same signal tag and evidence indicator used in D1, instead of one long line with four items. |
| 06 | D1: *Evidencia consistente* / *Evidencia parcial* have no explanation. | Consistency and standards | 3.7 | **Applied** | Hovering the evidence indicator opens a tooltip (D1b) that defines the three levels: consistent, partial and incomplete data. |
| 07 | E4: *"Elige un día"* is followed by *"Horario · martes 20"*; it is not clear that these are the tutor's available times. | Consistency and standards | 4.3 | **Applied** | Heading changed to *"Horarios disponibles · martes 20"* in E4 and E7c. |
| 08 | E1: assessments appear as *C1/C2* and *Cert. 1/Cert. 2*. | Consistency and standards | 3.7 | **Applied** | Unified as *Ctrl. 1/Ctrl. 2* and *Cert. 1/Cert. 2*. |
| 09 | E1: the PAAU note repeats in every subject and adds text. | Aesthetic and minimalist design | 4.7 | **Not applied** | The note appears only on subjects with PAAU sessions that week, not on every subject. Helping the student find support is CIMA's purpose on that screen. |
| 10 | E1: abbreviations follow different conventions. | Consistency and standards | 4.0 | **Applied** | Same change as 08. |
| 11 | E1: optional information sits next to the grades. | Aesthetic and minimalist design | 4.7 | **Not applied** | Same reason as 09. |
| 12 | T4: settings and irreversible actions share the same section. | Error prevention | 5.0 | **Not applied** | T4 has no irreversible actions. *Cerrar sesión* is set apart at the bottom, and notification settings inside the profile are a common pattern. |

## Individual findings not in the consolidated list

| ID | Finding | Decision | Change or reason |
|---|---|---|---|
| I-1 | T1: *Declinar* cancels immediately, without confirmation. | **Applied** | The snackbar now offers *Deshacer* (it reads *"Solicitud rechazada"* after I-11). It keeps the flow fast and makes the action reversible. |
| I-2 | G2: *"Tienes dos roles en CIMA"* repeats what the two buttons show. | **Applied** | Line removed. |
| I-3 | D4: statuses use the same color. | **Already solved** | Milestone 1 corrections added a status scale (amber, green, gray, neutral, violet). |
| I-4 | T1: *Declinar* is not prominent. | **Already solved** | It is a text button next to *Ver detalle* and *Aceptar*, as a secondary action should be. |
| I-5 | Subjects should have their own colors or images. | **Not applied** | Color in CIMA carries meaning (status, evidence, context, person). Color per subject would compete with that, and images would be decoration. |
| I-6 | G2: role buttons should have icons. | **Not applied** | Two labeled options are already clear; icons would be decorative. |
| I-7 | E3: *Inscribirte en PAAU* should have a fill. | **Not applied** | It is an external link and a secondary action on the screen. |
| I-8 | D5: the agenda does not read as a calendar and has no week navigation. | **Applied** | D5 became a weekly calendar: an hour grid with each block at its time, a legend (available, scheduled, done), today and the current time marked, and *Anterior · Siguiente* to change week. D5b shows the next week, where the director can see what is already booked. |
| I-9 | D2: *"Datos faltantes: ninguno para este motivo"* is redundant. | **Applied** | The line is now shown only when data is missing. |
| I-10 | E6: the student lands inside the message with no previous view. | **Applied** | New inbox E9 *Mensajes*: the *Mensajes* tab now opens it. It shows the director's message as a short card (*Ver mensaje* opens E6, which has a back arrow) and an *Avisos* list with the tutor's acceptance and the meeting reminder, newest first. Until now, the student was never told when a tutor accepted a request. |
| I-11 | T1: it is unclear what *Declinar* means (cancel a class? turn down an offer?). | **Applied** | Renamed to *Rechazar*; the snackbar now says *"Solicitud rechazada"* with *Deshacer*. |
| I-12 | C4: the wording *Retirar / Mantener solicitud* is unclear. | **Not applied** | *Retirar* is used consistently in E4, E5, C4 and S7. *Cancelar* would clash with the usual dismiss button in dialogs. |
| I-13 | D1: one of the three cards has a different size because of longer text. | **Already solved** | After the Milestone 1 corrections the three case cards have the same height; the tags inside fit their text on purpose. |

## Additional changes from our own review

While answering the evaluation, we looked for other lines that repeated what the screen already said, and removed them:

- **D3-E3:** the status line *"Datos desactualizados · actualiza el borrador antes de enviar"* repeated the alert and the paused-draft bar.
- **D1:** *"3 casos nuevos esta semana"* repeated the *Nuevas (3)* filter and the side-panel counter.
- **E2:** the help text was shortened to *"Si una nota, asistencia o entrega está mal registrada, avísanos."*
