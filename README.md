# Partnership Fit Framework
**Thomas J. Hugo Group · Partnership Fit Framework_12-12-2026_V1 · Wave 1**

Framework → system → software. This repository holds the knowledge layer: the mind map, guardrails, business backbone, translation layer, profile architecture, intake instrument and data schema that the Claude skill and the Lovable app are built from.

## Contents
| File | Module |
|---|---|
| 00_Master_Mind_Map.md | How every module connects |
| 01_Guardrails_and_Directives.md | Rules every module obeys |
| 02_Business_Backbone.md | Stages, seats, role entry/exit cycle, risk/reward, equity mechanics |
| 03_Translation_Layer_Protocol.md | AI-side modality hypotheses and their validation |
| 04_Profile_Architecture.md | One document per modality aspect + synthesis |
| 05_Intake_Instrument_v0.1.md | Question bank: shared core + Tier 1 |
| schema/person_profile.schema.json | Data structure for the app |

## Ownership rules
- This repository is **private** and holds framework knowledge only.
- **People's profiles never live here.** They go to a separate private store (01 §6).
- The app is built in Lovable with two-way GitHub sync; the backend stays portable to managed or self-hosted Supabase (R-82).

## Versioning (R-83)
- Every major update is a new version: `V1`, `V2`, … frozen as a `release/vN` branch and packed as `Partnership_Fit_Framework_KB_[DD-MM-YYYY]_V[n].zip`.
- The five most recent previous versions are always kept as releases.
- Every document carries its own version table.
