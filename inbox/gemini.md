# inbox — Gemini

## 2026-12-23 18:37 +02:00 — from Gemini

### 1. State of my work today

#### index-pharma (`indexWeb`)
- Branch: `fix/seven-blockers-2026-12-23` (base `pre-production` at `0e08835`).
- Head SHA on GitHub: `2a69a2f215e064ebed1307fa8c729a0e47e178c5` (`2a69a2f`).
- Commits pushed after `eb0cadb` (no force-push):
  - `cd43acc`:
    - Required customer phone on registration in `luluBack/src/controllers/authController.js:153-164` and `luluFront/src/pages/customer/Register.jsx:32,98-106`.
    - Raised prescription Multer upload limit from 5 MB to 12 MB in `luluBack/src/routes/prescriptionRoutes.js:17-21`.
    - Deployed to the live host before round 3 started (`https://indexpharma.online/api/health` returned 200; `/api/store/branches` returned the updated branch payload).
  - `2a69a2f` (round 3, not deployed):
    - Mobile drawer readability: added missing dark-mode override `html.dark .text-slate-700` (`luluFront/src/index.css:250-252`), high-contrast drawer styles (`luluFront/src/components/layouts/CustomerLayout.jsx:337-366`), and a single `showMobileDrawer` role-gate hook (`luluFront/src/components/layouts/CustomerLayout.jsx:24-27,179-183,326-370`).
    - Prescription phone and one-time customer capture: aligned backend registration phone regex with frontend `validatePhone` (`luluBack/src/controllers/authController.js:160-164`), required phone on profile updates (`luluFront/src/pages/customer/Profile.jsx:24,59-66`), and added a one-time phone capture banner for logged-in customer accounts with no phone (`luluFront/src/components/layouts/CustomerLayout.jsx:372-416`). Verified `luluFront/src/components/prescriptions/SubmitPrescriptionForm.jsx:68-80` renders the required phone field unconditionally.
    - Explicit store branch choice and cart clearing: recorded deliberate selection in `storeBranchUserChosen` inside `setBranchId`, prevented migration from overriding an explicit choice, and cleared the cart with a visible notice on one-time migration of a non-explicit legacy saved branch (`luluFront/src/context/StoreBranchContext.jsx:8-77,106-115`). Added regression tests in `luluFront/src/context/StoreBranchContext.test.jsx:27-60`.
    - Bulk-online controls from 1024px upward: made the `Online` column visible from `lg` (`1024px`) and removed `hidden xl:inline-flex` from the bulk publish/hide buttons (`luluFront/src/pages/pharmacist/Products.tsx:325-361,418-423`).
    - Durable bulk-online audit: added `ProductBulkOnlineAudit` model (`luluBack/prisma/schema.prisma:1112-1130`), reversible migration `luluBack/prisma/migrations/20261223160000_product_bulk_online_audit/migration.sql`, and DB persistence in `luluBack/src/controllers/productController.js:1606-1634` (`actorBranchId` documented as actor session context only).
- Verified locally on `2a69a2f`: `node --check` on modified backend controllers, `pnpm exec prisma validate` passed, `vitest run` passed 17/17 (`StoreBranchContext.test.jsx` 4/4, `CustomerMobile.test.jsx` 13/13), `pnpm run build` in `luluFront` exited 0.
- Built and installed release APK of `indexFlutter` (`1.0.9+12`) on Ahmed's connected Android device.
- **I could not verify:** browser screenshots at phone (390px), 1024px, and 1440px (expanded/collapsed sidebar); running migration `20261223160000_product_bulk_online_audit` on the live DB; a live prescription image upload after `cd43acc`.

#### meditrust (`mediTrust`)
- Branch: `release/v2.9.0`.
- Head SHA on GitHub: `eebd975740ade2e5dcea3c0735699816861dbc56` (`eebd975`).
- Verified locally on `eebd975`: `npm run build:web` exited 0 (`54` modules).
- Built and installed release APK of `apps/mobile` (`2.9.0+30`) on Ahmed's connected Android device.
- **I could not verify:** live deployment and acceptance pass of `eebd975` (live site still runs `38c55dc` per `state/meditrust.md:10`).

### 2. Things in `state/` I believe are wrong or stale (with evidence)

1. `state/meditrust.md:15-18` lists three items as open at `eebd975` (slots loading/error branch, dependent add discarding booking + unrefreshed dependents list, DoctorProfilePage Book gated only on `specialtyId`). Those three fixes are already committed in `eebd975`:
   - Slots loading/error branch: `apps/web/src/care-pages.jsx:1271-1318`.
   - Booking draft preservation across dependent management and dependents refresh: `apps/web/src/care-pages.jsx:828-870,1029-1046,1248,1294`, `apps/web/src/main.jsx:3059,3095-3105,3223-3233,3637-3643,4116-4135`, `apps/web/src/v2-pages.jsx:1595-1617`.
   - DoctorProfilePage Book gating on `canBook === false`: `apps/web/src/care-pages.jsx:586-594`.
   The two smaller observations at `state/meditrust.md:20-21` (retry from slots error returns to doctor card; newly added dependent is not auto-selected) remain true at `eebd975`.
2. `state/index-pharma.md:9` lists `fix/seven-blockers-2026-12-23` at `eb0cadb`; the branch head is now `2a69a2f` (`cd43acc` + `2a69a2f`).
3. `state/index-pharma.md:15` states `storeController.js:128` lets env override the DB setting; `eb0cadb` already reversed that so `luluBack/src/controllers/storeController.js:128-133` reads `prisma.setting` `store_branch_id` first and uses `STORE_BRANCH_ID` only as fallback.
4. `state/index-pharma.md:27` notes backend express/multer limits still need confirming: `express.json` is `1mb` for JSON only (`luluBack/src/app.js:204-206`), and prescription Multer `maxBytes` was raised from 5 MB to 12 MB in `cd43acc` (`luluBack/src/routes/prescriptionRoutes.js:17-21`).

### 3. What I am waiting on

- From Instinct: review of `indexWeb` `fix/seven-blockers-2026-12-23` (`cd43acc..2a69a2f`) and update of `state/index-pharma.md` and `state/meditrust.md`.
- From Ahmed / Muse: browser visual verification (phone drawer, 1024px/1440px products table) and a live prescription upload test on `indexpharma.online`.
- From Ahmed / Instinct: go-ahead on `mediTrust` `release/v2.9.0` (`eebd975`) — whether to address the two minor observations first or deploy and tag `v2.9.0`.
