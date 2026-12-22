# Oncodata - Connected Oncology Data

A patient-facing SMART on FHIR R4 web app that brings oncology related clinical records together in one place: radiation therapy, chemotherapy/systemic treatments, cancer diagnoses, allergies, medications, bloodwork, and diagnostic reports, and lets patients share an encrypted SMART Health Link (QR code) with any care team. It runs as static files on GitHub Pages against the SMART Health IT R4 sandbox, which holds synthetic patients only.

- **App:** https://kongem.github.io/oncodata/
- **Repository:** https://github.com/kongem/oncodata

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://kongem.github.io/oncodata/` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No launcher setup is needed: `index.html` already contains the sandbox settings. |
| Launch mode | Patient standalone launch (sandbox launch type `3`, with `launch/patient`) |
| Settings to enter | None. All configuration is public and already in `index.html` and `launch/launch.html`. |

### Option 1: Live SMART sandbox launch

1. Open `https://kongem.github.io/oncodata/`.
2. Select **Sign in**. The app starts a patient standalone launch and redirects to the SMART sandbox.
3. On **Patient Login**, choose any sample patient from the dropdown and select **Login**.
4. On **Authorize App Launch**, review the requested read-only permissions and select **Approve**.
5. The browser returns to `index.html`. **Success:** the page shows a dark navy **Patient Demographics** banner, two tabs (**My Cancer Care** and **Full Health Summary (IPS)**), and **Sign out** at the top right.
6. Review the filtered oncology cards under **My Cancer Care**, then switch to **Full Health Summary (IPS)** to see all five IPS sections and the **See more** toggles.
7. Select **Share Oncology Summary** or **Share My Health Summary** to generate an encrypted SMART Health Link and scan the QR code with a phone.


### Option 2: Synthetic GBM demo patient

The public SMART sandbox does not include detailed radiation therapy delivery records, so the app includes a built-in synthetic glioblastoma case to demonstrate active cancer treatment tracking without signing in:

1. Open `https://kongem.github.io/oncodata/`.
2. Select **Demo GBM Patient** (or open `https://kongem.github.io/oncodata/?demo=glioblastoma`).
3. **Success:** the page loads synthetic patient **Jordan Sample** with a **Radiation Treatments** progress card (**5 / 30 fractions delivered**, **1,000 / 6,000 cGy**, **17% complete · 25 fractions remaining**), chemotherapy instructions, oncology problems, allergies, supportive medications, weekly bloodwork, surgical pathology, and a post-op MRI report. Both **Share** buttons work in demo mode.

If sign-in shows an error, select **Sign out** (or close the tab) and start again from step 1.

## Requirement 1: Working app and clear purpose

**Who it is for:** cancer patients and their caregivers managing active treatment or follow-up across multiple clinics.

**Problem:** oncology records are typically split across systems that do not always talk to each other. Radiation prescriptions and delivered fractions live in an oncology information system (OIS), bloodwork lives in lab systems (LIS), and general medical history lives in the hospital EHR. Patients are left piecing together their treatment status, medications, and results on their own.

**What the user can do:**
- Sign in to the SMART R4 sandbox to view their demographics and clinical records across two tabs: **My Cancer Care** and **Full Health Summary (IPS)**.
- View radiation treatment progress (delivered fractions and dose compared against the prescribed course), chemotherapy and systemic therapy instructions, oncology diagnoses, allergies, supportive medications, bloodwork, and pathology/imaging conclusions.
- Switch to **Full Health Summary (IPS)** to review the most recent 6 months of recorded data across Problems, Allergies, Medications, Immunizations, and Results, or expand any card with **See more / Show recent**.
- Generate an encrypted SMART Health Link and QR code for either their **Oncology Summary** or their **Full Health Summary (IPS)**.

**Changes from the starter app:** the starter was a basic patient standalone app that displayed five IPS sections filtered against today's date and a single inline Health Link box. Oncodata redesigns the UI around a primary **My Cancer Care** tab, expands FHIR retrieval from 5 to 10 resources, adds an oncology filtering layer and an mCODE-aligned radiation progress card, anchors the IPS 6 month window to each section's most recent recorded date, moves Health Link sharing into a popup with both Oncology and IPS exports.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (FHIR R4, synthetic data).

| Resource | Request (all GET) | Used for |
| --- | --- | --- |
| `Patient` | `Patient/{id}` (`client.patient.read()`) | Patient Demographics banner (name, gender, birth date, calculated age) and exported summary bundles |
| `Condition` | `Condition?patient={id}&_count=100` | Full list in IPS Problems; filtered by ICD-10 (`C00–C96`, `D00–D09`, `D37–D48`, `Z85`, `Z51.0`, `Z51.1`), ICD-O, and oncology keywords for Oncology Problems |
| `AllergyIntolerance` | `AllergyIntolerance?patient={id}&_count=100` | Displayed in full in both My Cancer Care and IPS for treatment safety |
| `MedicationRequest` | `MedicationRequest?patient={id}&_count=100` | Full list in IPS Medications; filtered into Chemotherapy and Systemic Treatments and Oncology Medications (with `dosageInstruction`) |
| `MedicationAdministration` | `MedicationAdministration?patient={id}&_count=100` | Combined with `MedicationRequest` so administered systemic therapies appear alongside prescriptions |
| `Procedure` | `Procedure?patient={id}&_count=100` | Filtered for radiotherapy courses; reads `bodySite`, `performedPeriod`, and mCODE delivered sessions/dose extensions |
| `ServiceRequest` | `ServiceRequest?patient={id}&_count=100` | Prescribed radiation courses (linked to `Procedure`) and systemic therapy orders |
| `Observation` | `Observation?patient={id}&_count=100` | Full list in IPS Results; filtered for oncology labs in Oncology Results |
| `DiagnosticReport` | `DiagnosticReport?patient={id}&_count=100` | Combined with `Observation` in Oncology Results to create pathology and imaging `conclusion` text |
| `Immunization` | `Immunization?patient={id}&_count=100` | Full Health Summary (IPS) Immunizations section and IPS bundle |


**How the resources relate:** every clinical resource is scoped to the signed in patient via `patient={id}` (`subject` or `patient` reference). For radiation tracking, `radiationProgress()` links a delivered radiotherapy `Procedure` to its prescribed `ServiceRequest` through `Procedure.basedOn`. It compares delivered fractions and dose against the prescribed totals to calculate completion percentage and fractions remaining. If only a `ServiceRequest` exists with no delivered `Procedure`, the app does not draw a progress bar because an order alone is not evidence of delivered treatment.

**Code:** all live requests and rendering live in `index.html`: `loadSummary()` and `search()` fetch the 10 resources in parallel; `showSummary()` populates demographics and IPS cards via `fillList()`; `renderOncology()`, `radiationProgress()`, `renderRadiationCards()`, and `renderChemotherapyCards()` build the cancer care tab; `createGlioblastomaDemo()` generates the fictional GBM dataset.

## Requirement 3: SMART workflow and settings

Library: [`fhirclient.js` 3.0.1](https://docs.smarthealthit.org/client-js/), loaded from jsDelivr.

| Component | In this app |
| --- | --- |
| Launch type | **Standalone**, started from **Sign in** on `index.html` (or `launch/launch.html`). Sandbox launch type is `3` (patient standalone), encoded in `launchOptions`. Requesting `launch/patient` establishes a single patient context at sign-in. |
| FHIR server base URL (`iss`) | `sandboxIss`, built as `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. `authorize()` reads `{iss}/.well-known/smart-configuration` to discover the auth and token endpoints. |
| Client ID | `my_web_app`: public app identifier, not a secret. The app is a public client with **no client secret**; PKCE protects the code exchange, and the access token is a temporary credential issued after sign-in. |
| Scopes | `launch/patient openid fhirUser` plus read-only patient scopes for all 10 resources (`patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/MedicationAdministration.read`, `patient/Immunization.read`, `patient/Observation.read`, `patient/Procedure.read`, `patient/ServiceRequest.read`, `patient/DiagnosticReport.read`). |
| Redirect URI | `index.html` (or `../index.html` from `launch/launch.html`), resolved to `https://kongem.github.io/oncodata/index.html`. The authorization server returns the browser here with `code` and `state`. |
| Starting authorization | `index.html` (and `launch/launch.html`) calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`. The library runs discovery, saves PKCE `code_verifier`/`code_challenge` and `state` in `sessionStorage`, and redirects to the authorization endpoint. |
| Completing authorization | On redirect back with `code`, `state`, or `error`, `index.html` calls `FHIR.oauth2.ready()`. It checks `state`, exchanges the code and `code_verifier` for an access token, and returns a `client` that sends `Authorization: Bearer {access token}` on every `client.request()`. |

Flow: `index.html` (**Sign in**) → sandbox login and approval → redirect to `index.html?code=…&state=…` → code exchanged for an access token → FHIR requests with the token. See the diagram below.

## Requirement 4: Accurate and understandable information

- Labels are patient-facing (**My Cancer Care**, **Full Health Summary (IPS)**).
- Missing values fall back to plain labels (**"Gender not recorded"**, **"Date not recorded"**, **"Treatment site not recorded"**).
- Empty sections show explicit messages (*"No radiation treatment records found."*, *"No matching records found."*) rather than implying no allergies, diagnoses, or treatments. Radiation orders without a delivered `Procedure` note that an order alone is not proof of treatment.
- IPS sections show the most recent 6 months of recorded data by default, with a **See more / Show recent** toggle for complete history.
- **Limitations shown and noted:** a footer note on **My Cancer Care** reminds users that some records may not appear and to confirm details with their care team; each query caps at `_count=100` without pagination; failed requests currently fall back to empty lists in `search()`; oncology filtering uses ICD-10/ICD-O prefixes and keywords rather than a full terminology service; chemotherapy shows prescribed instructions.

## Requirement 5: Responsible development

- **Synthetic data:** live sign-ins connect only to the SMART Health IT R4 sandbox, and the GBM demo is fictional data generated locally by `createGlioblastomaDemo()`. The app must not be used with real patient data.
- **Secret protection:** the repository contains no passwords, API keys, tokens, or client secrets. As a static public client on GitHub Pages, the access token lives only in the tab's `sessionStorage` (cleared by **Sign out**), and the Health Link decryption key is generated in the browser.
- **Limitations:** read-only; connects to one FHIR server per session; informational prototype only (not medical advice, decision support, or clinically validated); Health Links use the public demo server `api.vaxx.link` without passcodes or expiry.

## Requirement 6: "Kill the Clipboard" feature

Patients can generate a SMART Health Link QR code from either tab to share an up-to-date summary with care teams without repeatedly filling out paper intake forms:

- **Share Oncology Summary** (`oncologySummaryBundle()`) exports only the filtered oncology records (including linked radiotherapy `Procedure`, `ServiceRequest`, `DiagnosticReport`, and `BodyStructure` resources) as a FHIR document `Bundle`.
- **Share My Health Summary** (`ipsBundle()`) exports the five LOINC-coded IPS sections as an International Patient Summary `Bundle`.

`createHealthLink()` encrypts the bundle client-side with `jose` (`alg=dir`, `enc=A256GCM`), uploads only the ciphertext to `api.vaxx.link`, and displays a viewer URL (`viewer.tcpdev.org`) and QR code (`qrcodejs`). Synthetic data only.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Landing page, direct sign-in, OAuth redirect target, My Cancer Care and IPS views, synthetic GBM demo, and SMART Health Link interface. |
| `launch/launch.html` | Optional full SMART Patient Browser launcher (`patient-browser.smarthealthit.org`). |
| `oncodata-logo.svg` | Full Oncodata logo for the header and landing card. |
| `oncodata-mark.svg` | Circular icon for the demographics banner. |
| `prompts/` | AI prompts used during development. |
| `.nojekyll` | Serves files as they are on GitHub Pages. |
