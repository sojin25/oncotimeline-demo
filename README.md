# OncoTimeline — public demo

A demo of **OncoTimeline** from team **tsukurad** at the RSNA 2026 Vibe Coding Hackathon.

**Open the demo:** https://sojin25.github.io/oncotimeline-demo/

OncoTimeline helps radiologists grasp a patient's whole story in seconds: imaging, prior reports, pathology, clinic notes, labs and medications on one timeline, with AI summaries that always link back to the source records.

- This page **replays AI answers recorded earlier** from Claude Sonnet 5.5 (notes structured by Claude Haiku 5.5). Questions that were not recorded get a short notice. No server, no API keys.
- Data: SIIM Hackathon mock patients plus clearly labelled synthetic clinic records. No real patient data.
- Watch the [86-second narrated walkthrough](https://sojin25.github.io/oncotimeline-demo/media/oncotimeline-demo.mp4), or press **Watch the 70-second demo** for a guided tour, or try it yourself: search all patients ("Patients with lung cancer who had a PET/CT") → open **Andy** → click a citation → Shift-click lane names → **Summarize** → ask a question.
- The full app (local FHIR R5 + DICOMweb servers, live AI with Claude, OpenAI or a local open-weight model) is in a separate repository.

Not for clinical use. Hackathon projects are experiments built in days.
