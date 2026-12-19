# HAI Self-Audit — Assisted Draft (CIMA, Milestone 2)

Audit of the AI feature against the 18 Guidelines for Human-AI Interaction, following the course's self-audit procedure.

> Judgments follow an adaptation of the procedure in Amershi et al. (2019), which rated each example on a 5-point semantic differential. We use a categorical judgment per guideline (Meets, Partial, Does not meet, Not applicable), oriented to design decisions. Every Partial specifies what is met and what is not, and every Not applicable explains why the guideline is irrelevant to the audited feature.

---

## Step 1 — Scope

**Feature.** *Borrador asistido* (assisted draft). When the Academic Director decides to contact a student, CIMA writes a first draft of the message from the case reason, the case facts, the support available for the subject and the director's office hours. The director reviews, edits and sends it. Nothing is sent automatically.

**Audited screens** (director, desktop):

| ID | Screen |
|---|---|
| D3-IA1 | Draft being generated |
| D3-IA2 | Draft ready (*Ajustar borrador* menu, *Usar plantilla base*) |
| D3-IA3 | Source of an underlined fact (popover) |
| D3-IA4 | Draft for a case with partial evidence (added by this audit) |
| D3-E1 | Error · fact not supported by the record (red) |
| D3-E2 | Error · phrase that may sound like a label (amber) |
| D3-E3 | Error · data changed since the suggestion (draft paused) |
| D3-E4 | Error · draft could not be generated (base template) |
| D3-IA0 | Automatic drafts turned off (added by this audit) |
| Menu | *Ajustar borrador* (Más breve, Más cercano, Más formal, Otra versión, Deshacer último ajuste, Ajustes de IA) |
| D6 | *Ajustes de IA* (AI settings), reached from the side panel |

**Out of scope.** The rest of CIMA (suggestion list, follow-up, agenda, student and tutor apps). The student (E6) receives the message but does not interact with the AI; the decision not to disclose AI assistance to the student is documented in the feature spec (§6) and is not judged here, because the guidelines apply to the person who uses the AI.

## Step 2 — Applicability

All 18 guidelines apply. None is marked Not applicable:

- **G3** applies because the draft is generated on the system's initiative when D3 opens.
- **G12** applies because the director adjusts the same draft several times in one session.
- **G13** applies because style learning is an opt-in part of the feature.
- **G18** applies because the checks and adjustments are expected to change over time (new tone expressions, new data sources).

## Steps 3 and 4 — Audit table (first pass, 17 Dec 2026)

| Guideline | Screen / flow | Judgment | Evidence |
|---|---|---|---|
| **G1** Make clear what the system can do | D3-IA1, D3-IA2, D6 | Partial | **Meets:** the banner labels the text as *"Borrador asistido · revísalo antes de enviar"*; D6 lists what the draft does and never does (*"Enviar un mensaje por ti"*, *"Incluir notas o datos de otros estudiantes"*, *"Decidir a quién contactar"*). **Does not meet:** that list lives only in D6. At the moment of first use (D3-IA1), nothing says which data the draft uses or that it never sends. |
| **G2** Make clear how well the system can do what it can do | D3-IA2, D3-IA3, D6 | Partial | **Meets:** *"revísalo antes de enviar"*, every fact underlined with its source, tone flags worded as *"puede sonar"*. **Does not meet:** the status line said *"4 datos verificados en el registro"*, which reads as a guarantee and invites over-reliance. |
| **G3** Time services based on context | D2 → D3-IA1 | Meets | The draft is created only when the director presses *Contactar*, the moment he has decided to write. It never interrupts other screens and sends no notifications. |
| **G4** Show contextually relevant information | D3-IA2, D3-IA3 | Meets | The draft uses this case's reason, counts and subject; the case summary sits above it; the popover shows the source and freshness of each fact (*"Campus virtual · actualizado hace 2 días"*). |
| **G5** Match relevant social norms | D3-IA2, D3-E2 | Meets | Purpose first, a neutral fact, optional support, *"Si ahora no lo necesitas, no hay problema"* and the director's signature. The amber check flags labeling language (*"te estás quedando atrás en la asignatura"*) and offers a neutral alternative. |
| **G6** Mitigate social biases | D3-IA2, D6 | Partial | **Meets:** the draft never includes grades, student ID or other students' data; the same tone check applies to every draft; style learning uses only the director's own edits. **Does not meet:** the director cannot see which data the draft received, so a draft that treats a student differently (e.g., by name or year) could not be detected. |
| **G7** Support efficient invocation | D3-IA1, D3-E4, D3-IA0 | Partial | **Meets:** the draft appears on opening D3; *Reintentar* in D3-E4; *Otra versión* in the menu. **Does not meet:** with automatic drafts off, there was no way to ask for one from the message screen, and no global entry to the settings. |
| **G8** Support efficient dismissal | D3-IA2, D3-E2 | Partial | **Meets:** the director can ignore the draft and edit freely; *"Mantener la frase"* dismisses a tone flag. **Does not meet:** *"Usar plantilla base"* was plain green text next to the label and did not look clickable. |
| **G9** Support efficient correction | D3-IA2, D3-E1, D3-E2 | Partial | **Meets:** the text is editable; *Corregir a 2* and *Usar la sugerencia* fix a flagged item in one click; the menu offers *Más breve / Más cercano / Más formal*. **Does not meet:** after an adjustment or *Otra versión*, the previous draft cannot be recovered from the interface. |
| **G10** Scope services when in doubt | D3-E3, D3-E4, D1 → D3 | Partial | **Meets:** when the data changed, the draft is paused (*"Borrador en pausa"*) and the director decides; when generation fails, the base template loads. **Does not meet:** a case with *partial* evidence (D1, *"Evidencia parcial"*) gets the same draft as a case with consistent evidence, stating its fact as certain. |
| **G11** Make clear why the system did what it did | D3-IA3, D3-E1, D3-E2 | Meets | Each fact links to its record; the red alert says which fact has no support and what the record shows; the amber alert explains why a phrase may sound like a label. |
| **G12** Remember recent interactions | D3-IA2 (menu) | Partial | **Meets:** adjustments apply to the current draft of the same student without re-entering anything. **Does not meet:** nothing shows whether *Más breve* or *Otra versión* keeps the director's manual edits; *Otra versión* would discard them without notice. |
| **G13** Learn from user behavior | D6 | Meets | Opt-in *"Aprender de mis ediciones"*, with the learned style listed (*"Prefieres mensajes breves…"*) and *"Borrar lo aprendido"*. |
| **G14** Update and adapt cautiously | D3-E3, D6 | Meets | When data changes, the draft is not rewritten on its own: the director chooses *Actualizar borrador*. Learning only affects future drafts, never the one on screen, and D6 shows the last update. |
| **G15** Encourage granular feedback | D3-E2, D3-IA2 | Partial | **Meets:** *Usar la sugerencia* / *Mantener la frase* give feedback on each tone flag; with learning on, edits are feedback. **Does not meet:** there is no explicit way to say that a draft or a flag was wrong. |
| **G16** Convey the consequences of user actions | D6, D3-IA2 | Partial | **Meets:** D6 explains that learning adjusts future drafts and uses only the director's edits. **Does not meet:** while editing in D3, nothing reminds the director that his edits are being learned. |
| **G17** Provide global controls | Side panel, D6 | Does not meet | The only control was *"Aprender de mis ediciones"*. The director could not turn automatic drafts off, and the settings had no permanent place in the navigation. |
| **G18** Notify users about changes | D6 | Does not meet | No mechanism tells the director when the draft gains a check or a data source. |

**First-pass summary:** 6 Meets (G3, G4, G5, G11, G13, G14), 10 Partial (G1, G2, G6, G7, G8, G9, G10, G12, G15, G16), 2 Does not meet (G17, G18), 0 Not applicable.

## Step 5 — Prioritization by cost of error

Findings are grouped by the error they enable. Error IDs refer to the error matrix in the feature spec (§5); error 5 was added by this audit.

| Guidelines | Error they enable | Cost for the user | Priority |
|---|---|---|---|
| G10, G2 | **E1 · Fabrication / false certainty:** a fact with partial evidence, or one marked "verified", is sent as certain. | **High.** The student receives a statement that may be false and feels watched. | 1 |
| G1, G6 | **E1 / E2:** the director cannot see which data the draft used, so a wrong or unequal draft goes unnoticed. | **High.** Same as above, and unequal treatment cannot be detected. | 1 |
| G9, G12 | **E5 (new) · Lost edits:** an adjustment overwrites the director's changes and cannot be undone. | **Medium.** The director rewrites, or sends a text he did not review. | 2 |
| G7, G8, G17 | **E4 · Over-reliance:** the director cannot work without the AI or step out of it easily. | **Medium.** Loss of control; the AI becomes mandatory. | 2 |
| G16 | **E2 · Tone drift:** learned edits shape future drafts without the director noticing. | **Medium.** Slow change in tone that nobody chose. | 3 |
| G15, G18 | No explicit feedback; no notice of new capabilities. | **Low.** Less trust over time; no direct harm to the student. | 3 |

## Step 6 — Redesign and re-audit

All changes below are in the Figma prototype (page *Interfaces HD*).

| Guideline | Design change | Before → after |
|---|---|---|
| G2 | The status line no longer says *"4 datos verificados en el registro"* but *"4 datos coinciden con el registro"*; the loading text says *"Comparando los datos con el registro…"*. "Verified" read as a guarantee. | Partial → Meets |
| G7, G17 | *Ajustes de IA* became a permanent item in the side panel, under *Configuración*. D6 adds the switch *"Crear un borrador al abrir el mensaje"*. With it off, D3-IA0 opens with the base template and an *Activar* button. | G7 Partial → Meets · G17 Does not meet → Meets |
| G8 | *Usar plantilla base* became a button next to the *Ajustar borrador* menu, instead of plain text. | Partial → Meets |
| G10 | New state D3-IA4: when the case has partial evidence, the draft does not cite the uncertain fact and only offers support. The status line says *"El borrador no menciona datos del caso"*. | Partial → Meets |
| G1, G6 | D6 adds a *"Lo que usa"* list (reason and signal summary, student's first name and year, subject and support, the director's office hours) and states what it never uses (grades, ID, email, other students). It sits next to what the draft does and never does, one click away from any screen. | Partial → Meets |
| G9, G12 | The *Ajustar borrador* menu adds *"Deshacer último ajuste"*, so an adjustment or a new version never loses the previous draft. The red and amber alerts now use real buttons (*Corregir a 2*, *Usar la sugerencia*). | Partial → Meets |
| G16 | Kept as Partial. A reminder in D3 (*"Aprende de tus ediciones"*) was tested and discarded: the switch the director turns on is already named *"Aprender de mis ediciones"* and D6 explains its effect, so repeating it on every message added noise. | Partial (declared) |
| G15 | Kept as Partial. Explicit ratings on every draft would add a control for little gain; choices on tone flags and the director's edits already act as feedback. | Partial (declared) |
| G18 | Kept as Does not meet. Changes to the checks and data sources are rare and would be announced by the school; a *Novedades* section in D6 is left for a later version. | Does not meet (declared) |

**After re-audit:** 15 Meets, 2 Partial (G15, G16), 1 Does not meet (G18), 0 Not applicable. The three open guidelines are lower priority and remain open on purpose, as declared above.
