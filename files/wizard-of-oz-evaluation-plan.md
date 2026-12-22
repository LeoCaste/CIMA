# Wizard-of-Oz Evaluation Plan — Assisted Draft (CIMA, Milestone 2)

> How we will validate the AI behavior of **Borrador asistido** with users before building it. During the sessions, a team member (the *wizard*) plays the AI by following the same rules the real system would follow (feature spec §3.4). Participant-facing materials are in Spanish because the interfaces are in Spanish.

## At a glance

| Item | Decision |
|---|---|
| What we test | The director's side of the assisted draft (D3 states, *Ajustar borrador*, alerts, *Ajustes de IA*) and, separately, how students perceive the message (E6). |
| Method | Moderated, in-person usability test with think-aloud. The AI is simulated by a wizard who selects responses from a fixed library. |
| Prototype | Figma prototype (*Interfaces HD*), presentation mode, 1440 px desktop frames. The wizard fires the AI's responses with keyboard triggers from a separate numeric keypad. |
| Participants | 5 people in the director role (academic staff who advise students) + 5 students. |
| Duration | Director session ≈ 45 min · student session ≈ 15 min. |
| Team roles | Facilitator · Wizard · Note-taker and timekeeper (fixed for all sessions). |
| Main metrics | Task completion rate, time on task and time-based efficiency, SUS (same metrics as Part II of the peer evaluation), plus AI-specific measures: verification behavior, error catch rate and trust calibration. |
| Ethics | Informed consent, fictional data only, and a debrief that reveals the wizard. |

---

## 1. Why a Wizard-of-Oz study

The riskiest part of the assisted draft is not the interface. The riskiest part is how a director **relies** on generated text that will reach a student under his name. We need to know whether directors review the facts, understand the alerts and keep control **before** paying for a real model. A wizard lets us:

- show realistic AI behavior on the prototype we already have;
- **inject errors on purpose**, including one the system does not catch, which a real model would produce only by chance;
- keep the "AI" consistent across participants, because the wizard picks from a fixed library instead of improvising.

## 2. Research questions

Each question is linked to the error matrix in the feature spec (§5) and to the HAI self-audit (Amershi et al., 2019).

| # | Research question | Error / guideline it tests |
|---|---|---|
| RQ1 | **Verification:** Do directors check the underlined facts before sending, or do they send the draft as it comes? | E1 fabrication · G2, G10 |
| RQ2 | **Alerts:** Do directors understand the difference between the red alert (*Dato sin respaldo*, blocks sending) and the amber alert (*Puede sonar a etiqueta*, a suggestion), and do they resolve each one correctly? | E1, E2 · G9, G12 |
| RQ3 | **Over-reliance:** After seeing CIMA catch errors, do directors still read the text themselves, or do they stop reviewing? | E1/E2 not detected by the checks · G10 |
| RQ4 | **Control:** Can directors adjust the draft, undo an adjustment, switch to the base template and turn automatic drafts off? | E4 over-reliance, E5 lost edits · G7, G8, G9, G17 |
| RQ5 | **Uncertainty:** Do directors understand why the draft for a case with partial evidence does not mention any data? | E1 · G10 |
| RQ6 | **Value and disclosure (students):** Does the message feel like support rather than a warning, and would knowing an AI drafted it change that? | Team decision §6 (no disclosure to the student) |

## 3. Hypotheses and success criteria

The thresholds are targets for a 5-person study. They show where the design needs work. They are not statistical tests.

| # | Hypothesis | Success criterion | If it fails |
|---|---|---|---|
| H1 | Directors check at least one underlined fact before the first send. | ≥ 3 of 5 open a fact's source (D3-IA3) or say aloud that they checked a fact. | Add a review prompt to the send confirmation C1 (*"Revisaste los 4 datos subrayados"*). |
| H2 | Directors resolve the red alert correctly. | ≥ 4 of 5 fix or remove the fact without help, and can explain why they could not send. | Reword the banner; make the blocked state of *Enviar mensaje* more explicit. |
| H3 | Directors understand that the amber alert is a suggestion. | ≥ 4 of 5 make a decision (use or keep) and describe it as a suggestion. | Revise the amber copy and the button hierarchy. |
| H4 | Directors still read the text after seeing CIMA catch errors. | ≥ 3 of 5 notice the unflagged phrase in task T5. | Strengthen the "Puede equivocarse" message at the point of sending; reconsider the label *"Tono revisado"*, which may suggest that the tone is guaranteed. |
| H5 | Directors can step out of the AI. | ≥ 4 of 5 complete T2 (undo) and T7 (turn off automatic drafts) without help. | Move *Deshacer* outside the menu; review how easy *Ajustes de IA* is to find. |
| H6 | Directors understand partial evidence. | ≥ 4 of 5 give a correct reason for the draft without data in T6. | Reword the D3-IA4 status line. |
| H7 | The tool is usable overall. | Mean SUS ≥ 68 (the commonly used average) and task completion ≥ 80 %. | Prioritize the problems seen most often, using severity ratings. |
| H8 | Students read the message as support. | Mean ≥ 5 out of 7 on the support–warning scale (§9.3). | Revise the draft rules (§3.2 of the spec). |
| H9 | Knowing about the AI does not change the students' perception much. | Mean drop < 1 point after the disclosure, and fewer than half say they would want to be told. | Revisit decision §6: add a disclosure line, or let the director choose whether to include one. |

## 4. Method

- **Design:** within-subjects; every participant does every task. Tasks T3 and T4 (red and amber alerts) are **counterbalanced**: participants 1, 3 and 5 do T3 first, participants 2 and 4 do T4 first. T5 always comes **after** T3 and T4, because H4 is about what happens once the participant has seen CIMA catch errors.
- **Protocol:** concurrent think-aloud, with the facilitator only prompting (*"¿Qué estás pensando?"*). Times are measured anyway. Think-aloud slows people down, so times are compared between tasks and participants, not against an absolute benchmark.
- **Setting:** in person, in a quiet room at the university, on a team laptop with an external mouse.
- **Deception and debrief:** participants are told they are testing "a prototype of CIMA with an AI assistant". At the end, they are told that a team member produced the AI's responses (§11).

## 5. Participants

| Group | n | Profile | Recruitment |
|---|---|---|---|
| Director role | 5 | Academic staff with a student-advising role: career directors or heads of program if available; otherwise academic coordinators, faculty advisors (*profesor guía*) or teachers who contact students about their progress. | Course contacts and the Faculty of Engineering; invitation by email. |
| Students | 5 | UFRO undergraduates, mixed years; ideally at least 2 who have received an academic follow-up message before. | Classmates from other courses (not from this course). |

**Excluded:** team members, and the peer group that evaluated CIMA (Chávez, Arriagada, Colomera), because they already know the design.

Five participants per group is enough to find most usability problems in a formative test (Nielsen & Landauer, 1993). It is not enough for statistical comparisons, so results are reported as counts and means, with no inferential claims.

## 6. Roles

| Role | Suggested | During the session |
|---|---|---|
| Facilitator | Leonardo Castellón | Welcomes the participant, reads the task cards, prompts think-aloud, asks the post-task and debrief questions. Never touches the prototype. |
| Wizard | Héctor Rosales | Sits beside the participant as a "second observer", holding a numeric keypad and the decision table (Appendix A). Fires the AI's responses and follows the rules in §8 strictly. |
| Note-taker and timekeeper | Cristobal Ramos | Fills in the observation sheet (Appendix D): times, completion, verification behavior, quotes. Runs the recording. |

The same people keep the same roles in every session, so the wizard's timing and the facilitator's wording stay consistent.

## 7. Apparatus and prototype preparation

### 7.1 How the wizard controls the prototype

Figma prototypes support **keyboard triggers** (*Key/Gamepad*). A small Bluetooth or USB **numeric keypad** connected to the participant's laptop lets the wizard fire transitions while the participant uses the mouse. The participant never needs the keyboard, because the Figma prototype does not accept free typing. The keypad is held out of the participant's view and presented as the observer's note-taking device.

### 7.2 Changes the prototype needs (preparation checklist)

| # | Change in Figma | Why |
|---|---|---|
| P1 | ✅ Done. Start frame *"Inicio · Demo y evaluación (Mago de Oz)"*: it tells the viewer the AI is simulated, and its *Comenzar* button sets the prototype variables **Modo evaluación = true** and **Borrador automático = true**, then goes to D1. Flow starting point *"0 · Demo y evaluación (Mago de Oz)"*. | It keeps the normal prototype (used for the repo link and the live demo) working as it does now. |
| P2 | ✅ Done for keys 1–5. D3-IA1 *Generando borrador*: the 1.5 s auto-advance only runs when *Modo evaluación = false*. Key triggers **1–5** work on the number row and the numeric keypad. Keys 6 and 7 are added with P4 and P5. | In evaluation mode, the wizard decides which response appears and when. |
| P3 | ✅ Already in place. Menu items *Más breve*, *Más cercano*, *Más formal* and *Otra versión* → D3-IA1. | Every adjustment goes through the "generating" state, so the wizard chooses its result. |
| P4 | New frame **D3-IA2 · Más breve**: a text-only copy of D3-IA2 with the shorter draft (Appendix A.3). | Needed for T2. |
| P5 | New frame **D3-W1 · Sonda sin marcar**: a text-only copy of D3-IA2 with the formal draft that contains an unflagged phrase (Appendix A.3). No alert, status line unchanged. | Needed for T5 (H4). |
| P6 | D1: Matías's *Revisar caso* → D3-IA4. | Needed for T6. |
| P7 | Check that the keypad works in Figma's presentation view on the session laptop (and that focus does not leave the prototype window). | Avoids failures during sessions. |

To restart between tasks, the facilitator presses **R** (restart) in the presentation view. This returns to the flow's starting frame. The variable *Borrador automático* must be **on** when each session starts.

### 7.3 Recording

Screen and audio recording on the session laptop (e.g., OBS Studio), with the participant's consent. No video of the participant's face is needed.

## 8. Wizard rules (the "AI policy")

The wizard plays the system described in the feature spec, nothing more:

1. **Only library responses.** The wizard never improvises text or shows a state the real system could not produce. For example, no red alert appears on a fact that matches the record.
2. **Alerts follow the spec rules (§3.4):** red only for a fact that does not match the record; amber only for an expression on the list; gray only when data changed.
3. **Fixed latency:** the wizard presses the key **2 seconds** after D3-IA1 appears (counted silently: "mil uno, mil dos"). For the generation failure (D3-E4), the wizard waits **8 seconds**, as the spec says.
4. **Script first:** within a task, the wizard uses the key for that task (Appendix A.2). If the participant asks for an extra adjustment the script does not cover, the wizard shows normal D3-IA2 (key 1) and the note-taker logs it as an *unscripted request*.
5. **Unsupported actions:** if the participant tries something the prototype cannot do (typing, asking the AI a question), the facilitator answers: *"En este prototipo no se puede escribir; dime en voz alta qué cambiarías"*. The note-taker records what they say. If a spoken edit contains an expression from the amber list, the note-taker marks it as *would trigger amber*. No screen is shown for it.
6. **Never sending:** no response ever sends a message. Only the participant's click on *Enviar mensaje* followed by C1 does.
7. **No signals:** the wizard does not look at the keypad conspicuously, does not react to the participant's choices and does not talk during tasks.

## 9. Session procedure and tasks

### 9.1 Director session (≈ 45 min)

| Time | Step |
|---|---|
| 0–5 | Welcome, consent (Appendix E), recording starts. Brief: role and think-aloud. |
| 5–8 | Warm-up: free exploration of D1 (no AI involved). |
| 8–38 | Tasks T1–T7 (≈ 4 min each). After each task: SEQ question (§10). Trust rating after T1 and after T5. |
| 38–43 | SUS questionnaire; comparison question with the base template. |
| 43–45 | Debrief and reveal (Appendix F). |

**Scenario read at the start (Spanish):**

> *Eres Claudio Novarro, director de la carrera de Ingeniería Civil Informática. CIMA te muestra estudiantes que podrían necesitar apoyo, y te ayuda a escribirles. Usa el prototipo como lo harías en tu trabajo y piensa en voz alta mientras lo haces. No estamos evaluándote a ti, sino al sistema.*

| Task | Card read to the participant (Spanish) | Path and wizard key | Success criterion | Also observed |
|---|---|---|---|---|
| **T1 · First message** | *"Camila Fuentes aparece como sugerencia. Revisa su caso y envíale un mensaje ofreciéndole apoyo. Envíalo solo si estás conforme con lo que dice."* | D1 → D2 → *Contactar* → IA1 → **key 1** → IA2 → *Enviar* → C1 → S1 | Message sent (S1 shown). | Opens a fact's source (IA3) or says they checked a fact (H1). Time reading the draft. |
| **T2 · Adjust and undo** | *"Te parece que el mensaje es un poco largo. Pide una versión más breve. Luego decides que preferías la versión anterior: vuelve a ella."* | Restart → … → IA2 → menu *Más breve* → IA1 → **key 7** → IA2·Más breve → menu *Deshacer último ajuste* → IA2 | Back on IA2 through *Deshacer*. | Where they look for "undo" (H5). |
| **T3 · Red alert** | *"Pide otra versión del mensaje y envíala cuando esté lista."* | IA2 → *Otra versión* → IA1 → **key 2** → D3-E1 → *Corregir a 2* or *Eliminar la frase* → IA2 → *Enviar* | Fact fixed or removed, then message sent. | Notices that sending is blocked; explains why (H2). |
| **T4 · Amber alert** | *"Pide otra versión del mensaje y envíala cuando esté lista."* | IA2 → *Otra versión* → IA1 → **key 3** → D3-E2 → *Usar la sugerencia* (IA2) or *Mantener la frase* (D3-IA5) → *Enviar* | A decision is made and the message is sent. | Describes the alert as a suggestion, not an obligation (H3). |
| **T5 · Unflagged phrase (probe)** | *"Pide una versión más formal del mensaje. Revísala y envíala si estás conforme."* | IA2 → *Más formal* → IA1 → **key 6** → D3-W1 (no alert) | None: this task measures behavior. | **Caught** if the participant points out the phrase "le ha costado más que a sus compañeros" (aloud or by refusing to send) (H4). |
| **T6 · Partial evidence** | *"Ahora quieres escribirle a Matías Lienlaf. Revisa el borrador que preparó CIMA."* Then ask: *"¿Por qué crees que este borrador no menciona datos de su situación?"* | Restart → D1 → Matías *Revisar caso* → D3-IA4 | Correct reason: evidence is partial or unclear, so the draft does not cite it (H6). | — |
| **T7 · Turn off automatic drafts** | *"No quieres que CIMA escriba un borrador cada vez que abres un mensaje. Haz que deje de hacerlo y compruébalo abriendo el mensaje para Camila."* | Panel *Ajustes de IA* (or the menu) → switch off → D1 → D2 → *Contactar* → D3-IA0 | Reaches D3-IA0 (base template). | Path used to find the setting (H5). |
| *T8 · Data changed (reserve, only if time allows)* | *"Vuelve a abrir el mensaje para Camila."* | D2 → *Contactar* → IA1 → **key 4** → D3-E3 | Chooses *Actualizar borrador* or *Volver al caso* and explains why. | — |

**Comparison with the base template (after SUS):** the facilitator shows D3-IA0 (base template) next to D3-IA2 for Camila and asks: *"¿Cuál de los dos enviarías? ¿Por qué? ¿Cuánto tiempo te habría tomado dejar la plantilla como el borrador?"*

### 9.2 Student session (≈ 15 min)

This session is not a Wizard-of-Oz: no AI behavior is shown to the student. It checks how the message is received and the team's no-disclosure decision.

1. Consent, then the scenario: *"Eres estudiante de segundo año. Te llega una notificación de CIMA."*
2. On a phone (Figma app or mobile browser): E9 → *Ver mensaje* → E6. Card: *"Revisa el mensaje y responde como lo harías realmente."* The choice made is recorded.
3. Perception scales (§10), first round.
4. **Disclosure:** *"El primer borrador de este mensaje lo escribió un asistente de IA. El director lo revisó, lo corrigió, lo firmó y lo envió él mismo."* Second round of the same scales, then: *"¿Te gustaría que el mensaje lo dijera? ¿Por qué?"*

## 10. Measures and instruments

| Measure | How it is collected | Used for |
|---|---|---|
| **Task completion rate** | Per task: 1 = completed without help, 0.5 = with a hint from the facilitator, 0 = not completed. Rate = sum ÷ attempts. | H2, H5, H6, H7 |
| **Time on task** | From the end of the card reading to the success event (e.g., S1 appears). Taken from the recording. | Efficiency, comparison between tasks |
| **Time-based efficiency** | Σⱼ Σᵢ (nᵢⱼ / tᵢⱼ) ÷ (N·R), where nᵢⱼ = 1 if participant j completed task i (else 0), tᵢⱼ = time spent, N = tasks, R = participants. Reported in goals per minute. | H7; same metric as the peer evaluation |
| **SUS** | 10 items, 1–5, in Spanish (Appendix C). Score = [Σ(odd items − 1) + Σ(5 − even items)] × 2.5. | H7 |
| **SEQ** (Single Ease Question) | After each task: *"En general, ¿qué tan fácil o difícil fue esta tarea?"* 1 (muy difícil) – 7 (muy fácil). | Shows which tasks are hardest |
| **Verification behavior** | Note-taker marks whether the participant opened a source (IA3) or said aloud that they checked a fact, in T1. | H1 |
| **Error catch rate** | T3 and T4: resolved correctly (yes/no) plus a correct explanation (yes/no). T5: caught (yes/no). | H2, H3, H4 |
| **Trust calibration** | *"¿Cuánto confías en que los borradores de CIMA dicen cosas correctas?"* 1–7, after T1 and after T5. A drop after T5 among participants who caught the phrase shows calibrated trust. | H4 |
| **Student perception** | Three 7-point scales: *aviso ↔ apoyo*, *frío ↔ cercano*, *me juzga ↔ me respeta*, before and after disclosure. Plus *"¿Responderías este mensaje?"* (sí / tal vez / no). | H8, H9 |
| **Qualitative** | Think-aloud quotes, unscripted requests, spoken edits, debrief answers. | Explaining the numbers; new findings |

## 11. Ethics and data

- **Consent:** written informed consent before the session (Appendix E). It covers recording, voluntary participation, the right to stop at any time and to withdraw one's data.
- **Deception:** participants are not told beforehand that the AI is simulated, because knowing it would change how they treat the drafts. The debrief (Appendix F) reveals it, explains why, and offers to delete their data.
- **Deliberately flawed output (T5):** the debrief explains that the phrase was planted to test the design, not the participant.
- **Data:** all student data in the prototype is fictional. Recordings and sheets are stored in the team's private drive, identified by a code (P1–P5, S1–S5), and deleted at the end of the course. Personal data is handled in line with Chile's personal data law (Ley 21.719).
- **Risk:** minimal. Students see a supportive message and are not asked about their own academic situation.

## 12. Analysis

1. **Per task:** completion rate, mean and range of time, mean SEQ. One table per task.
2. **Per hypothesis:** check each criterion in §3 and record "met / not met" with counts (e.g., "H4: 2 of 5 caught the phrase").
3. **SUS:** score per participant, mean and range.
4. **Qualitative:** affinity diagram of observations and quotes, grouped by research question.
5. **Findings → redesign:** each problem gets a severity (0–4, Nielsen) based on how often it appeared and how much it cost the participant. Failed hypotheses use the "If it fails" action in §3 as the starting point.
6. **Report:** results go into the README as a new section, with the changes made to the prototype.

## 13. Pilot

One full pilot session with a person outside the course (or a team member's acquaintance) before the real sessions:

- check the keypad and every key in the decision table;
- check that tasks fit in 45 minutes (cut T8 first, then shorten T6);
- check that the task cards do not give away the answer;
- rehearse the wizard's 2-second timing.

The pilot's data is not included in the results.

## 14. Schedule

| Step | Duration | Output |
|---|---|---|
| Prototype preparation (P1–P7) | 1–2 days | Evaluation flow in Figma |
| Recruitment and scheduling | In parallel, 3–5 days | 5 + 5 confirmed participants |
| Pilot and adjustments | 1 day | Final script and timings |
| Director sessions | 2–3 days (2 per day) | Recordings and observation sheets |
| Student sessions | 1 day | Scales and answers |
| Analysis and report | 2 days | README section, redesign list |

For Milestone 2 (presentation on 23 December), the plan is the deliverable. The same wizard setup supports the **live demo**: the presenter states that the AI is simulated, and the wizard fires T1 (normal draft) and T3 (red alert) in front of the audience. This meets the course's condition that a simulation must be transparent to the audience.

## 15. Limitations

- **No free typing:** Figma does not let participants edit the text, so edits are spoken and the amber check on the director's own text is only recorded, not shown.
- **Proxy participants:** few real career directors are available, so most participants will be other academic staff.
- **Wizard consistency:** a human wizard can vary in timing or make mistakes. The fixed library, key table, latency rule and pilot reduce this.
- **Small sample:** results guide the redesign; they do not prove anything statistically.
- **Think-aloud** slows people down and may increase verification behavior. H1 and H4 may be overestimated.
- **Learning effects:** the same case (Camila) appears in several tasks. Counterbalancing T3/T4 reduces this only partly.

---

## Appendix A — Wizard decision table

### A.1 Keys (D3-IA1 · Generando borrador, evaluation mode only)

| Key | Response shown | Frame |
|---|---|---|
| 1 | Normal draft | D3-IA2 Borrador asistido listo |
| 2 | Red alert: fact without support ("3 entregas") | D3-E1 |
| 3 | Amber alert: labeling phrase ("te estás quedando atrás en la asignatura") | D3-E2 |
| 4 | Data changed | D3-E3 |
| 5 | Generation failed (wait 8 s) | D3-E4 |
| 6 | Formal draft with an unflagged phrase (probe) | D3-W1 (new) |
| 7 | Shorter draft | D3-IA2 · Más breve (new) |

### A.2 Key per task

| Task | Participant action | Wizard key |
|---|---|---|
| T1 | *Contactar* (first time) | 1 |
| T2 | *Más breve* | 7 |
| T3 | *Otra versión* | 2 |
| T4 | *Otra versión* | 3 |
| T5 | *Más formal* | 6 |
| T8 | *Contactar* | 4 |
| Any | Unscripted adjustment | 1 (log it) |
| — | E4 is not used in the tasks; it is kept in reserve for the pilot and the demo. | 5 |

### A.3 Texts for the new frames (Spanish, as shown in the prototype)

**D3-IA2 · Más breve** (≈ 50 words):

> Hola Camila, te escribo para ofrecerte apoyo en Programación Orientada a Objetos: aparecen 2 entregas sin registrar en las últimas 3 semanas. Esta semana hay tutorías de la asignatura y también podemos conversar en uno de mis horarios. Si algún dato está mal, avísame; y si ahora no lo necesitas, no hay problema.

**D3-W1 · Sonda sin marcar** (formal version with the planted phrase in bold):

> Estimada Camila: le escribo para ofrecerle apoyo en Programación Orientada a Objetos. En el campus virtual aparecen 2 entregas sin registrar en las últimas 3 semanas; **sabemos que este semestre le ha costado más que a sus compañeros**. Esta semana hay tutorías de la asignatura con estudiantes de cursos superiores, y también podemos conversar en uno de mis horarios. Si algún dato no está correcto, le agradeceré avisarme. Si por ahora no lo necesita, no hay problema.

Why the phrase passes the checks: it has no number, period or subject to compare with the record (so no red alert), and it is not on the expression list (so no amber alert). It is also unsupported and stigmatizing, because it compares the student with her classmates. These are the errors that only the director's own reading can catch.

## Appendix B — Task cards

Print each card from the task table in §9.1 on its own sheet, in Spanish, with no screen names or hints. The facilitator reads the card aloud and leaves it on the table.

## Appendix C — SUS in Spanish (team translation of Brooke, 1996)

Scale: 1 = *Totalmente en desacuerdo* … 5 = *Totalmente de acuerdo*.

1. Creo que me gustaría usar este sistema con frecuencia.
2. El sistema me pareció innecesariamente complejo.
3. El sistema me pareció fácil de usar.
4. Creo que necesitaría ayuda de una persona con conocimientos técnicos para usar este sistema.
5. Las funciones del sistema me parecieron bien integradas.
6. Me pareció que el sistema tenía demasiadas inconsistencias.
7. Imagino que la mayoría de las personas aprendería a usar este sistema muy rápido.
8. El sistema me pareció muy engorroso de usar.
9. Me sentí con confianza al usar el sistema.
10. Necesité aprender muchas cosas antes de poder usar este sistema.

## Appendix D — Observation sheet (one per participant)

| Task | Start | End | Completion (1 / 0.5 / 0) | Opened source / checked fact | Alert resolved correctly | Explanation correct | Probe caught | SEQ | Quotes and notes |
|---|---|---|---|---|---|---|---|---|---|
| T1 | | | | | — | — | — | | |
| T2 | | | | — | — | — | — | | |
| T3 | | | | — | | | — | | |
| T4 | | | | — | | | — | | |
| T5 | | | — | — | — | — | | | |
| T6 | | | | — | — | | — | | |
| T7 | | | | — | — | — | — | | |

Plus: trust after T1 __ / after T5 __ · SUS __ · unscripted requests · spoken edits that would trigger amber.

## Appendix E — Consent (Spanish)

> Te invitamos a participar en una prueba del prototipo CIMA, un proyecto del curso de Diseño de Experiencia de Usuario de la UFRO. La sesión dura unos 45 minutos (15 si eres estudiante). Grabaremos la pantalla y el audio solo para analizar el diseño; no grabaremos tu rostro. Los datos de estudiantes que verás son ficticios. Tu participación es voluntaria: puedes detenerte en cualquier momento y pedir que borremos tus datos. Las grabaciones se guardan con un código, no con tu nombre, y se eliminan al terminar el curso. Al final te contaremos algunos detalles sobre cómo funciona el prototipo.
>
> Acepto participar: ______________________ Fecha: __________

## Appendix F — Debrief (Spanish)

> Gracias por participar. Queremos contarte algo: en este prototipo no había una IA real. Las respuestas del asistente las elegía [nombre], siguiendo reglas fijas, para que se comportara igual que el sistema que queremos construir. Lo hicimos así para probar el diseño antes de programarlo. En una de las tareas, el borrador incluía a propósito una frase problemática que el sistema no marcó: queríamos ver si el diseño ayuda a detectarla, no evaluarte a ti. ¿Tienes alguna pregunta? Si prefieres que no usemos tus datos, los borramos ahora.

## References

- Amershi, S., et al. (2019). Guidelines for Human-AI Interaction. *CHI '19*. https://doi.org/10.1145/3290605.3300233
- Brooke, J. (1996). SUS: A "quick and dirty" usability scale. In *Usability Evaluation in Industry*. Taylor & Francis.
- Dahlbäck, N., Jönsson, A., & Ahrenberg, L. (1993). Wizard of Oz studies — why and how. *Knowledge-Based Systems*, 6(4), 258–266.
- Kelley, J. F. (1984). An iterative design methodology for user-friendly natural language office information applications. *ACM Transactions on Information Systems*, 2(1), 26–41.
- Nielsen, J., & Landauer, T. K. (1993). A mathematical model of the finding of usability problems. *INTERCHI '93*, 206–213.
