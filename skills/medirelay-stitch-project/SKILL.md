---
name: medirelay-stitch-project
description: Generate repo-aware Google Stitch prompts and handoff plans for MediRelay web and mobile screens.
---

# MediRelay Stitch Project

Use this skill when the user wants Google Stitch help for this MediRelay repo.

## Product context

MediRelay is a structured inter-hospital patient handoff product.

Core product realities:

- hospital admins create staff accounts
- doctors create transfers and can generate QR or secure-link share packages
- only doctor accounts can scan or open QR-linked patient records
- the receiving side must see the critical snapshot first
- offline storage, queueing, and later sync are core product behavior
- acknowledgement and activity history matter as much as the form itself

Do not redesign it into a generic dashboard app that hides the handoff urgency.

## Source-of-truth files

### Web

- `apps/web/src/App.jsx`
- `apps/web/src/pages/HomePage.jsx`
- `apps/web/src/pages/SenderPage.jsx`
- `apps/web/src/pages/ReceiverPage.jsx`
- `apps/web/src/pages/AdminPage.jsx`
- `apps/web/src/pages/OfflineDecoderPage.jsx`
- `apps/web/src/components/CriticalHeader.jsx`
- `apps/web/src/components/Timeline.jsx`
- `apps/web/src/styles.css`

### Mobile

- `apps/mobile/App.js`
- `apps/mobile/src/screens/SenderWorkspace.js`
- `apps/mobile/src/screens/ReceiverWorkspace.js`
- `apps/mobile/src/screens/AdminWorkspace.js`
- `apps/mobile/src/screens/NurseWorkspace.js`
- `apps/mobile/src/ui/theme.js`
- `apps/mobile/src/ui/primitives.js`

## Known screen intents

### Home

- landing page introducing the hospital-controlled workflow
- quick path into doctor sender and hospital admin workspaces
- demo credential surface

### Web sender

- long structured transfer form
- medication and allergy lists
- drug interaction warnings and override reason
- browser dictation
- local drafts, sync queue, and share package generation
- QR output and critical snapshot preview

### Web receiver

- doctor-only sign-in gate
- critical snapshot first
- full transfer record second
- acknowledgement side panel
- timeline at the bottom

### Mobile sender

- bedside-friendly command deck
- strong visibility for queued, synced, and severe alert counts
- local SQLite workflow
- voice summary support
- share center with QR payload

### Mobile receiver

- QR scan or pasted secure link
- critical information blocks first
- full record after that
- doctor-authenticated acknowledgement

## Style direction already present in the app

The current mobile palette is clinical and calm, not neon:

- background `#f4f8f7`
- panel white with soft mint/teal accents
- mint `#0f8c7f`
- teal `#16a394`
- coral `#d95745`
- amber `#b9801c`

Prefer a modern healthcare interface:

- calm, high-trust, readable
- dense enough for clinical use
- large hierarchy for critical data
- minimal decorative noise

## Prompt-writing rules

When producing a Stitch prompt:

1. Name the exact target screen or flow.
2. Mention the user role explicitly: hospital admin, doctor sender, doctor receiver, or nurse.
3. Preserve the product constraints above.
4. Call out the critical information hierarchy:
   - allergies
   - do-not-stop medications
   - reason for transfer
5. Mention offline or sync states when the screen depends on them.
6. Keep the prompt implementation-aware so the result can come back into React or React Native.

## Output format

Return:

- `Target`
- `Primary Stitch prompt`
- `Alternate Stitch prompt`
- `Refinement prompts`
- `Implementation watchouts`

## Example asks

- `Create a Stitch prompt for apps/web/src/pages/ReceiverPage.jsx`
- `Redesign the mobile sender workspace with the same product constraints`
- `Make the home page feel more premium but still hospital-trustworthy`
- `Create a Stitch prompt for a cleaner doctor login and QR access flow`
