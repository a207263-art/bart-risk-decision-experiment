# BART Risk Decision-Making Experiment

A browser-based Balloon Analogue Risk Task (BART) experiment examining how
information source identity (Human Advisor vs. AI Decision Support System)
and historical reliability (high vs. low) affect trust and risk-taking.

![Feature preview](preview.png)

## Design

- 2 (information source: Human vs. AI) × 2 (historical reliability: High vs. Low)
  fully within-subjects design across two lab visits
- Source varies between visits; reliability varies across the two phases within
  each visit; visit order counterbalanced (ABBA), manual group assignment via a
  password-protected experimenter panel
- Each visit: baseline questionnaires, 3 practice rounds, two 20-round BART
  phases (blue balloon, max 128 pumps, +5 points/pump, recommended 45–55;
  green balloon, max 80 pumps, +8 points/pump, recommended 28–34),
  trust scales, comprehension and recall checks, final preference
- Trilingual interface (Chinese / English / Malay), local saving and CSV export,
  Google Apps Script data submission

## How to run

Open `bart_v24.html` (current version) in a modern browser. No build step or
server required (internet access needed for the Tailwind CSS and Google Fonts
CDNs). `bart_v23.html` is the previous version, kept for reference.

## Note on development

This program was built through **vibecoding** — developed iteratively with
AI assistance (prompt-driven coding), then reviewed and tested by the author.
