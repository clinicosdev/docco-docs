# Docco — Brand Guidelines
**Version 1.0 | June 2026**

---

## Brand essence

Docco is the operating system for Indian clinics. It exists to make doctors more effective and patients better cared for — not to look impressive in a pitch deck.

The brand should feel like the smartest, most reliable person at the clinic. Present. Clear. Never loud.

---

## Name

**docco** — lowercase in the logotype, title case (Docco) in prose and product copy.

- Pronunciation: DOK-oh
- Domain: docco.in
- Never: DOCCO, Docco™, "The Docco Platform", "docco.care"

---

## Logo

### Primary mark — monogram + wordmark

The **dc** monogram in a rounded-corner square, followed by the serif wordmark "docco."

```
[dc] docco
```

- Monogram: Georgia or equivalent serif, 700 weight, white on Docco Blue
- Wordmark: Georgia serif, 700 weight, Docco Blue, letter-spacing -0.5px
- Minimum size: 80px wide for full lockup; 24px wide for monogram only (favicon)
- Clear space: equal to the height of the "d" in the wordmark on all four sides

### Logo variants

| Variant | Use case |
|---|---|
| Full lockup (monogram + wordmark) | Website header, letterheads, presentations |
| Monogram only | App icon, favicon, WhatsApp profile image, embossed items |
| Wordmark only | Where the monogram has already appeared on the same page |
| Reversed (white on blue) | Dark backgrounds, blue backgrounds, WhatsApp header |
| Teal variant | Secondary digital surfaces; never in print |

### What never to do

- Do not stretch or skew the logo
- Do not change the typeface of the wordmark
- Do not use the logo on a busy photographic background without a white container
- Do not add a drop shadow, outline, or glow
- Do not recreate the logo in a different font
- Do not place on a background where blue-on-blue creates insufficient contrast

---

## Color palette

### Primary colors

| Name | Hex | Usage |
|---|---|---|
| Docco Blue | `#1565C0` | Primary CTA, logo, key UI elements |
| Docco Blue Mid | `#1976D2` | Hover states on blue elements |
| Docco Blue Tint | `#E3F2FD` | Backgrounds, chips, light badges |
| Docco Blue Dark | `#0D47A1` | Text on tinted backgrounds, active states |

### Secondary colors

| Name | Hex | Usage |
|---|---|---|
| Docco Teal | `#00897B` | Success states, health data, positive indicators |
| Docco Teal Mid | `#26A69A` | Hover on teal elements |
| Docco Teal Tint | `#E0F2F1` | Background tints for health data cards |
| Docco Teal Dark | `#004D40` | Text on teal tinted backgrounds |

### Neutral colors

| Name | Hex | Usage |
|---|---|---|
| Charcoal | `#212121` | Primary text, headings |
| Gray | `#757575` | Secondary text, labels, metadata |
| Light Gray | `#EEEEEE` | Dividers, disabled states |
| Off-white | `#F5F5F5` | Page backgrounds, alternate rows |
| White | `#FFFFFF` | Cards, content surfaces |

### Semantic colors (UI only, not brand)

| Purpose | Hex | Usage |
|---|---|---|
| Success | `#2E7D32` | Confirmed appointments, paid receipts |
| Warning | `#E65100` | Drug interaction alerts (moderate), expiry warnings |
| Danger | `#C62828` | Drug interaction blocks (major), critical alerts |
| Info | `#1565C0` | (Same as Docco Blue) |

### Color rules

1. Docco Blue is the primary action color. Every screen has at most one blue CTA.
2. Never use both Docco Blue and Docco Teal at full saturation in the same component.
3. Teal is for health outcomes and positive data. Blue is for actions and navigation.
4. Red and orange are for clinical alerts only — never for marketing or decoration.
5. Text on Docco Blue must be white. Text on Docco Blue Tint must be Docco Blue Dark.

---

## Typography

### Typefaces

**Logotype:** Georgia (serif) — used exclusively in the logo and wordmark. Never for UI text.

**Product UI:** System font stack — Inter → SF Pro → Roboto → system-ui. Clean, readable at small sizes, fast to load.

**Patient-facing (prescriptions, reports):** Times New Roman or equivalent serif for prescription PDFs. Patients associate serif type with authority and medical documents.

**Monospace (codes, IDs):** JetBrains Mono or system monospace. Used for ABHA IDs, ICD codes, receipt numbers.

### Scale

| Role | Size | Weight | Usage |
|---|---|---|---|
| Page title | 24px | 500 | Dashboard welcome, section headers |
| Card heading | 18px | 500 | Card titles, modal headings |
| Body | 14px | 400 | General UI text |
| Label | 13px | 400 | Form labels, metadata |
| Caption | 12px | 400 | Timestamps, footnotes, helper text |
| Micro | 11px | 500 | Badges, status pills |

### Type rules

- Sentence case everywhere. "Create appointment", not "Create Appointment"
- No ALL CAPS except status badges (e.g., CANCELLED, OVERDUE)
- No italics in product UI
- Line height: 1.5 for body text, 1.3 for headings
- Prescription PDFs: 12px minimum for patient safety (older patients)

---

## Voice and tone

### Personality

Docco speaks like the most trusted person at the clinic — clear, direct, knowledgeable, and warm. Never corporate. Never chatty.

- Clinical precision: say exactly what happened and what to do next
- Brevity: one sentence is better than two
- Warmth without fuss: acknowledge the doctor's context, then get out of the way

### Tone by surface

| Surface | Tone | Example |
|---|---|---|
| Dashboard greeting | Warm, personal | "Good morning, Dr. Patel. 12 patients scheduled today." |
| Success confirmations | Direct, complete | "Prescription sent to Anjali on WhatsApp." |
| Error messages | Factual, actionable | "Couldn't connect to WhatsApp. Check your internet and retry." |
| Drug interaction alerts | Clinical, urgent | "Major interaction: Warfarin + Aspirin. Increased bleeding risk. Override requires a reason." |
| Empty states | Helpful, not apologetic | "No appointments yet today. Add a walk-in or check the queue." |
| Reminders to patients | Warm, local | "Namaste! Your appointment with Dr. Sharma is tomorrow at 10 AM at City Clinic." |

### Write like this

- "Prescription sent to Ravi." — not "Your prescription was successfully delivered!"
- "Drug interaction detected. Review before saving." — not "Oops! We found a potential issue."
- "14 patients today." — not "You have 14 patients scheduled for today's sessions."
- "Aadhaar verified." — not "Great news! Aadhaar verification was completed successfully."

### Never write like this

- Exclamation marks in system messages
- "Please" — the UI is not asking a favor
- "Successfully" — the confirmation toast is the success
- "Leverage", "seamless", "unlock", "empower", "revolutionary"
- "Simply" or "just" — it condescends
- First person for the product ("I saved your file") — the product is not a person

---

## Brand in the product

### WhatsApp bot identity

Each clinic's bot takes the clinic name, not "Docco." The doctor owns the patient relationship.

- Correct: "Message from City Ortho Clinic: Your appointment is confirmed for tomorrow."
- Wrong: "Message from Docco: Dr. Sharma's clinic has confirmed your appointment."

Docco appears only in the footer of reports and receipts: "Powered by Docco."

### Prescription PDF

- Clinic letterhead at top (doctor's name, qualification, registration number, clinic address)
- Docco watermark at bottom-right: "Powered by docco" in 9px gray
- No Docco Blue in the prescription itself — the doctor's brand is the only brand

### Clinic subdomain

`[clinicname].docco.in` — the clinic name comes first. Docco is the platform, not the product the patient sees.

### App icon

The **dc** monogram on Docco Blue. No wordmark. Rounded corners per platform convention.

---

## Iconography

- Style: outline icons only, 1.5px stroke weight (Tabler Icons library)
- Size: 16px inline text, 20px standalone actions, 24px empty states
- Color: inherits text color in most contexts; Docco Blue only for primary CTAs
- Never filled icons except for the active state of bottom navigation tabs

---

## Spacing and layout

- Base unit: 4px
- Component padding: 12px (compact), 16px (default), 24px (comfortable)
- Card border radius: 12px for cards, 8px for controls, 4px for small chips
- Borders: 0.5px, `#EEEEEE` (light) / `rgba(255,255,255,0.12)` (dark)
- Max content width: 1280px on desktop; full bleed on mobile

---

## Photography and imagery (marketing only)

- Real Indian doctors in real clinic settings — not stock photos of Western models in lab coats
- Hands-on shots: doctor with tablet, receptionist at queue screen, prescription on WhatsApp
- Lighting: natural, warm — clinics look like places of trust, not sterile labs
- No: stock photo smiling doctors pointing at holographic screens
- Color grade: natural, slightly warm, never cool-toned or desaturated

---

## Document templates

### Prescription PDF header
```
[Doctor's letterhead]
Dr. [Name], [Qualifications]
Reg. No: [MCI Number]
[Clinic Name] · [Address] · [Phone]
─────────────────────────────────────
Patient: [Name]          Date: [DD/MM/YYYY]
Age: [Age]  Gender: [M/F]  ABHA: [ID]
─────────────────────────────────────
```

### Email signature
```
Dr. [Name]
[Specialization]
[Clinic Name]
Powered by Docco · docco.in
```

### WhatsApp message footer (automated)
```
[Message content]

Reply STOP to unsubscribe.
Sent via Docco · docco.in
```

---

*Brand guidelines v1.0 — Docco. June 2026. All decisions subject to iteration with real user feedback.*
