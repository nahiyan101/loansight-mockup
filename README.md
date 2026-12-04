# LoanSight

An assistant for loan officers assessing small-business loans in Bangladesh. Entry for Aethermind 2026
(Fintech track), supporting UN SDG target 9.3.

## What is in this repository

This is the **Round 1 static frontend mockup and documentation only**. It has no backend, database, API calls or
AI/ML code. Every value on screen is fixed sample data about a made-up business.

- `index.html`: the mockup (open it in a browser, or see the live page on GitHub Pages)
- `docs/architecture.md`: the planned system, safeguards and build plan

## Planned product

1. The officer enters an application or pastes notes.
2. LoanSight fills a structured loan card. Missing details stay empty and are never guessed, and the officer can
   correct any field.
3. It rates the risk as Low, Medium or High. Every reason points to a lending rule or to the model, so the officer
   can check it.
4. It drafts a credit memo. The loan committee makes the final decision.

The language model reads notes and drafts memos but never chooses the rating. A LightGBM model and written lending
rules choose it.

## Data plan

Bangladeshi bank loan data is confidential, so we will start with public US small-business loan data, then retrain
the model on local pilot data before real use. Before any pilot we will test the rules and the model for unfair
differences between groups, and applicant data will be used only with consent.

## AI and third-party tools used (rule 7.2)

- **Claude (Anthropic):** used to help write the mockup code, this documentation and the pitch deck, and to make
  the motion graphics for the pitch video.
- **Google Gemini text-to-speech (gemini-3.8-flash-tts):** used to generate the voices in the pitch video.
- **Planned for the build phase, not used in this repository:** Google Gemini API, LightGBM.

## License

MIT. See `LICENSE`.
