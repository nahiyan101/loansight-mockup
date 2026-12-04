# Planned system

Nothing below is built in this repository. It is the plan for the 11 to 20 December build phase.

```
Officer's browser (web app, React)
        |
   Backend API (Python) ---- Database (applications, decisions, officer actions)
        |
        +-- Reader: a language model (Gemini API) turns notes into a loan card
        +-- Risk engine: a LightGBM model plus written lending rules choose the rating
        +-- Memo writer: a language model (Gemini API) drafts from the finished decision
```

## Principles

- Missing details stay empty; they are never guessed.
- The officer can correct any field on the loan card.
- The language model does not choose the rating.
- Every reason points to a lending rule or to the model, so the officer can check it.
- Every application, decision and officer action is stored, so each rating can be checked later.
- People make every final decision.

## Data plan and safeguards

- Bangladeshi bank loan data is confidential, so we will start with public US small-business loan data, then
  retrain the model on local pilot data before real use.
- Before any pilot, we will test the rules and the model for unfair differences between groups.
- Applicant data is used only with consent, and only what the assessment needs.

## Build plan

| Days | Work |
|---|---|
| 11 to 12 Dec | Backend, database, loan card |
| 13 to 16 Dec | Lending rules, tests, risk model |
| 17 to 18 Dec | Note reading and memo drafting |
| 19 to 20 Dec | Connect, test, deploy |
