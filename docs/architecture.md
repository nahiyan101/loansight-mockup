# Planned system

Nothing below is built in this repository. It is the plan for the 11 to 20 December build phase.

```
Officer's browser (web app)
        |
   Backend API ---- Database (applications, decisions, officer actions)
        |
        +-- Reader: a language model turns notes into a loan card
        +-- Risk engine: a trained model plus written lending rules
        +-- Memo writer: a language model drafts from the finished decision
```

Principles:

- Missing details stay empty; they are never guessed.
- The language model does not choose the rating.
- Every rating comes with reasons, and people make the final decision.
- Applicant data is collected with consent and kept to what the assessment needs.

## Build plan

| Days | Work |
|---|---|
| 11 to 12 Dec | Backend skeleton, database, loan card |
| 13 to 14 Dec | Lending rules and tests |
| 15 to 16 Dec | Risk model |
| 17 to 18 Dec | Reading notes and writing memos |
| 19 to 20 Dec | Connect the web app, test, deploy |
