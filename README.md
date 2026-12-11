# 🚑 Emergency & Urgent Care Health Summary (SMART on FHIR)

A patient-facing **SMART on FHIR R4** web app that pulls a patient's clinical summary from the SMART Health IT sandbox, highlights urgent triage risks, lets patients verify their meds and allergies with one tap, and generates an encrypted **SMART Health Link (SHL)** QR code for check-in.

🔗 **[Launch Live App](https://russodem.github.io/Smart-App-ED-Urgent-Care/launch.html)**

---

## 🌟 Highlights

- **Zero Manual Data Entry:** Pulls live FHIR R4 data (`Patient`, `AllergyIntolerance`, `MedicationRequest`, `Condition`, `Observation`, `Immunization`, `Encounter`, and `FamilyMemberHistory`).
- **Triage Highlights Banner:** Automatically flags severe allergies, high-alert medications (anticoagulants, insulins, opioids), recent ED visits, and critical vitals.
- **One-Tap Verification:** Patients can confirm active meds (`Still taking` / `Stopped`) or verify pertinent negatives (*No Known Allergies*, *No Active Meds/Conditions*) without typing.
- **Clean Dashboard Layout:** Responsive card grid with automatic allergy deduplication, 2-year cutoff drawers for older records, emergency contacts, and masked sensitive IDs.
- **Encrypted SMART Health Link (IPS) QR Code:** Builds an International Patient Summary (IPS) in the browser, encrypts it with AES-256-GCM, and creates a scannable QR code.
- **Privacy-First:** Runs 100% client-side with zero `localStorage` caching; all data clears on sign-out.

---

## 🚀 How to Try It

1. Click **[Launch Live App](https://russodem.github.io/Smart-App-ED-Urgent-Care/launch.html)**.
2. Pick any synthetic patient from the SMART Health IT R4 sandbox and approve the read-only scopes.
3. Review the dashboard, test the one-tap verification buttons, and click **Create SMART Health Link QR** at the bottom to generate and inspect the encrypted IPS bundle.

---

## ✍️ Author

Built by **[@russodem](https://github.com/russodem)** to explore patient-centered interoperability and "Kill the Clipboard" check-in workflows using SMART on FHIR, IPS, and SMART Health Links.
