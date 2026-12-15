# WWI Day 5 · The Treaty of Versailles

**Unit tension:** Can a government defend democracy abroad while limiting dissent at home?

**Lesson question:** Did the peace settlement make another war less likely—or more likely?

**Content objective:** I can explain how the treaty sought security and why it created resentment and challenges for Germany’s new democracy.

**Historical literacy objective:** I can compare two sources, explain what they support, and identify evidence needed to judge their consequences.

## Timing: 35 minutes of instruction, 10 protected for completion and submission

| Minutes | Teaching moves |
|---|---|
| 0–5 | Thinking Is Fun! Assign A/B using the day of the month of birth (odd/even). Students select their assigned role and vote on one health-care rule. Tally each group separately; compare percentages, without assuming a difference. Reveal Rawls’s veil question and the ME illustration, then discuss orally. No written opening response or second recorded vote. Use the Versailles question as the transition. |
| 5–12 | Guide the map and four terms. One short response comparing an Allied defense with a German objection; independent Q1. Read excerpts selectively rather than every sentence aloud. |
| 12–20 | Distinguish hyperinflation, recovery, and Depression. Explain Nazi support, the 1933 appointment, and subsequent destruction of democracy. One sentence on hyperinflation and stability; one on Hitler’s use of Versailles. Use the inflation images as illustrations, not another discussion task. |
| 20–24 | Identify the Allied negotiators in Dyson. Students independently answer two connected questions: claim/detail, then limits/additional evidence. No model-answer reveal or partner help. |
| 24–28 | Two cartoons: write Know and Don’t know entries, discuss Infer briefly, then independent Q2. The former written Infer response is replaced by the final unit synthesis. |
| 28–35 | Independent Q3–4: limits of Hitler’s 1925 statement and the distinction between electoral support, appointment, and dictatorship. Finish with a 2–3 sentence unit synthesis using wartime America and the peace settlement. |
| 35–45 | Finish missing responses, check saving, export and inspect PDF, attach and submit. No new instruction. |

**Pacing constraint:** This revision increases written accountability to eight short historical responses. The 35-minute target is tight. Keep each response to one sentence or brief phrases and replace oral sharing with writing. If sources are read and discussed in full, expect 40–45 minutes of instruction; carry unfinished analysis into completion time or the next meeting rather than losing submission time.

**If behind:** Cut oral sharing first. Keep the chronology’s distinction between the two economic crises. Begin closing at minute 29. Protect submission time.

**For emerging readers:** Read context in short phrases; point to the map and dates. Encourage oral rehearsal before writing. Use hover/tap/focus vocabulary. Read independent questions neutrally without interpreting the choices.

## Accountability

Assigned A/B role + one health-care vote + eight historical written responses (including the final synthesis) + four submitted multiple-choice answers = **14 required response groups**. Completion grade measures completion, not accuracy. The opening role and vote are unscored; Rawls’s final question is discussion only. No exact birthday is collected. History checks: 2 embedded and 2 closing. Canonical keys remain B, D, A, C; visual option order is shuffled by alias/item.

| Item | Skill | Evidence | Canonical key |
|---|---|---|---|
| wwi5_practice_1 | Causation and perspective | Treaty restrictions and competing security concerns | B |
| wwi5_practice_2 | Corroboration and limits | Bridge and Dyson cartoons | D |
| wwi5_close_1 | Corroboration and limits | Article 160 and Hitler | A |
| wwi5_close_2 | Causation and perspective | Popular support, appointment and subsequent dictatorship | C |

## Preserve causal precision

Article 231 names Germany and its allies and establishes responsibility for loss and damage. It is not a complete historical explanation of the war’s origins. Distinguish the 1923 inflation crisis from the Depression. Recovery and Nazi electoral weakness in 1928 interrupt a deterministic chain. Hitler’s words are evidence of his political message, not national consensus. U.S. absence did not by itself determine the League’s effectiveness. Neither cartoon proves inevitable war.

This lesson now explicitly introduces the Depression’s contribution to Nazi growth, electoral support without a majority, Hindenburg’s appointment of Hitler on January 30, 1933, conservative miscalculation, and the subsequent dismantling of democracy. Save detailed Nazi ideology, appeasement, rearmament and particular League crises for later units. Great Migration belongs in the 1920s unit. No additional video, full DBQ, essay, third cartoon or reparations arithmetic.

## Deployment and reporting

- Namespace: `wwi_day5_versailles`; separate `WWI_DAY5_STATES` and `WWI_DAY5_RAW_ATTEMPTS` tabs in the teacher-configured WWI spreadsheet.
- Backend: previously supplied `WWI_Day_5_Code.gs.txt`, in the new Day 5 Apps Script project, with `SHEET_ID` in Script Properties.
- Exact supplied endpoint is embedded in `index.html`.
- Run `refreshDay5Report` in Apps Script to refresh `WWI_DAY5_REPORT`: assignment, skill, embedded/closing, question and A–D answer distributions. Existing dashboard code is not modified by this build; its selector may need a separate Day 5 addition.
- Saves use the Day 4 snapshot/checksum/revision/request-ID contract, JSONP load and read-after-write verification. No shared secret, names or school IDs.
- Opening fields: `assignedPerson` (`v0` = A/odd day; `v1` = B/even day) and `positionVote` (`v0` = higher taxes/guaranteed care; `v1` = lower taxes/personal costs). Formal Rawls question is oral discussion only; no written explanation or second vote.
- Historical writing fields: `treatyPerspectives`, `inflationStability`, `hitlerVersailles`, `dysonClaim`, `dysonLimit`, `cartoonKnow`, `evidenceNeeded`, `unitSynthesis`. The existing `evidenceNeeded` field now serves the Don’t know / additional-evidence analysis. Each history item also has its `_submitted` timestamp; `quizSubmitted` marks the complete closing set. Earlier-version society choices and writing, if present in saved work, remain in the snapshot and are included in PDF exports but do not count toward current completion.
- Source transcriptions are selectable and have local highlighting controls. Images enlarge without clearing answers. The local jsPDF 2.5.2 copy retains its license header. Emergency PDF uses a separate browser print window.

See VERIFICATION.md for completed checks and checks still requiring the school device/network.


