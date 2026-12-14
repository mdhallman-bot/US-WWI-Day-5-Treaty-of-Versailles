# WWI Day 5 · The Treaty of Versailles

**Unit tension:** Can a government defend democracy abroad while limiting dissent at home?

**Lesson question:** Did the peace settlement make another war less likely—or more likely?

**Content objective:** I can explain how the treaty sought security and why it created resentment and challenges for Germany’s new democracy.

**Historical literacy objective:** I can compare two sources, explain what they support, and identify evidence needed to judge their consequences.

## Timing: 35 minutes of instruction, 10 protected for completion and submission

| Minutes | Teaching moves |
|---|---|
| 0–5 | Thinking Is Fun! Five society choices, up to two motivations, one short justification. Brief partner sharing. Reveal Rawls. Use the peace question as the transition. |
| 5–13 | Guide the territorial map and four treaty terms. Explain French security and compensation concerns alongside German resentment. Use short original excerpts selectively; do not require students to read every source aloud. Independent Q1. |
| 13–19 | Explain Weimar’s inherited problems. Distinguish 1923 hyperinflation, partial recovery, and Depression after 1929. Nazi propaganda, violence, and political decisions also mattered. One brief partner exchange. |
| 19–24 | Dyson: locate the child and explain cannon fodder, 1940 Class, and the Tiger. Model a narrow claim and a limit. The cartoon predates signing. |
| 24–29 | Revisit the bridge beside Dyson. Explain member cooperation and unanimity briefly. Students independently submit Q2, then write one or two sentences identifying additional evidence. |
| 29–35 | Independent Q3–4, using Article 160/Hitler and a chronology. No partner help. |
| 35–45 | Finish missing responses, check save status, export and inspect the PDF, attach in Classroom and submit. No new material. |

**If behind:** Cut oral sharing first. Keep the chronology’s distinction between the two economic crises. Begin closing at minute 29. Protect submission time.

**For emerging readers:** Read context in short phrases; point to the map and dates. Encourage oral rehearsal before writing. Use hover/tap/focus vocabulary. Read independent questions neutrally without interpreting the choices.

## Accountability

Five society choices + one motivation selection (up to two reasons) + two written responses + four submitted multiple-choice answers = **12 required response groups**. Completion grade measures completion, not accuracy. Society choices and motivations are unscored. History checks: 2 embedded and 2 closing. Canonical keys remain B, D, A, C; visual option order is shuffled by alias/item.

| Item | Skill | Evidence | Canonical key |
|---|---|---|---|
| wwi5_practice_1 | Causation and perspective | Treaty restrictions and competing security concerns | B |
| wwi5_practice_2 | Corroboration and limits | Bridge and Dyson cartoons | D |
| wwi5_close_1 | Corroboration and limits | Article 160 and Hitler | A |
| wwi5_close_2 | Causation and perspective | Inflation, recovery, Depression and later political choices | C |

## Preserve causal precision

Article 231 names Germany and its allies and establishes responsibility for loss and damage. It is not a complete historical explanation of the war’s origins. Distinguish the 1923 inflation crisis from the Depression. Recovery and Nazi electoral weakness in 1928 interrupt a deterministic chain. Hitler’s words are evidence of his political message, not national consensus. U.S. absence did not by itself determine the League’s effectiveness. Neither cartoon proves inevitable war.

Save detailed Nazi ideology, appointment mechanics, appeasement, rearmament and particular League crises for later units. Great Migration belongs in the 1920s unit. No additional video, full DBQ, essay, third cartoon or reparations arithmetic.

## Deployment and reporting

- Namespace: `wwi_day5_versailles`; separate `WWI_DAY5_STATES` and `WWI_DAY5_RAW_ATTEMPTS` tabs in the teacher-configured WWI spreadsheet.
- Backend: previously supplied `WWI_Day_5_Code.gs.txt`, in the new Day 5 Apps Script project, with `SHEET_ID` in Script Properties.
- Exact supplied endpoint is embedded in `index.html`.
- Run `refreshDay5Report` in Apps Script to refresh `WWI_DAY5_REPORT`: assignment, skill, embedded/closing, question and A–D answer distributions. Existing dashboard code is not modified by this build; its selector may need a separate Day 5 addition.
- Saves use the Day 4 snapshot/checksum/revision/request-ID contract, JSONP load and read-after-write verification. No shared secret, names or school IDs.
- Five society fields: `societyEducation`, `societyHealth`, `societyTaxes`, `societyNeeds`, `societyPower`; values `v0`–`v2`.
- `societyMotivations` is an array of up to two `m0`–`m5` values. Writing fields: `societyJustification`, `evidenceNeeded`. Each history item also has its `_submitted` timestamp; `quizSubmitted` marks the complete closing set.
- Source transcriptions are selectable and have local highlighting controls. Images enlarge without clearing answers. The local jsPDF 2.5.2 copy retains its license header. Emergency PDF uses a separate browser print window.

See VERIFICATION.md for completed checks and checks still requiring the school device/network.
