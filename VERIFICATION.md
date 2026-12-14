# Day 5 verification record

## Completed before final handoff

- Read the project Classroom HTML Save/PDF Standard v1.2.
- Reused Day 4 saving, recovery, request-ID, checksum, revision-conflict, submitted-answer-lock and PDF routines; adapted lesson fields, counts, sources and namespace.
- Exact teacher-supplied endpoint responds `ok:true` for an unused test alias.
- Live deployed Apps Script test with throwaway alias `QA551214`: full snapshot saved and restored exactly (including arrays, long writing and four submitted checks); duplicate request acknowledged without a new revision; stale request rejected with conflict. No real student records read.
- Committed repository tree checked: all required assets present; exact Web App URL and namespace verified from committed index.html.
- DOM simulation: alias-first gate; 12 required response groups; five society selections; array-valued motivation limit; both writing fields; all four question submissions and canonical keys; alias/item option shuffling; 100% completion.
- Simulated save/readback, new-device restoration of every response type, offline local persistence, recovery/retry, and stale-version conflict preservation.
- Primary PDF generated and its extracted text checked for alias and completion grade at the top, all answer types, full 1,000+ character responses and two-page pagination. First page visually inspected.
- Emergency print window generated with alias, completion grade and full responses. Its actual browser Save as PDF pathway still requires a live browser check.
- Vocabulary focus behavior and image enlarge/zoom/close tested in the DOM simulation. Two question-specific frames appear beside each of the two writing boxes.
- Article transcriptions checked against the Yale Avalon treaty text. Ellipses mark omissions. The map’s unverified coal-loss note is excluded; source captions and links supplied. Hitler excerpt correctly identifies Volume I’s first publication as 1925.

## Pending at initial upload

- GitHub Pages enablement: the published student URL initially returned the GitHub Pages 404. Connected browser account could not access this repository’s Pages settings.
- Real-browser live page: cloud acknowledgement, reload, fresh browser/device restoration, image sizing, visible layout, tooltip keyboard/tap use and browser console.
- School/Chromebook network: both PDF pathways and saving, especially restricted-network behavior.
- Direct teacher confirmation of the Day 5 row/tab in the private spreadsheet. Verification should use only the clearly identified throwaway test alias; no real student records were accessed.

Do not treat simulation as a completed school-device release check. The backend report is a Day 5 report; existing multi-assignment dashboard selector integration has not been changed.
