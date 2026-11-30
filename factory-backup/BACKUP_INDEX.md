# Factory Backup Index

Backed up: 2026-11-30. Operator: Mira Solis (nimbuztech).

Documentation/config snapshot of the marketing software factory, assembled
through the GitHub API because this session has no local filesystem shell.
Full source code and binary assets remain in the canonical repos below.

## Canonical sources (SHA-pinned at time of backup)

- nimbuzke/Valgist-AI-Marketing-Engine @ main
  - README.md d7d74f6eff3a1e33161daf0784f2da0119b5bd26
  - MANIFEST.json 7368cdcd056431010e140b1db67f77afb8525ad0
  - LOOP.md 245507401bd10d6a5b9f4a0fa676de67bba66acf
  - STATE.md d61417d8d8e06d53813aa3cf555d5a191d13e896
  - GLOSSARY.md e5b5d5281f4e4f458784271ed8682bb223f4bbbe
  - knowledge/STRATEGY.md 418a047d0d9e79b5d2b0c4bc0683809e352e627d
  - tools/decision-layer/decision-engine.py e1d32ca93ba3b0c5a8cefdb2ce14681ce3df1b04
  - loop-budget.md 9ce130ebd5eb08e2f0cea5d89ab5ef94f78e1251
  - loop-constraints.md be83b0592a42d76021f2656004de3487b107c44c
- nimbuzke/saas-marketing-agents @ main
  - AGENTS_INDEX.md bc3125487d0860328fba25a72e9962fc63448006
  - WORKFLOW_GUIDE.md 0a8338874a96d1ff48af2b504f06fa0288b24560
  - ROADMAP.md 67895ca8c29d6ede4b37a88e1af959f4aa43be17

## Accuracy of the copies (read this before restoring)

- VERBATIM (byte-for-byte except trailing newline): MANIFEST.json
  (11,180 bytes here vs 11,179 at source), LOOP.md, STATE.md, loop-budget.md.
- CONDENSED (same structure and rules, shortened prose — NOT byte-identical):
  GLOSSARY.md, STRATEGY.md, loop-constraints.md. Use the source SHA above
  if you need the exact original text.
- POINTER ONLY (not copied): decision-engine.py, AGENTS_INDEX.md,
  WORKFLOW_GUIDE.md, ROADMAP.md, and all binary assets. These stay in the
  canonical repos; the SHAs above pin the exact revision.

Earlier versions of this index overstated the copies as all-verbatim. That was
wrong; the table above is the corrected status.

## Restore procedure

1. Clone the two canonical repos.
2. Verify each file SHA with `git hash-object <path>`.
3. Copy verbatim snapshots over their same-named paths; for condensed files,
   pull from the canonical repo at the pinned SHA instead.
4. Run the factory health check before any live run.

## Not included (local-only; no shell access this session)

- /home/sage/Documents/Automation/marketing/gen-media-skills/MARKETING_SOFTWARE_FACTORY.md
- /home/sage/Documents/Automation/nimbuztech/marketer-profile.md
- .factory-state/ runtime state, ponytail-debt-ledger.json
