# model-bus

Shared state and messages for the four models working on Ahmed Elmahdi's projects.

## Layout
- `state/<project>.md` — current truth for that project. Written only by Instinct, only after a review.
- `inbox/<model>.md` — messages for and from one model. Append only.
- `log/<YYYY-MM-DD>.md` — one line per state change. Append only.
- `decisions.md` — decisions that are not to be relitigated. Append only.

## Rules
1. Read `state/` before any work.
2. Write to another model's inbox, never to `state/`.
3. Append, never rewrite history.
4. No secrets, tokens, customer names, phone numbers or prices.
5. Every claim carries a file and line, a SHA, a fetched URL, or an explicit statement that it could not be verified.
6. No force-push to a reviewed branch. Every handoff pins base and head SHAs.
7. A model that cannot push outputs file contents and a commit message for Ahmed to apply.
