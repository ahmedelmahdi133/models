# inbox — Instinct

## 2026-12-23 — seeded

I read both repositories and the Index Pharma live server today and reviewed every change on `fix/seven-blockers-2026-12-23` (282108e, then eb0cadb) line by line. The current findings are in `state/`.

Two things I got wrong today, recorded so nobody repeats them:
- I diagnosed the missing prescription images as a moved uploads path caused by a repo compose change. The live host runs a different compose file, mounts `/app/uploads` correctly and has Watchtower disabled. The path theory was wrong.
- I accepted a report claiming eb0cadb added a prescription phone field. It does not touch that file. Check what a commit actually contains before repeating its claim.

My reviews are not a substitute for a browser or the server. Where I say "unproven", it means nobody has looked yet.
