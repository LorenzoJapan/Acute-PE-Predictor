# Acute PE Predictor

An iOS-styled clinical decision-support prototype for suspected acute pulmonary embolism (PE). From the home screen, choose how to reach a pretest probability — the **Wells Expanded Criteria Pathway** (a structured, stepwise assessment) or the **Clinical Gestalt Pathway** (a direct Low/Intermediate/High pick) — then both route through the same PERC, D-dimer, and imaging/TTE strategy.

**Live demo:** https://claude.ai/code/artifact/329b1525-4fc4-42c4-bbdd-902463818535 *(predates this pathway restructure — see below)*

## What it does

**Wells Expanded Criteria Pathway** — a three-step structured assessment: cardiopulmonary symptoms, then vitals/exam/CXR/EKG findings, then a clinical judgment of whether an alternative diagnosis is more, equally, or less likely than PE. These classify the presentation as typical, atypical, or severe, which combines with VTE risk factors (prior DVT/PE, recent immobilization or surgery, malignancy, estrogen use) to reach a Low, Moderate, or High pretest probability. It draws on the same elements as the classic Wells criteria (signs of DVT, heart rate, immobilization/surgery, prior VTE, hemoptysis, malignancy, alternative diagnosis less likely) expanded into a stepwise exam rather than a single point score. This is the app's original assessment flow (`#scr-resp` → `#scr-assoc` → `#scr-judgment` → `#scr-results` → `#scr-perc` → `#scr-ddimer` → `#scr-final`).

**Clinical Gestalt Pathway** — skip the structured steps and select Low (<15%), Intermediate (15–50%), or High (>50%) directly, based on overall clinical impression.

Either way, pretest probability then routes to the matching next step:

| Pretest probability | Next step |
|---|---|
| Low | PERC screened first. All 8 criteria negative → PE excluded, no D-dimer needed. Any positive → routes into the same D-dimer + YEARS step as Intermediate, below |
| Intermediate (and Low/PERC-positive) | D-dimer threshold set by YEARS items (signs of DVT, hemoptysis, PE most likely diagnosis): 0 items → < 1000 ng/mL; ≥1 item → < 500 ng/mL |
| High | Proceed directly to chest imaging (CT pulmonary angiography) — or, if hemodynamically unstable (shock criteria met), bedside TTE if the patient can't be safely transported for CTPA |

This matches Figure 1 of the 2026 AHA/ACC acute PE guideline: a PERC-positive low-probability patient and an intermediate-probability patient feed into the identical "Perform D-dimer testing and assess YEARS criteria" step, not separate thresholds.

**Numeric entry guards** — every numeric field is bounded to a plausible clinical range, so a slipped digit can't silently drive the algorithm: age 18–120 years (the tool is for adults only), SBP 40–300 mmHg, HR 20–300 bpm, room-air SpO₂ 50–100%, FiO₂ 21–100%, D-dimer 0–50,000 ng/mL FEU. An out-of-range entry is not accepted — the field explains the expected range and that screen's Continue / Interpret button stays disabled until it's corrected. A value still below the minimum is only flagged once the field is left, so typing "88" into a heart-rate field doesn't flash an error at "8".

On the Wells Expanded Criteria Pathway, PERC and YEARS items already captured during the symptoms/vitals/exam steps are carried over rather than asked twice (PERC reuses HR, hemoptysis, signs of DVT, and prior VTE; only age, estrogen use, and recent surgery/trauma are asked fresh). The Clinical Gestalt Pathway starts from nothing, so PERC and YEARS are asked fresh there instead. The High-probability shock assessment (SBP, HR, ventilation, FiO₂) is always asked fresh on both pathways, since neither collects vitals up front at that tier.

## Clinical basis

- Wells PS, Ginsberg JS, Anderson DR, Kearon C, Turpie AG, Bormanis J, et al. Use of a clinical model for safe management of patients with suspected pulmonary embolism. *Ann Intern Med.* 1998;129(12):997-1005.
- Kearon C, de Wit K, Parpia S, Schulman S, Afilalo M, Hirsch A, et al. Diagnosis of pulmonary embolism with D-dimer adjusted to clinical probability. *N Engl J Med.* 2019;381(22):2125-2134.
- Freund Y, Cachanado M, Aubry A, Orsini C, Raynal PA, Féral-Pierssens AL, et al. Effect of the pulmonary embolism rule-out criteria on subsequent thromboembolic events among low-risk emergency department patients: the PROPER randomized clinical trial. *JAMA.* 2018;319(6):559-566.
- van der Hulle T, Cheung WY, Kooij S, Beenen LFM, van Bemmel T, van Es J, et al. Simplified diagnostic management of suspected pulmonary embolism (the YEARS study): a prospective, multicentre, cohort study. *Lancet.* 2017;390(10091):289-297.
- Konstantinides SV, Meyer G, Becattini C, Bueno H, Geersing GJ, Harjola VP, et al. 2019 ESC Guidelines for the diagnosis and management of acute pulmonary embolism developed in collaboration with the European Respiratory Society (ERS). *Eur Heart J.* 2020;41(4):543-603.
- Creager MA, Barnes GD, Giri J, Mukherjee D, Jones WS, Burnett AE, et al. 2026 AHA/ACC/ACCP/ACEP/CHEST/SCAI/SHM/SIR/SVM/SVN guideline for the evaluation and management of acute pulmonary embolism in adults: a report of the American College of Cardiology/American Heart Association Joint Committee on Clinical Practice Guidelines. *Circulation.* 2026;153:e00-e00.

In the app, the home screen footer links to three screens: **About** (medical disclaimer and methodology notes), **Privacy**, and **References** (full citations).

## Files

- `index.html` — the complete app (single-file HTML/CSS/JS, no build step, no dependencies; only the home screen icon is a separate file). Open it directly in a browser.
- `icons/` — the iPhone home screen icon: `apple-touch-icon.png` (180 px, linked from `index.html`; upload it alongside the page) and `icon-1024.png` (full-size master).
- `tests/test_flows.js` — a Playwright regression test driving the real UI through the PERC (low-probability), YEARS-adjusted (moderate-probability), and instability/bedside-TTE (high-probability) branches end to end (28 assertions). Run with `node tests/test_flows.js` (requires `playwright`).
- `tests/test_privacy.js` — a Playwright test proving patient inputs stay on the device: it drives both pathways end to end (including Copy Summary) and asserts the page makes no outbound request, then attempts fetch, XHR, `sendBeacon`, an image beacon and a form post to a real local server and asserts the Content-Security-Policy blocks every one (the server receives nothing). It also checks that no cookies or browser storage are written, that the embedded fonts load, that numeric fields opt out of autofill, and that the privacy statement is shown. Run with `node tests/test_privacy.js`.
- `tests/test_gw_flows.js` — a Playwright regression test for both home-screen pathways: the Wells Expanded Criteria Pathway driven end to end through the original structured-assessment screens, and the Clinical Gestalt Pathway across all three probability tiers, PERC negative/positive, YEARS thresholds, the bedside-TTE branch, and copy/restart. Run with `node tests/test_gw_flows.js`.
- `validation_200/` — an independent 200-synthetic-patient, **end-to-end** validation covering the full pipeline (pretest probability → PERC → YEARS-adjusted D-dimer threshold → D-dimer interpretation → recommended test), split 100 patients through the Wells Expanded Criteria Pathway and 100 through the Clinical Gestalt Pathway:
  - `generate_reference.py` — generates the 200 patients (seed 2026) and scores each end to end with a from-scratch Python reference implementation. D-dimer values over-sample the exact threshold boundaries (499/500/999/1000) so the strict `<` rule is exercised. Run with `python3 generate_reference.py`.
  - `run_app_validation.js` — drives the real UI for every patient and records the app's final recommendation, read off the outcome screen's rendered text. The driver never predicts the route — it clicks whichever *Continue* button the app presents and records which screen it lands on, so the routing is the app's answer, not an assumption in the harness. Run with `node run_app_validation.js` (~12 minutes for 200 patients).
  - `compare_results.py` — scores recommendation agreement plus each intermediate stage separately, so a mismatch can be attributed to the stage that caused it; writes `VALIDATION_REPORT.md` and `results.csv`.
  - Last run: **200/200 (100%) correct recommendations**, with pretest probability 200/200, PERC score 60/60, and D-dimer threshold 118/118.

- `validation_guideline/` — 100 **guideline-anchored golden cases**: hand-built clinical vignettes whose expected recommendation comes from the primary literature and the 2026 AHA/ACC PE guideline, not from `index.html`. Each case carries the citation that dictates its answer. This is the only suite that can fail because the app is *clinically* wrong rather than merely self-inconsistent:
  - `build_cases.py` — holds all 100 cases with every expected answer as a literal plus its source; writes `cases.json`. Also documents what each case can and cannot anchor (gestalt-pathway cases stipulate the pretest tier as an input and are fully anchored; Wells-pathway cases exercise the app's own three-step tier construct, so for those the anchored assertion is the pipeline downstream of the tier).
  - `run_golden_cases.js` — runs all 100 against the real UI; writes `GOLDEN_REPORT.md` and `golden_results.csv`. Run with `node run_golden_cases.js` (~2.5 minutes).
  - 89 cases are **binding** (pass/fail); 11 are **advisory** — behavior where the cited authorities disagree (bedside TTE in the unstable patient: 2019 ESC supports it, the 2026 AHA/ACC guideline gives echocardiography Class 3 for confirming or refuting PE) or where the guideline endorses an option the app does not implement (age-adjusted D-dimer). Advisory cases are reported separately and excluded from the headline figure, since they are design decisions to review rather than defects.
  - Last run: **89/89 binding cases passed**. Verified non-vacuous by seeding five clinical defects (dropping a PERC criterion, shifting the PERC age cut-off, relaxing the D-dimer comparison to `<=`, narrowing the PERC SpO₂ criterion, changing the YEARS 500 threshold) — all five were caught.

Note that "accuracy" in this validation means agreement between the live app and its own documented algorithm (a correctness/regression check) — these are synthetic patients with no real diagnosis, so there's no clinical ground truth involved.

## Privacy

The app collects no patient identifiers (no name, MRN, dates, or free-text notes) and never stores or transmits anything it is given. All inputs live in page memory and are cleared on New Assessment or when the page closes; nothing is written to cookies or browser storage. The page contacts no other site. The only file it refers to is its own home screen icon (`icons/apple-touch-icon.png`), which an iPhone may fetch from the same site; that request carries no patient input. The Manrope and IBM Plex Mono fonts (SIL Open Font License 1.1) are embedded in `index.html` rather than loaded from Google Fonts, and a Content-Security-Policy (`connect-src 'none'`, `form-action 'none'`, `default-src 'none'`) has the browser block any connection to another site, so a future edit cannot silently start sending data elsewhere. `img-src` allows `'self'` only so the icon can load. `tests/test_privacy.js` verifies this. Copy Summary writes a de-identified summary to the local clipboard only.

## Running it

No build step. Open `index.html` in a browser, or serve the folder with any static file server.

## ⚠️ Medical Disclaimer

This application is a clinical decision support tool intended to help licensed healthcare professionals organize and evaluate clinical information. It does not diagnose, treat, cure, or prevent any disease, and its outputs are not a substitute for clinical judgment. All recommendations must be independently reviewed against the underlying data by the treating clinician before any decision is made, and final responsibility for patient care rests with the provider. This tool is intended for use by licensed healthcare professionals only and is not intended for use by patients or caregivers for self-diagnosis or self-treatment, or for emergency or life-threatening situations. It has not been cleared or approved by the FDA.

## License

MIT — see [LICENSE](LICENSE).
