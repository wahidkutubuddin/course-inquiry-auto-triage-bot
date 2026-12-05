# Bonus: Lovable Front End (optional)

This folder covers the optional Lovable front-end bonus. It is separate from the core assignment submission in the repo root. The bonus is not required for the core assignment.

## What it shows

An end-to-end demo: a Lovable front end sends a course inquiry to the n8n production webhook, and the result (triage route, sheet row, alert) appears in the same flow as the core test table.

## Links

- Lovable app: https://bangla-course-ask-and-answer.lovable.app
- Bonus demo video (Google Drive folder "Bonus - Lovable Front End"): https://drive.google.com/drive/folders/1O3iRckLzx-a-lnw0PcjSx1ncDIB90maK?usp=sharing
- Video file directly: https://drive.google.com/file/d/1z67M5fRQ-stKY5a9Bs4k4nBgx3D7wNDC/view
- The video is not stored in this repo. Use the Drive link.

## Scope and honesty notes

- Core test evidence (executions 42, 46, 47, 48 and the other rows) is in the root `docs/Final_Test_Table.csv`, not in this bonus.
- This bonus does not change the n8n workflows in `workflows/`.
- Known limits of the core workflow (60 s Claude timeout pending, duplicate check not atomic, Gmail send untested) apply here as well. See the root README, section 9.
