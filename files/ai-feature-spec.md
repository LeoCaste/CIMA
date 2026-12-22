# Human-AI Layer — Assisted Draft of the Director's Message

> Milestone 2. The interface copy is in Spanish because the interfaces are in Spanish.

## 1. The feature in one sentence

When the Academic Director opens **D3 Write message**, CIMA writes a **personalized draft** of the outreach message from the case's reason, its verified facts and the support available for the subject. Every fact in the draft is linked to its source, a tone check flags stigmatizing language, and **only the director can send the message**.

UI name: **Borrador asistido**.

## 2. Why this feature (Personas + CJM)

| Source | Evidence | What the feature changes |
|---|---|---|
| Persona **Claudio Novarro** | "High workload, without much free time"; "Busy most of the time"; objective "Not to stigmatize students"; fear "Stigmatizing students". | Writing a careful, personal message for each case takes time he does not have. The draft does the first version; he reviews and decides. |
| CJM, director track, **"Choose an empathetic message template"** | Barrier: *"Lack of time to write personalized messages"*. The emotional curve is at its lowest right before this touchpoint (after assessing the case). | Moves this touchpoint from "pick a generic template and adapt it by hand" to "review a draft that already fits this student". |
| CJM, student track, **"Receives a push notification… expecting a warning, but finds a supportive message"** | The key moment for José depends on the message sounding personal and not institutional. | A message that names his real situation and real support options, in a careful tone, protects that moment. |
| Milestone 1 research (README 7.1) | Letters that open with their purpose, name a concrete fact, invite correction and are signed personally reduced shame in academic-probation studies. | Those four traits become the rules the draft must follow, and the tone check enforces them. |

### Why AI is the right medium

- **Templates already exist (Milestone 1) and are not enough.** A template cannot combine this student's reason, facts, subject, available tutors and PAAU slots, and the director's own way of writing, without manual editing every time.
- **The task is language generation conditioned on structured data.** That is what a language model does well, and a rule-based system does poorly.
- **The cost of an AI mistake can be contained by design.** The AI only writes a draft. A person reads every word before anything reaches the student, and the facts are checked against the record. This makes the AI useful without making it a decision-maker.

## 3. Intelligent behavior

### 3.1 Inputs (data minimization)

| Sent to the model | Never sent to the model |
|---|---|
| Student's **first name** and year (e.g., "Camila", 2nd year) | Full name, student ID, RUT, email |
| **Reason** from the closed catalog (e.g., "Entregas pendientes") | Other reasons or past cases of the student |
| **Signal summary** as counts and periods (e.g., "2 entregas sin registrar · 3 semanas") | Numeric grades, attendance lists, platform logs |
| **Subject** and the support available for it (peer tutors' first names and next slots, PAAU) | Tutors' data beyond first name and slot |
| Director's **office-hours** availability | Anything about other students |
| (Optional, opt-in) **Style profile** learned from the director's previous edits | The text of other students' messages |

Numeric grades are excluded on purpose: they are sensitive, and naming a grade in the message makes it feel like a warning.

### 3.2 Output

A message in Spanish of 60–110 words with this structure:
1. Purpose first ("te escribo para ofrecerte apoyo en…").
2. One concrete, verifiable fact, worded neutrally.
3. The available options (subject support and/or a conversation with the director).
4. An invitation to correct a wrong record.
5. "Not now" is a valid answer.
6. The director's signature.

### 3.3 What happens on screen (D3)

1. **The draft appears automatically** when D3 opens (the director can turn this off in *Ajustes de IA*: D3 then opens with the base template and the notice *"Borrador asistido desactivado"* with an *Activar* button, D3-IA0), labeled *"Borrador asistido · revísalo antes de enviar"*. The base template stays one click away (*"Usar plantilla base"*).
2. **Facts are linked:** every data claim in the draft is underlined. Hovering or tapping shows its source and freshness (*"Campus virtual · actualizado hace 2 días"*).
3. **Tone check:** words or phrases that label or alarm (*"en riesgo"*, *"bajo rendimiento"*, *"debes"*, *"reprobar"*) are highlighted. This applies whether the AI or the director wrote them. Each one comes with an alternative and a short reason.
4. **Adjustments:** *Más breve*, *Más cercano*, *Más formal*, *Otra versión*. *Deshacer último ajuste* brings back the previous version.
5. **Learning, opt-in:** with *"Aprender de mis ediciones"* on, the director's recurring edits shape future drafts. The switch lives in *Ajustes de IA* (D6), reached from the side panel or the *"Ajustar borrador"* menu, where it can also be turned off and reset.
6. **Sending:** only through *Enviar mensaje* → confirmation C1. Nothing is sent automatically.
7. **Student side (E6): no AI disclosure.** The student receives the message as the director's, because it is his: he reviews every word, can edit it, signs it and is the only one who can send it (decision in §6).

### 3.4 Who raises the alerts

Neither check is done by the model that writes the draft: a model cannot be trusted to catch its own mistakes, and the director needs to know why something was flagged.

| Alert | What raises it | How it works |
|---|---|---|
| Red · *Dato sin respaldo* | **A rule, not AI.** | The draft is generated from the case fields, and each fact it writes keeps a link to the field it came from (that link is the underline). Before showing the draft, CIMA compares every number, period and subject in the text with the record. A fact that does not match, or that has no source, is marked red and blocks sending. |
| Amber · *Puede sonar a etiqueta* | **A list of expressions, not AI.** | The team keeps a list of labeling or alarming expressions (*"en riesgo"*, *"reprobar"*, *"bajo rendimiento"*, *"debes"*…), reviewed with the career's student-support staff. A match is highlighted with an alternative and a reason. It applies to the director's text too, but it never blocks sending. |
| Gray · *Los datos cambiaron* | **A date check.** | CIMA compares the time of the suggestion with the last update of each source. |

**Facts edited by the director are not checked again.** If the director changes a fact, it is because he knows it or CIMA showed it to him; the underline disappears from the edited text and the red check only applies to what the AI wrote.

In the Wizard-of-Oz evaluation, the wizard applies these same rules by hand.

**How the alerts are shown.** A flagged phrase gets a wavy underline (red or amber), so it can be told apart from the verified facts (straight green underline) without relying on color. Each alert names the phrase, says why it matters and offers real buttons: the actions that resolve it as outlined buttons in the alert's color (*Corregir a 2* and *Eliminar la frase*, or *Usar la sugerencia*), and *Ver registro* or *Mantener la frase* as text buttons. In code, the red alert is announced as `role="alert"` and the amber one as `role="status"`, each linked to its phrase with `aria-describedby`.

## 4. Autonomy contract

Each action is classified by the cost of an error and how reversible it is.

| Action | Level | Cost of an error | Reversible? | Justification |
|---|---|---|---|---|
| Generate the first draft when D3 opens | **Does it and notifies** | Low: nobody but the director sees it | Yes: discard, regenerate or use the base template; turn automatic drafts off in Settings (then it **asks**: *Activar*) | Saves a click on every case; the label makes clear it is a draft. |
| Link each fact to its source | **Does it alone** | Low | Not applicable | It only adds information; it never changes the message. |
| Flag stigmatizing language and propose an alternative | **Asks permission** | Medium: an unnecessary change can alter the director's meaning | Yes | The director accepts or ignores each suggestion. |
| Block sending when a fact has no source | **Does it and notifies** | High if not blocked (a false claim reaches the student) | Yes: remove or verify the fact | A false statement about a student cannot go out under the director's name. |
| Learn from the director's edits | **Asks permission** (opt-in) | Medium: could drift the tone over time | Yes: off/reset in Settings | Personal data about how someone writes requires consent. |
| Send the message | **Never does** | Very high: irreversible, reaches the student | No | Contacting a student is a human decision (Ley 21.719, every suggestion is decided by a person). |
| Choose who to contact or change the reason | **Never does** | Very high | No | This is the director's judgment in D1/D2, outside the AI's scope. |
| Include numeric grades or data of other students | **Never does** | Very high (privacy) | No | Excluded from the model's inputs (§3.1). |

## 5. Error and uncertainty matrix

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
| E2 | The draft (or the director) uses labeling language: "te estás quedando atrás en la asignatura" | Harmful tone (social norms) | **High:** it triggers the shame CIMA exists to avoid | Amber wavy underline with an alternative and a one-line reason: *Usar la sugerencia* or *Mantener la frase*. It never blocks sending. | D3-E2 |
| E3 | The data changed after the suggestion (one work is now submitted) | Outdated information (uncertainty) | **Medium–high:** the student would be contacted for a problem that no longer exists | Notice *"Los datos cambiaron desde la sugerencia"*, draft paused, *Actualizar borrador* or *Volver al caso*. | D3-E3 |
| E4 | The draft cannot be generated | System failure | **Low:** it costs time, not trust | After 8 s the base template loads, with *Reintentar*; the director can still send. | D3-E4 |
| E5 | An adjustment (*Más breve*, *Otra versión*…) replaces the director's changes | Loss of user work | **Medium:** the director rewrites, or sends a text he did not review | *Deshacer último ajuste* in the *Ajustar borrador* menu brings back the previous version (added by the self-audit). | D3-IA2 (menu) |
| E6 | The case has only partial evidence | Uncertainty in the input | **High** if the uncertain fact were cited as certain | The draft does not mention the uncertain fact and only offers support; the status line says so (added by the self-audit). | D3-IA4 |

## 6. Team decisions

1. **No AI disclosure to the student (E6).**
   - The AI works as a writing tool for the director, in the same way a spell checker or a template does.
   - The director reads, edits, signs and sends every message, so the message is his. Its facts are verified against the record before it can be sent.
   - Disclosing the assistance to a student who is already in a sensitive moment could make a personal message feel automated, which is the effect CIMA tries to avoid.
   - We accept the trade-off: the student does not know a model drafted the first version. The evaluation plan includes a question about how students would feel if they knew, so the decision can be revisited.
2. **The draft is generated automatically when D3 opens.** It is harmless (nothing is sent), it is clearly labeled as a draft, and the base template is one click away.
3. **Style learning is included, opt-in.** The director turns it on in *Ajustes de IA* (D6), can see what it learned, and can reset it.

## 7. Screens (Figma · Interfaces HD, row "Funcionalidad IA · Borrador asistido")

| ID | Figma frame | Purpose | Prototype links |
|---|---|---|---|
| D3-IA1 | D3-IA1 Generando borrador | Skeleton while drafting; facts being verified; send disabled | Opens from D2 "Contactar"; goes to IA2 after 1.5 s (in the demo mode it waits for keys 1–5 instead) |
| D3-IA2 | D3-IA2 Borrador asistido listo | Draft with underlined facts, label, two buttons: *Ajustar borrador* (menu: Más breve / Más cercano / Más formal / Otra versión / Deshacer último ajuste / Ajustes de IA) and *Usar plantilla base*; tone status; student options under the message | Message → IA3 · Enviar → C1 · Volver → D2 · Learning → D6 · Plantilla base → E4 |
| D3-IA3 | D3-IA3 Origen de un dato | Popover with source, detail and freshness of "2 entregas sin registrar" | Popover → IA2 |
| D3-E1 | D3-E1 Error · Dato sin respaldo | "3 entregas" in red, error banner (Corregir a 2 / Eliminar la frase / Ver registro), send disabled | Corregir/Eliminar → IA2 |
| D3-E2 | D3-E2 Error · Lenguaje que etiqueta | "te estás quedando atrás en la asignatura" in amber, warning banner with the suggestion *"quiero asegurarme de que tengas el apoyo que necesitas"* (Usar la sugerencia / Mantener la frase) | Usar la sugerencia → IA2 · Mantener la frase → IA5 · Enviar → C1 |
| D3-E3 | D3-E3 Error · Los datos cambiaron | Info banner (1 of 2 submissions now recorded), draft paused and dimmed, send disabled | Actualizar → IA1 · Volver al caso → D2 |
| D3-IA0 | D3-IA0 Borrador desactivado | Automatic drafts off: base template loaded, notice with *Activar* | Activar → IA1 · Enviar → C1 |
| D3-IA4 | D3-IA4 Evidencia parcial | Case with partial evidence (Matías): the draft only offers support and cites no data; status line *"El borrador no menciona datos del caso"* | Enviar → C1 · Volver → D2 |
| D3-IA5 | D3-IA5 Frase mantenida | The director kept the flagged phrase: the alert closes, the text does not change and it can be sent; status line *"Frase mantenida · 3 datos coinciden con el registro"* | Message → IA3 · Deshacer último ajuste → IA2 · Enviar → C1 · Volver → D2 |
| D6 | Ajustes de IA | Reached from the side panel (*Ajustes de IA*) or the *Ajustar borrador* menu. Switches *Crear un borrador al abrir el mensaje* and *Aprender de mis ediciones*; what the draft does and never does | The first switch sets the prototype variable *Borrador automático*; D2 *Contactar* opens IA1 when it is on and IA0 when it is off |
| D3-E4 | D3-E4 Error · No se pudo generar | Neutral banner, base template loaded, Reintentar; the director can still send | Reintentar → IA1 · Enviar → C1 |

Severity colors follow the cost of each error: red only for the unsupported fact (blocks sending), amber for tone (a suggestion), and neutral for outdated data and service failure.
