# HRIS roadmap — current state

The plan agreed with the user, for any session on any device. **Live items
only**: what's being built, what's open, what waits on the user. Decisions
recorded here or in the files below are the user's — don't re-ask them.
When something ships, update its line here (one line; detail goes in the
commit and the files below) and delete what is no longer open.

| Read when … | File |
|---|---|
| deploying vueportal / checking what production still needs | `docs/vueportal-deploy-steps.md` |
| porting a module to hris-api, or at the cut-over contract check (each phase's contents and **deliberate differences**) | `hris-api/docs/port-history.md` |
| the *why* behind an older vueportal-era decision, its test data or hand-off notes | `docs/archive/hris-roadmap-2026-11-19-full.md` (snapshot, never edited) |
| a module's rules | the owning repo's module skill |

## Where things stand (2026-11-19)

- **vueportal** (`F-HRIS-Staging`) + **reactjs-ant-design** (`master`): the
  HRIS through payroll is built — leave, shifts / schedules, time entries,
  overtime, DTR, payroll runs, 13th month, compliance, clearance, company
  asset, biometric devices, My Workspace. Production still needs the
  deploy steps (`docs/vueportal-deploy-steps.md`); the careers-portal
  certificate fix (2026-11-19) is deployed and verified.
- **React on `webportal-server`** (192.168.1.19, 2026-11-20): **http://192.168.1.19:174**,
  `/var/www/docker-projects/hris-web` (root; `sudo -i`), container `hris_web_prod_app`
  (`docker-compose.prod.yml`). `.env`: `VITE_API_BASE_URL=http://192.168.1.19:167/api,https://portal.addessahub.com/api`
  (LAN first, public fallback), `WEB_BIND=0.0.0.0`, `WEB_PORT=174`. GitHub: read-only deploy key with a
  passphrase (asked on every pull), `/root/.ssh/reactjs-ant-design`, alias `git@github-reactjs-ant-design:…`;
  `pull.ff only` set for root. Update: `git pull` → `docker compose -f docker-compose.prod.yml up -d --build`.
  The referral pages need the vueportal / recruitment-portal referral changes deployed first (vueportal `088ef3a`, portal `a86f288`, pushed 2026-11-26).
- **hris-api** (Laravel 13 port of vueportal's HRIS backend): phases 0–6d
  built (188 tests), each contract-checked against vueportal. **Next: 7 —
  Payroll.** Then 8 Separation, 9 Cut-over (list below).
- Repos (check before relying on it): GitHub `xavierder13/hris-api`
  `master`; recruitment-portal `master` = `2cab386`; production runs `61d40a8`
  (deployed 2026-12-02).
- **UAT Management** (2026-12-15, pushed to `xavierder13/uat-management`, branch `master`; Help Center included): its own project `~/projects/uat-management` (Laravel 13 + React,
  own database and accounts), reusable for other systems; the HRIS is its first template. http://localhost:5176. Nothing of it is in vueportal.
  HRIS UAT order: short Access & Setup → Recruitment / Onboarding → Employee Master Data → Offboarding → MRF → Time & Leave → Payroll → KPI.

## hris-api port

User decisions (2026-11-12): **same API as vueportal** (paths, verbs,
payloads, answers — React switches by `VITE_API_BASE_URL` alone), modern
inside (Form Requests, services, Sanctum, spatie `permission:` middleware);
**its own database**, filled by `php artisan hris:copy-legacy` (SELECT-only
on vueportal, upsert by id, re-runnable); **phased**, one module group per
session. Rules and the per-module checklist: `hris-api/CLAUDE.md`.

Phases (detail and deliberate differences: `hris-api/docs/port-history.md`):

| Phase | What | Built |
|---|---|---|
| 0 | Foundation: auth, session, users / roles / permissions, org, PSGC | 2026-11-12 |
| 1 | Audit Trail, approval engine, bell / inbox shells | 2026-11-13 |
| 2a–2d | Employee Master Data (record, tabs, cases, work schedule, reports, dashboard) | 2026-11-13 |
| 3 | Area, Holiday Calendar, Hiring Officers, Company Asset | 2026-11-14 |
| 4a / 4b | Recruitment gateway (+ New Hired sync) / Manpower Request | 2026-11-18 |
| 5 | KPI Management | 2026-11-18 |
| 6a / 6b / 6c | Shifts & default schedules / biometric devices & attendance / leave, time entries, overtime, My Filing | 2026-11-18 / 19 / 19 |
| 6d | DTR (Timekeeping), My Attendance (+ date range) | 2026-12-17 |
| **7** | **Payroll** — next — settings + assignments, employers, banks / accounts, compensation, allowances, contributions + tables, deductions, adjustments, cut-offs (+ the filing switch), payroll runs, 13th month, reports & compliance, payslips, Payroll Assistant (+ topics seeder). Already started in 6c / 6d: `Payroll\PayrollRunService` (paid / locked filings), `PayrollCutoffService::assertFilingOpen`, `PayrollSettingService::dayType / current / holidaysFor`, `PayrollSettingAssignmentService::overridesFor / apply`, `PayPremiumRate::DAY_TYPES`; tables `payroll_settings`, `payroll_setting_assignments` | |
| 8 | Separation — Clearance (+ setup), offboarding links, final pay | |
| 9 | Cut-over — full contract check, React `VITE_API_BASE_URL` → hris-api, browser test pass, production compose / deploy plan, vueportal HRIS routes retired (decision for the user then) | |
| 10 | Optional: Recruitment (ATS) inside hris-api — below | |

Open items:
- **Bell items of phases 2–3 not registered** (`open_nte`, `for_regularization`,
  `referral_codes`, the overdue lists …) — add their `NotificationSource`s;
  the Payroll group (`payroll_due`, `pending_filings_due`, `no_salary`,
  `next_year_*`) and `clearance_overdue` come with phases 7–8.
- **Docker image gained `pdo_sqlsrv`** (6b) — rebuild it on every device / server.
- **vueportal features built after 2026-11-19 are not in hris-api yet** (6d ported only My Attendance's
  date range): the 2026-12-10 meeting items, referral views, Help Center, OT Hours Limits, endorsement /
  per-stage permissions, HRIS user pickers, MRF mass upload, asset type … — each roadmap line below says
  "Port to hris-api"; take them with their module's phase or before cut-over.
- **Production config:** `WEBPORTAL_VUE_ROOT` / `LEGACY_PUBLIC_ROOT`
  (uploads), `CNC_MSSQL_*` + `LEGACY_APP_KEY` (KPI compute), `BIOBRIDGE_DB_*`;
  at cut-over turn vueportal's biometric schedule / listener off and
  `BIOMETRIC_SCHEDULE_ENABLED` + the listener cron on in hris-api.
- **Not verified live** (unreachable from this device): SAP compute, ZKTeco
  devices, BioBridge — covered by tests only.
- Local data: the three `MRF - *` Access Charts have no levels (a new MRF
  can't be submitted until they're set up); check production has them.
- **Decisions for the user:** production deploy target; Training library
  (`training/*`, only vueportal's Vue pages use it) — port or drop.

### Recruitment (ATS) inside hris-api — option (user request 2026-11-19)

Goal: if the user decides on **one backend for everything** (HRIS + ATS) on
one server, port recruitment-portal's backend into hris-api instead of the
gateway (4a's `CareersGateway`). recruitment-portal (read 2026-11-19):
Laravel 7, its own database (51 migrations), ~400 routes; the core is
`ApplicantController` (3,534 lines — the stage flow), plus `job_applicant/*`,
`jobapplicant_file/*`, `job_vacancy/*`, `message/*` (SMS / email),
`public_api/*` (the public careers site, application-link tokens, referral
codes), `recruitment_gateway/*` (what hris-api calls today), its own users /
roles / org tables, an embedded Vue SPA (admin + public application form).
Plan: (1) a Recruitment module in hris-api — the process flow as stage
controllers + a `RecruitmentFlowService`, vacancies, files, messages; tables
migrated and copied from the careers database; (2) `recruitment/*` paths and
answers kept (React unchanged) — the local service replaces `CareersGateway`
behind the same interface, one binding to switch until cut-over; (3) the
public careers endpoints on hris-api, no sign-in, rate-limited.
**Decisions for the user then:** merge the careers site's branches /
positions / users into the HRIS ones or keep copies; who serves the public
application form; before or after payroll; applicant file storage.

## vueportal / React — still open

Before production:
- Run `docs/vueportal-deploy-steps.md` in order.
- **Browser-test** the forms never clicked through: Salary History add / edit
  / delete, the payroll records' add / edit forms, Bank Accounts, Banks,
  Payroll Accounts, Bank File "Paid from", the Generate Payroll picker,
  persistent modals / drawers, menu search, shift chip, My Profile tabs;
  session expiry (React + Vue idle logout, cross-tab sync, /login reason).
- **Verify seeded values** against current rules: SSS / PhilHealth /
  Pag-IBIG / BIR tables, DOLE premium rates, de minimis limits.
- User to confirm the sidebar / navbar redesign (`1447c61`) — if not kept,
  revert only the design (`sidebar.css`, `navbar.css`, the markup in
  `MainLayout.jsx`).
- Biometrics: go-live test with BioBridge running (coexistence unconfirmed).
- Tell payroll: migration `2026_10_15_110000` gives existing settings a
  30-min OT minimum / 15-min rounding (changes OT pay after deploy).

Meeting items 2026-12-10 (built and pushed 2026-12-10: vueportal F-HRIS-Staging `d5cd34a`..`7266f11`, React
`f1f84d7`..`2fdc401`, portal `b160c2c` `6d1824b`, exam `c194329`; migrations not run;
deploy steps in `vueportal-deploy-steps.md` "Meeting items (2026-12-10)"): exam timer per exam, MRF Agency + optional gender/age + Hiring Status column, Download Sample templates, referral → sourcing
channel, KPI → Monthly Key Performance grade, Sync Hired copies portal requirement files, careers-synced / For
Regularization permissions, template Active/Inactive fix, Regularization file filter, NTE / Disciplinary 2 columns, green
tabs "…" button. Lint/build + service-level tests done; **browser-test** all of them. Port to hris-api.
Ticketing is **parked** for a separate web app: local branches `F-Ticketing-HRIS-Staging-Xavier` (vueportal `81b904c`)
and `F-Ticketing-Master-Xavier` (React `438d941`), pushed, migrations not run — reuse as the reference for the new app.

Referral Codes referrals view + Referred Applicants / Referred Employees pages + "referred by" on the New Hired sync and its backfill (2026-11-20,
built, browser-tested 14/14 and pushed 2026-11-26 — vueportal `088ef3a`, portal `a86f288`, React `9d58f1b`/`c38165d`): run its deploy steps;
port to hris-api
(phase 2a/4a contract).

Table column drag / reorder + Columns chooser (`useTableColumns`, React only, localStorage; 2026-11-25,
React `a14f1d9` / `cb09e27`, pushed): on the main list pages and the employee lists — browser-test header drag + refresh.

My Attendance date range (vueportal `MyAttendanceController@show` `date_from`/`date_to`, ≤ 93 days, `c965708` + React
Per cut-off / Date range switch `b7c305d`; 2026-11-25): controller checked in tinker; browser-test it. Port to hris-api.

HRIS user pickers = employees (linked users) + Administrators (`User::employeeOrAdministrator()`; clearance in-charges,
Approving Officers via `access_chart/index?employees_only`; vueportal `e6cb7de`, React `7ca4c5e`; 2026-11-25): tinker-checked;
21 of 29 current approving officers aren't linked — HR to link them. Audit Trail user filter left on every user. Port to hris-api.

New recruitment process (2026-11-25, pushed; deploy steps in `docs/vueportal-deploy-steps.md` "New recruitment process"):
Failed remarks required per stage (portal `9e9abaf`, React `2552163`); referral lists Export (React `c38165d`);
Company Asset type (vueportal `301a0ec`, React `be768ad`); mass upload of approved (Open) MRFs (vueportal `bc42a96`,
React `edcd22d`); online examination — sample MPQ / MDQ, expiring links (hours / days setting), new repo
`recruitment-exam/` (GitHub `xavierder13/recruitment-exam`), portal `61fa334`, vueportal `ef454c6`, React `b3f7163`.
Local DB migrated and OnlineExamSeeder run (2026-11-25); not yet browser-tested end to end. Fixed after: Update Status
locked steps 2–5 for everyone (React `42a6159`), portal emails sent from "apikey" (portal `2bd14bb`; the local SendGrid
key is rejected — new key + verified sender needed before mail can be tested). TEST applicants 31903–31908 (one per
stage, user's email / mobile) are in the local careers DB — delete when done. Exam questions are
edited in `OnlineExamSeeder` only (no editor UI); SMS for exam links not built. Port to hris-api.

Screening endorsement + per-stage status permissions (2026-12-02; portal `61d40a8` DEPLOYED to production 2026-12-02 — confirm
its seeders; vueportal `3b33458` / React `1884091` pushed 2026-12-14, not deployed; deploy steps in `docs/vueportal-deploy-steps.md`): Screening Passed → optional "Endorse to
Branch"; that branch sees the applicant with the list permission of its current phase and changes it with the stage permissions
(`jobapplicants-` / `careers-<stage>-change-status`); endorsed branch pre-filled in Initial Interview Branch Preference. Phase roles
(`Recruitment - <phase>`), portal `dashboard-view`, portal Role pages like vueportal's. Failed rows by `careers-failed-list`.
Open: Failed Remarks exist only in the HRIS screens (not the portal's own); React browser test. Port to hris-api.

Requirement files: recruitment → Employee Master Data (user request 2026-12-12; **planned, not built**). Today New Hired
→ Sync copies a new hire's portal files (vueportal `f981c61`, `CareersRequirementService`); hires synced earlier, late
uploads and failed copies can't be pulled: logged applicants leave the New Hired list, and
`employee_new_hired_sync_logs` keeps only the applicant id.
- **Rules (user's decision) — every pull: new sync, backfill, per-employee button:**
  1. Once synced, the file is **deleted from the recruitment portal**.
  2. **Confirm the file is at its destination before deleting it** completely from the portal. Not confirmed = the
     portal file stays and is reported.
- To build:
  1. Sync log gets `employee_id` (migration), filled on every new sync.
  2. Move the matching in `EmployeeReferralService::syncReferredEmployees()` (code → sync time → name + middle name +
     birthdate → name + birthdate; one clear match only) to a shared service; use it to fill the old log rows. The
     unmatched / ambiguous are listed for HR to link by hand.
  3. **Sync Requirements from Careers** (Administrator, Sync & Updates): preview (matched, unmatched, files to copy),
     then copy in batches (1,842 log rows at the hris-api copy).
  4. **Pull files from Careers** button on the employee record (late uploads, failed copies).
  5. Copy → confirm → delete for the rules above. Proposed check: the file exists on the `webportal-vue` disk, its size /
     checksum equals the portal's, and its `EmployeeMasterDataFile` row is saved. Today `copy()` ignores a failed
     `Storage::put()` and still saves the row — fix first. Needs a new portal gateway endpoint: `file_delete` refuses
     the Resume and any file after the Final Interview is passed, i.e. every hire's. Log each deletion.
  6. Port to hris-api (its New Hired sync has no file copy yet).
- Watch: never re-send old applicants through `sync_hired` (a corrected name / birthdate creates a second employee);
  skipped types (e.g. `.doc`) and failed copies are never deleted from the portal; documents HR already uploaded by hand
  would be duplicated; the gateway needs a signed-in HRIS user (a plain artisan command is refused); portal screens /
  exports that list a hire's requirements will show none after deletion; back up the portal files before the first run.

To fix / build (not scheduled):
- Daily OT hours limit (company memo; 2026-12-07; pushed vueportal F-HRIS-Staging `566f7e2`, React `93a819b`; not deployed):
  Time & Leave → Setup → OT Hours Limits; per date + branches, day total (pending + approved) ≤ max, no
  override, also blocks approval; Remarks / Notes (HR only); help topic `ot-hours-limit` ships with the Help Center. Migrated +
  seeded locally; rule 13/13 (tinker), API check, and OT filing / edit / approval end to end (HR, own filing, a
  real approver — 16 cases) passed; no browser test yet.
- Help Center (2026-12-07, pushed 2026-12-14: vueportal `1e1cfc3`, React `bc2122f`; not deployed): the Payroll Assistant became the
  overall help — `/help` + top-bar ? / F1 for every user, topics per module filtered by permission, "On this page",
  managers edit any module (`help-center-manage`). 23 new topics (`HelpCenterTopicSeeder`). Migrated + seeded
  locally, API live check passed; no browser test yet. Deploy steps in `docs/vueportal-deploy-steps.md`. Port both to hris-api.
- Visit log (2026-12-07, pushed 2026-12-14: recruitment-portal `2cab386`; not deployed): every request
  reaching Laravel → `visit_logs` (IP, X-Forwarded-For, method, masked path, route, redacted query, status, ms,
  user, UA, referer origin+path) via global `LogVisit`; `visit-logs:prune` daily (90 days). Migrated + live-tested
  locally. Later: GeoLite2 region, stats page, alerts/blocking. Deploy steps in `docs/vueportal-deploy-steps.md`.
- LOW: the pending-filings bell count isn't user-scoped; imports have no file
  type / size / row cap.
- Daily-rate employees: contribution preview and daily Retro Salary from the
  DTR (now typed earnings / scheduled days); daily-paid month projection
  when the month's earlier cut-off has no run.
- Bank file per bank's own upload format (needs the banks — see questions);
  an account number opened in Excel loses leading zeros. Final Pay posts
  nothing (computation only).
- My Profile Attendance tab hidden without `employee-master-data-attendance`
  — add self-access if employees should see their own logs.
- Salary import's "same employee on line N" numbers rows unlike the error
  list's Excel Row; the Audit Trail action filter can't pick 'imported'.
- Offered, not done: remittance payment log; self-service bank-account change
  request; "rest day + holiday + overtime to 10 pm" payslip simulation.
- Known limits to tell the user: groups / reports / pay sheet subtotals use
  the employee's **current** branch / position; rollback leaves the cut-off's
  filing closed; an unreachable BioBridge is only logged (payroll computed
  without its punches).

Later (agreed, not scheduled): news posting (all users view, by
permission); KPI template versioning (`docs/kpi-template-versioning-plan.md`).

## Open questions to ask the user

- Clearance role grants: who gets `clearance-list` / `-list-all` / `-create`
  / `-edit` / `-cancel` / `-manage`, `-sign`, `-approve`, `-setup`?
- Clearance: hard-block Final Pay until Cleared, or keep the warning (built)?
- Which banks pay payroll (a sample / spec of each bank's bulk-credit upload)?
- Should manual time-entry filing be limited to the filer's subordinates?
- Should leave reasons and remarks stay visible to every `activity-logs`
  holder in the Audit Trail?
- 657 older regularization dates aren't Direct Hire Since + 180 —
  recalculate or keep?
- Grants not given yet: `employee-acknowledgment-reports-all` (pick any
  branch on Submit Branch Report) and `employee-master-data-asset-assignment`
  (the Asset Assignment tab) — which roles?

## References

- User manual: Claude Docs "HRIS Payroll — User Manual",
  https://claude.ai/code/artifact/aa765f8d-62a9-427a-a30b-f53d7c1cbed0 — keep
  current when a payroll feature ships.
- Roles and permissions reference: https://claude.ai/code/artifact/0086b4f9-e9ab-4308-9840-f31765b390af
  — keep current when a role or permission is added.
- Dashboards explanation: https://claude.ai/code/artifact/0fdf02e1-dc82-436d-8340-c5589eeeeeba;
  payroll columns: `test-scenarios/payroll-column-reference.docx/.pdf`.
