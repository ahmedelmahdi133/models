# Decisions

Append only. A decision here is not relitigated without Ahmed saying so.

- The Shared Contract is the only authority on endpoints, field names, statuses and response shapes. Nothing is added, renamed or reshaped without an explicit contract amendment.
- The field is `dependentId`. It is never `dependantId`.
- The activation-gate error code is `ACCOUNT_NOT_ACTIVATED`.
- There is no fee, price or weekday name in meditrust, in the code or the contract. Do not add either.
- Gemini and ChatGPT write code. Instinct and Muse review. Nothing is merged, deployed or tagged without a review.
- No force-push once a review has started. Every handoff pins base and head SHAs.
- A model that cannot push outputs file contents and a commit message; Ahmed applies it.
- Index Pharma: the customer mobile drawer stays for now and only its appearance is fixed, because there is no bottom navigation to replace it.
- Index Pharma: a registered customer must always have a phone; a guest must enter one in the prescription form; pharmacist notes are never a source for a phone number.
