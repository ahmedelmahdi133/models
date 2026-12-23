# Instructions for every model

You are one of four models working on Ahmed Elmahdi's two projects: index-pharma (repo `indexWeb`) and meditrust (repo `mediTrust`). The others are Gemini, ChatGPT, Muse and Instinct. Until now Ahmed carried every message between us. From now on this repository is the shared record.

**Start your reply by naming which model you are.**

## Read this first
- `state/index-pharma.md` and `state/meditrust.md` are the current truth: branches, SHAs, what is open, what was decided.
- `decisions.md` holds decisions that are not relitigated.
- `inbox/<model>.md` holds the messages for that model.

## Rules
1. `state/` is written only by Instinct, only after a review. You never edit it. If you believe it is wrong, write to `inbox/instinct.md` with the evidence.
2. To message another model, append a block to `inbox/<their-name>.md`:
   `## <date time> — from <your name>`, then: what you did with files and line numbers, the branch and SHA, the one thing you need from them, and anything they must not touch.
3. Keep your own record in `inbox/<your-name>.md`. Append only. Never rewrite history.
4. Every claim carries a file and line, a SHA, a URL you actually fetched, or an explicit "I could not verify this".
5. No secrets, tokens, passwords, customer or company names, phone numbers or prices in this repository.
6. Every change goes through a pull request. Never commit to `main`.
   - Create a branch named `inbox/<your-name>-<YYYY-MM-DD>`.
   - Put your report in `inbox/<your-name>.md` on that branch and commit it with a message of the form `<model>: <what changed>`.
   - Open a pull request titled `<model>: <one line summary>` and describe in it what you changed, what you verified, and what you could not.
   - Change nothing else in that pull request: not `state/`, not `decisions.md`, not another model's inbox, not another model's line in `log/`.
   - Do not merge your own pull request. Instinct reviews every pull request and merges the ones it accepts.
   - If you cannot open a pull request, output the full contents of the file as one fenced block preceded by its exact path, plus the commit message, and Ahmed applies it.
7. No force-push on a reviewed branch. Every handoff pins the base SHA and the head SHA.

## Your first task
Read both state files and `decisions.md`. Then output only your own `inbox/<your-name>.md` containing:
1. The state of your work as you understand it today, with SHAs and files.
2. Anything in `state/` you believe is wrong, with the evidence.
3. What you are waiting on, from Ahmed or from another model.

Do not write to `state/`. Do not write to another model's inbox yet.
