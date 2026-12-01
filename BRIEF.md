# Join team tsukurad — Presenter & Clinical Advisor wanted

We're looking for **1–2 teammates** for the RSNA 2026 Vibe Coding Hackathon. **No coding needed.** One person can take both roles. The team lead is a radiologist.

- **Presenter:** present our project in English if we are a finalist (Dec 2, 14:00 — 5-minute talk + 2-minute Q&A)
- **Clinical advisor (radiology or oncology):** share ideas on how to make it more useful in real practice (about 1 hour)

**How to join:** request to join team **tsukurad** on the [Hackathon Hub](https://hackathon.rsna.org/), or message the team lead on the hackathon Slack. Submission (and the team roster) locks Dec 2, 11:00 AM US Central.

## Roles we need

No coding is needed for either role. One person can take both.

| Role | What you'd do | Time | Good fit |
| --- | --- | --- | --- |
| Presenter | Polish the demo script below in your own words, rehearse once with the live app, present on Dec 2 at 14:00 if we are a finalist (5-minute talk + 2-minute Q&A) | About 1 hour before + the session | Comfortable presenting in English; clinical background is a plus |
| Clinical advisor | Try the app on 3 demo patients and tell us what would make it more useful in your daily work: what to show first, what is missing, what gets in the way (starter questions below) | About 1 hour, Dec 1 | Radiologist, oncologist, resident, or other clinician |

The app and code are built by the team lead with AI coding agents; you don't need to install anything.

## What we're building

A tool that lets a radiologist grasp a patient's whole story in seconds — not only the images, but prior reports, pathology, clinic notes, blood tests and medications, on one timeline. Radiologists read images in context, and today that context is scattered across separate screens.

What already works (real data is being connected now):

- One timeline per patient with lanes for imaging, reports, pathology, diagnosis, visits, lab trends (e.g. CEA as a sparkline) and medication periods
- Bottom-left shows the image (two side by side when comparing); bottom-right shows the report or note
- Shift-click several items, press **Summarize**, and an LLM (Claude) returns a structured table and a summary where every sentence links back to its source item
- **AI Focus**: select an item, and related items light up with a short note on what to look at
- Suggestions from the AI appear in a separate amber box, every time with the caption "AI-generated suggestion. Not medical advice. Verify with the source record."

All data is synthetic or de-identified: the SIIM hackathon mock patients, Synthea patients, and synthetic clinic records we added for three patients (clearly labelled). The full app runs entirely on one laptop (local FHIR and DICOMweb servers).

## Want to see it first? (optional)

A clickable demo with mock data runs in your browser, no sign-in: https://sojin25.github.io/oncotimeline-demo/

Try: open Andy → click a timeline item → "Compare the two PET/CT scans side by side" → AI Focus → Shift-click a few items → Summarize.

## Starter questions for the clinical advisor

The imaging and reports come from the SIIM dataset; the visits, labs and medications for these three patients are synthetic add-ons we wrote to match the reports. We want your ideas for improvement more than a pass/fail review; these questions are just a starting point.

- **Andy (lung cancer, 2000):** chest CT → PET/CT → bone scan → carboplatin + paclitaxel (ED visit for neutropenic fever) → PET/CT partial response. CEA 9.8 → 4.2, CYFRA 21-1 5.9 → 2.6. Plausible regimen and marker trend?
- **Joe (lung adenocarcinoma, 1986):** biopsy → left lower lobectomy → adjuvant carboplatin + pemetrexed → progression on CT in September → pembrolizumab. Markers fall after surgery and rise at progression. Plausible?
- **Sally (left breast mass, 2008):** reports in April say post-lumpectomy and radiation, BI-RADS 2, yet a wire-localized specimen radiograph exists on May 24. We wrote it as a persistent palpable finding excised on May 24, on tamoxifen, final pathology not in the record. Does this read sensibly, or should we not feature Sally?
- **Skin pathology in lung patients:** the dataset attaches melanoma skin-biopsy reports to the lung cancer patients. We show them as pathology. Confusing for the audience?
- **Suggestions box:** is the caption strong enough, and are the example suggestions phrased as things to verify rather than advice?
- **Summaries:** does a 5–8 line course summary contain what a radiologist actually wants before reading a follow-up scan? What is missing?

(The demo uses simplified mock versions of these patients; the real records are shown in the full app.)

## Demo script draft (5-minute talk + 2-minute Q&A)

If we are among the 10 finalists, each team gets 9 minutes on stage (5-minute talk, 2-minute Q&A). This is a first draft for the presenter to rewrite in their own voice; the times below cover the first 3 minutes of live demo, leaving 2 minutes for the problem framing and closing.

1. **The problem (0:00–0:30).** "Before reading a follow-up scan, a radiologist needs the story: prior imaging, reports, pathology, treatment, labs. Today that means five screens and several minutes per patient."
2. **Open Andy (0:30–1:00).** The patient list → Andy. "One timeline: imaging, reports, pathology, diagnosis, visits, tumor markers, medications. A summary is already waiting in the chat, and each sentence links to its source." Click a citation number → the image opens bottom-left, the report bottom-right.
3. **Compare (1:00–1:40).** Click "Compare the two PET/CT scans side by side". Both scans appear together; the newer report is on the right. Press AI Focus: "what stayed the same, what changed, where we are now" — each point cites a report.
4. **Select and summarize (1:40–2:30).** Shift-click the PET/CT, a CEA point and the chemotherapy bar → Summarize. "A structured table and a summary across imaging, labs and treatment, built only from the selected records. Suggestions are kept separate, in amber, always marked as not medical advice."
5. **Close (2:30–3:00).** "Everything runs on standard FHIR and DICOMweb servers on this laptop, with synthetic data. The goal: a radiologist grasps the patient in seconds, and can always click back to the source."

## Rules and access

- **Advising or presenting needs no key and no setup.** We screen-share or meet in the Hackathon space.
- **If you want to run the full app yourself:** sign the SIIM Hackathon participant agreement and request your own SIIM API key (keys are personal and cannot be shared). We will share the code repository on GitHub; you rebuild the local data with your own key using the seed command.
- **Never share keys.** They live only in your own `.env` file, never in chat, code or GitHub.
- **No real patient data**, ever. Everything in the app is synthetic or de-identified.
- **Credit:** you will be listed as a team member on the project page.
