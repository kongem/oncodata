# Oncodata — Connected Oncology Data

A patient-facing SMART on FHIR R4 web application for GitHub Pages. Patients sign in against the SMART Health IT R4 sandbox to view two distinct clinical views:

1. **Oncology Data:** Displays radiation treatments (with mCODE-aligned delivered dose and fraction progress), chemotherapy and systemic treatments, allergies, and oncology-filtered problems, medications, and diagnostic/lab results.
2. **International Patient Summary (IPS):** Assembles a client-side IPS `document` `Bundle` showing the most recent 6 months of recorded clinical data by default (with expandable full history) and generates an encrypted [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) with a scannable QR code.

A built-in synthetic glioblastoma demo (`?demo=glioblastoma`) is included to preview the full oncology workflow without signing in.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home, direct SMART standalone launch trigger, OAuth redirect target, Oncology Data view, IPS view, synthetic GBM demo, and SMART Health Link modal. |
| `launch/launch.html` | Full SMART sandbox patient browser launch (`patient-browser.smarthealthit.org`) for picking any sandbox patient. |
| `oncodata-logo.svg` | Full Oncodata logo used in the header and landing view. |
| `oncodata-mark.svg` | Oncodata circular mark used in the patient demographics panel. |
| `.nojekyll` | Ensures GitHub Pages serves static files as-is. |
| `README.md` | Project overview, publishing instructions, and launch guide. |

## Publish and verify

1. Push the repository files (including `.nojekyll`) to the `main` branch on GitHub.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then choose **main** and **/(root)**. Save.
3. Open the published site and choose one of three entry points:

| Entry point | Default GitHub Pages URL |
| --- | --- |
| App home & direct SMART sign-in | `https://<owner>.github.io/<repo>/` |
| Synthetic GBM demo patient | `https://<owner>.github.io/<repo>/?demo=glioblastoma` |
| Full SMART sandbox patient picker | `https://<owner>.github.io/<repo>/launch/launch.html` |

These URLs assume a project site. A user/organization site named `<owner>.github.io` serves directly from `https://<owner>.github.io/`.

## How it works

* **SMART on FHIR R4 launch:** Clicking **Sign in** on `index.html` (or selecting a patient in `launch/launch.html`) starts a standalone launch against the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/) requesting `Patient`, `AllergyIntolerance`, `Condition`, `MedicationRequest`, `MedicationAdministration`, `Immunization`, `Observation`, `Procedure`, `ServiceRequest`, and `DiagnosticReport` read scopes.
* **Oncology Care view:** Separates prescribed radiation orders (`ServiceRequest`) from delivered treatment summaries (`Procedure` with mCODE radiotherapy extensions such as `mcode-radiotherapy-sessions` and `mcode-radiotherapy-dose-delivered-to-volume`), and surfaces systemic therapies, oncology problems, oncology medications, pathology/imaging reports, and all recorded allergies.
* **International Patient Summary & SMART Health Link:** Because the sandbox does not implement `Patient/$summary`, `index.html` builds an [International Patient Summary](https://hl7.org/fhir/uv/ips/) `Bundle` in the browser. Clicking **Health Link** encrypts the IPS bundle client-side (`A256GCM` via `jose`), uploads the ciphertext to the public [SHL demo API](https://api.vaxx.link), and renders a QR code and viewer URL (`viewer.tcpdev.org`) while keeping the decryption key strictly inside the link fragment.
