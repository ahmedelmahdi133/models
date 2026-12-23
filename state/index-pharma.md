# index-pharma — current state

Last updated: 23 December 2026, by Instinct, after reading the repository and the live server.

## Repositories and branches
- Repo: `indexWeb` (`luluBack` Express/Prisma, `luluFront` React).
- `main`: b8d0bf5. Last push before 23 December was 16 December.
- `pre-production`: 0e08835, three commits ahead of main: 4eb5f95, 3b63453 (defect brief P01-P34 plus the midnight navy theme, 64 files), 0e08835 (demo login buttons behind a build flag).
- `fix/seven-blockers-2026-12-23`: eb0cadb, parent 282108e, base 0e08835. The rebase onto pre-production is clean and nothing from pre-production was dropped.
- Live site runs its own compose file on the host, which is not the compose file in the repo.

## What is open

1. **Customer mobile drawer is unreadable.** `CustomerLayout.jsx:315-364`, opened at `:174-175`, closed on route change at `:30-33`. No role gate at all; `isStaffPreview` (`:22`) is used only at `:91`. There is no bottom navigation anywhere in the code and the desktop nav is hidden below 640px, so removing the drawer would strand phone customers. Decision: keep it, fix its appearance only.
2. **Prescription phone.** The field already exists and blocks: `SubmitPrescription.jsx:23`, `:47-48`, `:73`, `:98`; backend fallback at `prescriptionController.js:163-179`. What is missing is that `User.phone` is nullable (`schema.prisma:145`) so registration does not guarantee a phone, and on the live site a registered customer did not see the field at all — a rendering bug that is still unexplained.
3. **Store branch binding.** `storeController.js:129-135` reads the setting `store_branch_id`, `:128` lets the env override it, `StoreBranchContext.jsx:41-54` prefers a saved branch. With no setting written, a first-time visitor lands on the branch with the most online products. The one-time migration can override a customer's deliberate choice, and the cart is not revalidated against the new branch.
4. **Products table.** Cost is visible again and the column arithmetic fits 1024 (532px of 736px available), but nothing has been checked in a browser. Bulk publish/hide and the online column are both hidden below 1280, so a pharmacist on 1024 to 1279 loses the actions.
5. **Bulk-online audit.** `PUT /api/products/bulk-online` has a cap of 100, an existence check and skipped ids, but its audit is `console.info`, which dies with the container, and it records a branchId for a global write.

## What is closed
- Support address unified on `indexpharma.online`; no `indexpharma.net` remains.
- Store filter no longer traps a customer in an empty catalogue (`Store.jsx:77-105`).
- Invoice total readable and the floating add-product button no longer covers the save button (`PurchaseTotalsBar.tsx:79`, `Purchases.jsx:356`).

## What the live site showed
- Upload storage is intact but empty in every subdirectory: the four prescriptions whose rows date from September and November have no files anywhere, so they are gone unless an external backup exists. Nothing to recover, and no point running a recovery script.
- The site now enforces HTTPS, so a Secure cookie can no longer be dropped on an http origin.
- The request body limit was raised at the proxy. The backend's own express and multer limits still need confirming before uploads are declared fixed.
- Sessions are 30 days server-side and there is a single backend, so a logout after a minute of work is a client or cookie problem, not an expiry setting.
