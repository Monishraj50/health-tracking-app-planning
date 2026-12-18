# Plan: Health & Lifestyle Companion — Product Plan + Clickable Prototype

Working name: **Kinpulse** (chosen from Kinpulse, which is already used by several health apps and a Bangalore company; Kinpulse showed no match in web searches. Trademark and domain checks are still to do)

## Context
You want a health & lifestyle app, a mobile web app first and native apps later, where a patient:
1. Uploads health reports (blood tests, prescriptions, scans) → the app extracts the values and tracks them over time
2. Gets daily lifestyle suggestions based on those reports (diet, sleep, activity, hydration)
3. Sees a research feed of what's new worldwide about *their* medications and diagnoses
4. Logs everyday things (meals, water, sleep, mood, symptoms, vitals, medication taken)
5. Gets reminders (meds, water, exercise, appointments, re-tests)
6. Gets exercise plans and tracks workouts

The working directory is empty, so this is greenfield. Deliverables for this step: **(a) a product/tech plan** and **(b) a clickable, mobile-first prototype** with realistic mock data.

---

## Part A — Product plan

### Core modules
| Module | What it does | MVP? |
|---|---|---|
| Onboarding & profile | Age, sex, height/weight, conditions, meds, allergies, goals | ✅ |
| Report vault | Upload PDF/photo → OCR + AI extracts biomarkers (HbA1c, LDL, Vit D…) → trend charts, flags out-of-range | ✅ |
| Today (home) | Health score, today's plan, reminders due, quick-log buttons | ✅ |
| Daily log | Water, meals, sleep, mood, symptoms, BP/glucose/weight, meds taken | ✅ |
| Reminders | Meds (dose/time), water, movement, appointments, "re-test in 3 months" | ✅ |
| Exercise | Plans adapted to conditions (e.g. low-impact for knee pain), workout log, step goal | ✅ |
| AI insights | Daily suggestions tied to report values + logs; chat "Ask about my health" | ✅ (basic) |
| Research feed | News/studies/drug-safety alerts filtered to user's meds & diagnoses, AI summarised in plain language | ✅ (basic) |
| ⭐ Report explainer | Snap any lab report → plain-language explanation in English, Hindi, Tamil, Telugu…; free, no sign-up needed (main acquisition hook) | ✅ |
| ⭐ Family profiles | One account, many profiles (parents, spouse, kids); caregiver alerts ("Papa missed his BP tablet") | ✅ |
| ⭐ WhatsApp reminders | Medicine/water/re-test reminders on WhatsApp; reply "taken" to mark done (works for elderly users) | ✅ |
| ⭐ Health age score | "Your body is 52, you are 46 — here's how to bring it down"; shareable card | ✅ |
| ⭐ Emergency card | Lock-screen card: blood group, allergies, current meds, emergency contacts; SOS shares location with family | ✅ |
| ⭐ Doctor visit summary | One-tap one-page PDF: trends, symptoms, missed doses, questions to ask | ✅ |
| 🔥 Prescription photo → reminders | Snap a prescription or medicine strip → AI reads medicine, dose, timing, duration → one tap creates all reminders + refill date; flags clashes with current meds | ✅ |
| 🔥 Daily "I'm okay" check-in | For parents living alone: WhatsApp message each morning ("Reply 1 if you're okay"); no reply by 10 am → retry, then alert children with a call button | ✅ |
| 🔥 "My health year" + before/after cards | Spotify-Wrapped-style story: adherence %, km walked, biggest win, results improved; before/after share card for any improved result (e.g. HbA1c 6.4 → 5.9) | ✅ |
| Habit tracker | Small daily habits tied to report values (post-meal walk for sugar, morning sun for Vit D); streaks; habit → result link shown at re-test | Phase 2 |
| Indian food logging | Photo of thali or pick from list (dal, roti, idli, biryani…) with Indian nutrition data | ✅ |
| ABHA / ABDM link | Create/link ABHA ID, pull existing records via consent, share with doctors | ✅ |
| Voice logging | "Aaj do roti aur dal khaya, sugar 110 tha" → parsed into log entries; local languages | Phase 2 |
| Medicine stock & refills | Pill count, "5 tablets left — reorder?" | Phase 2 |
| Interaction check | Warn when a new medicine clashes with current meds or allergies | Phase 2 |
| Daily check-in & streaks | 2-minute check-in (water, mood, meds, one tip), streaks | Phase 2 |
| Challenges | "30 days of post-meal walks" → re-test → show before/after | Phase 2 |
| Weekly health story | Sunday summary with charts and wins | Phase 2 |
| Seasonal & local alerts | Dengue season, heatwave, AQI (asthma), fasting advice (Ramadan, Navratri) for diabetics | Phase 2 |
| Wearables & devices | Google Fit / Health Connect, Apple Health, smartwatches, Bluetooth BP monitors & glucometers | Phase 2 |
| Women's health | Periods, PCOS, pregnancy, menopause — linked to thyroid/iron/Vit D reports | Phase 2 |
| Mental health | Mood trends, stress check-ins, guided breathing, sleep hygiene | Phase 2 |
| Vaccination tracker | Child immunisation schedule + adult vaccines | Phase 2 |
| Family leaderboard | Weekly steps & medicine adherence across family profiles | Phase 3 |
| Doctor-reviewed content & teleconsult | Named medical reviewers; optional consult when something is flagged | Phase 3 |

### Tech stack (recommended)
- **Frontend:** React + TypeScript, built as a **PWA** (installable, offline, push notifications). Later wrap with **Capacitor** or move to **React Native/Expo** for App Store/Play Store — code & design system reused.
- **Backend:** Node (NestJS or Fastify) or Supabase (Postgres + Auth + Storage) for speed.
- **AI:** Claude API for report extraction (vision on PDFs/photos), daily suggestions, plain-language research summaries, and chat.
- **Research sources:** PubMed E-utilities, ClinicalTrials.gov, openFDA (drug labels, recalls, adverse events), WHO/CDC news feeds — fetched on a schedule, matched to the user's meds/conditions, summarised by AI.
- **Reminders:** Web Push (PWA) + **WhatsApp Business API** now; native local notifications later.
- **India integrations:** ABDM sandbox → ABHA creation/linking and consent-based record sharing (as a PHR app); Indian lab report formats (Thyrocare, Lal PathLabs, Metropolis, SRL); Indian food nutrition database; AQI data for local alerts.
- **Languages:** English + Hindi first, then Tamil, Telugu, Kannada, Marathi, Bengali (UI strings + AI output + voice input).
- **Security/compliance:** encryption at rest & in transit, explicit consent, data export/delete, region-appropriate compliance (HIPAA in US / GDPR in EU / DPDP Act in India). Clear "not medical advice — consult your doctor" framing on every AI suggestion.

### Data model (core)
`User`, `Profile`, `Report` (file, date, lab) → `Biomarker` (name, value, unit, ref range, flag), `Medication`, `Condition`, `LogEntry` (type, value, time), `Reminder` (type, schedule, last done), `Workout`, `Insight`, `ResearchItem` (source, url, matched meds/conditions, summary).
Added for new features: `Account` → many `Profile`s (family) with `CaregiverLink` (who gets alerts), `EmergencyCard`, `MedicineStock`, `HealthAgeSnapshot`, `Challenge`, `ConsentRecord` (ABHA/DPDP), `FoodItem` (Indian nutrition DB).

### India market
Similar apps exist, but each covers only part of this idea:
- **Report readers:** Bharat Swasth, Bioscript.ai, VitalMap, DrKumar.ai, Blood Trends
- **ABHA health-record apps:** Eka Care, ABHA app, Aarogya Setu 2.0, Ambula
- **Condition coaching (mostly diabetes, paid):** Sugar.fit, Fitterfly, BeatO, HealthifyMe, Ultrahuman

**How Kinpulse stands out:** one app that connects reports → daily suggestions → reminders → exercise; a personalised research feed (no competitor found); not limited to one condition; family-first; WhatsApp and local languages; ABHA from day one. Must comply with the **DPDP Act** from launch.

### Trust
- Every suggestion explains its reason ("Because: LDL 128 mg/dL")
- Named doctors review content and rules
- Clear consent, ABHA-based sharing, one-tap export and delete
- "Not medical advice" framing; flag anything urgent to see a doctor

### Revenue (later)
1. Home lab-test booking (triggered by "re-test due" reminders)
2. Medicine delivery (from refill alerts)
3. Premium plan: family profiles beyond 2, AI chat, doctor summaries, coaching
4. Corporate wellness and insurance partnerships (rewards for healthy habits)

### Roadmap
1. **Phase 0 (now):** clickable prototype → validate flows & design; family switcher, health age, emergency card and doctor summary added to the prototype (v2); rich animated UI + prescription scan, daily check-in and health year story (v3)
2. **Phase 1 – MVP (≈10–12 wks):** auth, family profiles, report upload + AI extraction + free report explainer (English + Hindi), prescription photo → reminders, logs with Indian food, reminders (push + WhatsApp), daily "I'm okay" check-in for parents, health age score, emergency card, doctor summary PDF, ABHA linking, basic insights, research feed, PWA, DPDP compliance
3. **Phase 2:** "My health year" recap + before/after share cards, habit tracker, voice logging, more languages, wearables & devices, refills, interaction check, streaks/challenges/weekly story, seasonal & AQI alerts, women's health, mental health, vaccinations, chat assistant
4. **Phase 3:** native apps (Capacitor/Expo), family leaderboard, doctor-reviewed teleconsult, lab-test booking and pharmacy partners, insurance/corporate plans

### Risks and how we handle them

**1. Medical advice liability**
- Suggestions come from a **rule library written and signed off by doctors**; AI only words them in plain language, never invents medical advice.
- **Hard limits:** never tell anyone to change or stop a medicine dose; never diagnose; anything above "red flag" values (e.g. glucose > 300, BP > 180/120, Hb < 8) shows a "see a doctor today" card instead of tips.
- Every suggestion shows its reason ("Because: LDL 128") and a "not medical advice" line. Terms of use and consent screen drafted by a health-tech lawyer.
- 2 advisor doctors (a physician + an endocrinologist/cardiologist) from day one; quarterly review of all rules; a "report a problem" button on every tip.
- Professional liability / cyber insurance before public launch.

**2. Medical-device regulation (CDSCO)**
- Get a written legal opinion before building: does "explain and trend lab values" count as Software as a Medical Device under the Medical Devices Rules?
- Design the first version as **wellness + record-keeping** (explain, track, remind) rather than diagnosis or treatment, which keeps it lower-risk.
- If later features need approval (e.g. risk scores used for treatment), plan for it as a separate, certified module.

**3. Data protection (DPDP Act) and security**
- Clear consent per purpose (store, analyse with AI, share with family, share with doctor); easy withdrawal; export and delete in one tap.
- Encryption in transit and at rest; host in an India cloud region; strict access logs; no health data in analytics tools or logs.
- AI provider used under a no-training / zero-retention agreement; strip names and IDs before sending reports where possible.
- Family access only with the person's consent (or as guardian for children/dependents), and they can revoke it.
- Security audit / penetration test before launch; written breach-response plan; appoint a data protection contact.
- Get **ABDM certification** as a PHR app (sandbox → certification) — it also builds trust.

**4. AI reading mistakes**
- **User confirms every value** before it is saved (already in the prototype flow).
- Automatic sanity checks: impossible values, unit mismatches (mg/dL vs mmol/L), values far from the person's history → highlighted for re-check.
- Build a test set of **500+ real, anonymised Indian lab reports** (Thyrocare, Lal PathLabs, Metropolis, SRL, local labs, handwritten prescriptions); release only when accuracy is above an agreed bar (target ≥ 98% on values and units).
- Show the original report next to extracted values; low-confidence values marked "please check".

**5. Competition from big players**
- Win on **focus**: families managing parents' chronic conditions — the big apps treat each user alone.
- Win on **trust and experience**: explained suggestions, WhatsApp-first, Hindi and regional languages, simple design for elderly users.
- Build **data advantages** they can't copy fast: long-term trends per family, doctor summaries doctors actually like.
- Move fast with small releases every 2 weeks; talk to users every week.

**6. Research feed quality**
- Only trusted sources (PubMed, ClinicalTrials.gov, openFDA, CDSCO/WHO/ICMR alerts); AI summary must link to the source and state the study type and size.
- Doctor reviews items before they go live at first; later, only safety alerts and guideline changes get human review, the rest is spot-checked.
- Wording rules: no "cure", no "proven" for small studies; always "talk to your doctor before changing anything".

**7. Users dropping off**
- Habit loop: WhatsApp reminders + 2-minute daily check-in + caregiver nudges + weekly health story.
- Re-test reminders bring people back every 3–6 months with a new report → new health age.
- Track retention from the first week (day-1, day-7, day-30); fix the biggest drop-off before adding features.

**8. Elderly users**
- WhatsApp as the main channel (reply "taken"); large text mode; voice input in Hindi first.
- Caregiver can set everything up for the parent; the parent only needs WhatsApp.
- Test every release with 5–10 users over 60.

**9. Low willingness to pay**
- Free core (report explainer, reminders, 1 family member) to grow; earn from **lab-test bookings and medicine delivery** first (commission, no extra cost to user).
- Premium (~₹99–199/month or yearly family plan) for more family members, AI chat, doctor PDFs, coaching.
- B2B later: employers and insurers pay for programmes; clinics pay for a doctor dashboard.

**10. AI and messaging costs**
- Use smaller, cheaper models for simple tasks (unit checks, short tips) and the strongest model only for reading reports and chat; cache common explanations.
- Template-based WhatsApp messages, batched daily; let users pick push vs WhatsApp.
- Track cost per active user monthly; keep it well below revenue per user.

**11. Trust takes time**
- Show advisor doctors' names and credentials in the app; publish how suggestions are made.
- Partner early with 1–2 diagnostic labs and a few clinics (pilot), collect doctor and user testimonials only from real users.
- ABDM certification and a public privacy page in simple language.

**12. Scope too big**
- Strict MVP: report explainer, family profiles, reminders (push + WhatsApp), doctor summary, emergency card. Everything else waits for data.
- Rule for adding features: only if it improves 30-day retention or revenue in tests.

### Action timeline
| When | Do |
|---|---|
| Weeks 1–2 | Test the prototype with 20–30 people (families caring for parents); interview 5 doctors; legal opinion on CDSCO + DPDP; choose launch segment and city |
| Weeks 3–4 | Sign 2 advisor doctors; write the suggestion rule library and red-flag thresholds; collect anonymised reports for the AI test set; ABDM sandbox registration |
| Weeks 5–14 | Build the MVP (strict scope); AI accuracy testing each sprint; security setup; consent flows |
| Weeks 15–16 | Security audit, insurance, terms & privacy policy; closed beta with 100–200 families |
| Weeks 17+ | Measure retention and cost per user; ABDM certification; first lab partner; public launch in one city/state, then expand |

---

## Part B — Prototype (built — v4)

Live link: https://claude.ai/artifact/QCaweN7ih9wPrenYtLjZb7

**Added in v2:** family profile switcher (sample father profile with his own reports, reminders and research feed), caregiver alert for missed medicines, health age score with breakdown, emergency card with SOS, doctor visit summary.

**Added in v3 — rich, interactive UI + top 3 features:**
- *Look & motion:* animated splash, coloured hero with three activity rings (meds, water, move), count-up numbers, swipeable suggestion carousel, sliding tab indicator, draggable bottom sheets, ripple taps, haptic buzz, confetti on goals, wave-filled water cup, full dark mode, reduced-motion support
- *Reports:* tappable body map (thyroid, heart, sugar, kidney, blood, bone) with organ tiles; animated trend charts with drag/hover tooltip; health age gauge with moving needle; "AI is reading" scan animation
- *Exercise:* guided workout with countdown ring per move and a breathing circle at the end
- *Emergency:* press-and-hold SOS (1.5 s) to avoid accidental taps
- *Prescription photo → reminders:* scan animation, medicine cards with dose/time/duration, clash note (iron vs thyroid tablet), one tap creates reminders + refill date
- *Daily "I'm okay" check-in:* WhatsApp-style chat (sent 8 am → waiting → no reply by 10 am → retry → alert with call button); try "reply 1" or "reply 2 – need help"
- *"My health year" story:* 6 full-screen slides with auto-advance, tap left/right, hold to pause; before/after share card for any improved result

**Added in v4: design pass using Unslop, Hallmark, Hairline and Astryx**

Direction (written first, as Unslop asks):
- *Product:* a family health companion that reads reports and prescriptions, tracks results, reminds about medicines and checks on parents.
- *Character:* calm, exact, warm.
- *World:* lab printouts and pharmacy labels, so paper and ink on a warm neutral ramp, with one teal accent.
- *Moments (one per screen):* body map and trend chart, the prescription result, the health-year story, the loupe on the Reports screen.
- *Signature:* the pulse line from the logo, used as the status mark on the daily check-in.

What changed:
- Warm neutral surfaces, one teal accent, red only for out-of-range values and emergencies; no gradients, glows, blobs or colour-wash cards
- Figtree at weights 400 to 600; no tracked capitals; sentence case; tabular figures
- 4 px spacing, radius by size (chips 10, cards 16, sheets 20); hairline borders instead of shadows
- Motion trimmed to what explains something: one easing curve, no bounce, no looping decoration (only live progress: scanning, breathing, typing); confetti removed from taps
- Copy: no greeting headline (the Today title names the day), no exclamation marks, no dot-joined meta strings, no sparkle icons
- Health-year story: teal, ink and paper slides instead of five colours
- Hairline: the `loupe` figure on the Reports upload card (explains "we read your report"), bundled alone at about 17 KB
- Not used: Astryx needs a React and StyleX build, so it stays for the real product (its idea of theming through CSS variables is already used here); the 21st.dev MCP could not be reached from this environment

Credits: Unslop by Damir Sokolovsky (CC BY 4.0), Hallmark by Together AI, Hairline by Lucas Markes (MIT, bundled in `index.html`), Astryx by Meta.

A **single-file, mobile-first clickable prototype** (HTML + CSS + vanilla JS, no build step) so you can open it instantly on your phone. Mock data for a sample patient (e.g. pre-diabetic, high LDL, low Vit D, on Metformin + Atorvastatin). Data entered during the demo persists in `localStorage`.

**File:** `/home/user/vitalis-prototype/index.html` — also published as a private Claude artifact so you get a link to open on your phone.

### Screens (bottom tab bar: Today · Reports · Log · Exercise · Discover)
1. **Today** — greeting, health score ring, AI suggestions for today ("Your Vit D is low → 15 min morning sun"), reminders checklist (tick to complete), water tracker, quick-log chips
2. **Reports** — list of uploaded reports, "Upload report" flow (pick file → simulated "AI is reading your report…" → extracted biomarkers table with normal/high/low flags), biomarker detail with trend chart (inline SVG)
3. **Log** — add entries (water, meal, sleep, mood, symptom, BP, glucose, weight, med taken), timeline of today's entries
4. **Exercise** — today's plan adapted to conditions, start/complete workout, weekly activity bars, step goal
5. **Discover (Research)** — feed of news/studies filtered by "Metformin", "Atorvastatin", "Pre-diabetes", with source tag, plain-language summary, "why this matters to you"
6. **Reminders sheet** — add/edit reminders (med, water, exercise, appointment, re-test)
7. **Profile** — conditions, meds, allergies, goals; disclaimer

Design: clean health aesthetic (soft greens/teals, rounded cards, large tap targets), max-width phone frame on desktop, full-screen on phone.

## Verification
- Open the prototype in headless Chromium (Playwright, iPhone viewport), click through every tab and the upload/log/reminder flows, check for console errors, and screenshot key screens.
- Publish as an artifact and share the link; send the screenshots.
