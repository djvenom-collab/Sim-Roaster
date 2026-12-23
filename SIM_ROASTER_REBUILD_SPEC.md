# Sim-Roaster Technical Handover and Rebuild Specification

> **Status:** Reverse-engineered from the checked-in source on 2026-12-23. This document describes implemented or partially implemented behavior only; it does not claim that an unimplemented UI or migration phase is production-complete.
>
> **No application code was modified during this analysis.**

## 1. Executive summary

### 1.1 Application purpose

Sim-Roaster (display name “SIM Roster / Operations Control”) is a single Next.js web application for planning, staffing, and reporting simulator operations. It is designed for:

- Sim pilots/SPs and staff who need to view their own leave, currency, assignments, training, and notifications.
- Supervisors and SOOs/STOs who manage day-to-day assignments, leave, training, and imports.
- Team leads who confirm/cancel runs and need reports, projections, and audit history.
- Administrators who manage users, permissions, reference data, backups, storage health, risks, and evidence.

The application solves the coordination problems of a two-program (RADAR and TOWER) simulator operation:

- scheduling exercises at simulators and time slots;
- identifying required named seats;
- matching staff against operational validation, currency, qualifications, availability, leave, training, and other commitments;
- producing monthly, weekly, daily, annual, management, and staff-level views;
- tracking OJT progress, currency/validity, attendance, leave, and non-simulator tasks;
- sending in-app operational notifications;
- preserving a complete snapshot and a tamper-evident server audit trail;
- exporting reporting datasets and managing recovery from backups;
- recording and reviewing operational risks.

The current branding and data are a demo/prototype even though security, persistence, audit, backup, and migration infrastructure is substantial. Confirmed seed data is generated from `lib/sample-data.ts`, and a number of screens explicitly describe themselves as prototype/demo surfaces.

### 1.2 Major architecture

- Framework: Next.js 16 App Router, React 19, client-side store, server route handlers.
- Authentication: Better Auth with PostgreSQL/Neon and optional Microsoft Entra ID social login.
- Primary live operational store: one private Vercel Blob JSON snapshot.
- Supporting live database: PostgreSQL for Better Auth accounts/sessions and append-only audit/risk records.
- Client persistence: the snapshot is autosaved 800 ms after store changes; writes use `If-Match` revisions.
- Authorization: role hierarchy plus a runtime permission matrix reconciled against the persisted snapshot.
- Reporting: client-side calculations and CSV-style browser exports.
- External email: Resend if configured; otherwise notifications are simulated/kept in-app.
- Test isolation: Autonoma endpoint seeds per-run private Blob snapshots and real test Better Auth accounts.

Primary implementation:

- Store and mutations: `lib/store.tsx`
- Data types: `lib/types.ts`
- Snapshot shape/migrations: `lib/persisted-state.ts`
- Permission model: `lib/permissions.ts`
- Assignment rules: `lib/assignment-eval.ts`
- Blob repository: `lib/repository/state-repository.ts`
- PostgreSQL auth schema: `lib/db/schema.ts`
- Audit: `lib/audit/log.ts`, `lib/audit/query.ts`, `lib/audit/diff.ts`
- Navigation: `components/app-sidebar.tsx`

---

## 2. Confirmed application features

### 2.1 Shared shell and cross-cutting controls

**Confirmed**

- Server-authenticated layout; unauthenticated users redirect to `/login`.
- Left navigation by product area, with links hidden by permissions.
- Top bar:
  - RADAR / TOWER / ALL program scope.
  - Live five-year year-range slicer.
  - Notification bell.
  - Light/dark theme toggle.
  - Signed-in account identity and role badge.
  - Sign-out action.
- Direct URL access is guarded by page permissions.
- Program scope is stored in browser localStorage.
- Year range is stored in browser localStorage and clamped to the live retention window.
- Data is loaded from `/api/state`; mutations autosave to the same snapshot.

Source:

- `app/(authenticated)/layout.tsx`
- `components/app-sidebar.tsx`
- `components/top-bar.tsx`
- `components/page-access-guard.tsx`
- `lib/store.tsx`
- `lib/program.ts`
- `lib/retention.ts`

### 2.2 Authentication

**Confirmed**

- Email/password login and sign-out.
- Optional Microsoft Entra ID OAuth/social login.
- Open sign-up is available only in demo seed mode.
- Demo password length is 5 characters; normal password minimum is 12 characters.
- Session lifetime: 24 hours of inactivity, refreshed hourly.
- Rate limits on sign-in, sign-up, social login, and password changes.
- Login/logout/password/session-revoke events are audited.
- Demo accounts:
  - SP
  - SUP
  - SOO
  - STO
  - TL
  - Admin

Source:

- `lib/auth.ts`
- `app/api/auth/[...all]/route.ts`
- `app/api/seed-users/route.ts`
- `components/login-form.tsx`
- `lib/db/schema.ts`

**Assumption/incomplete:** Password reset/change UI may rely on Better Auth APIs but no dedicated application password-management page is visible. Microsoft OAuth is only active if credentials are supplied.

### 2.3 Operations Dashboard

Route: `/`

**Confirmed**

- Day navigator; default is real today.
- Day-scoped counts for:
  - runs,
  - incomplete plans,
  - approved/non-rejected leave,
  - validity alerts.
- Today's/focused-day runs with exercise, simulator, slot, fill count, and status.
- Exercise/run status summary.
- Free staff panel for the selected day. A staff member is free only if they are active, unassigned on that day, not on leave/training/other task.
- Conflict detection for staff assigned while on leave or training or with expired currency (unless manual override).
- Upcoming leave.
- Upcoming training.
- Validity alerts.
- Search from the dashboard.
- Link into daily run planning.
- Weekly push dialog.

Source:

- `app/(authenticated)/page.tsx`
- `components/dashboard-search.tsx`
- `components/assign-free-staff-popover.tsx`
- `components/weekly-push-dialog.tsx`

### 2.4 Monthly calendar

Route: `/monthly`

**Confirmed**

- Month grid from Monday to Sunday.
- Filter bar for staff, position, simulator, and exercise where supported.
- Day dots/details for runs, training, leave, public holidays.
- Status styling for confirmed/completed, tentative/postponed, cancelled.
- Monthly totals for runs, run days, training, leave days, and holidays.
- Clicking a day opens `/daily?date=YYYY-MM-DD`.
- Navigation clamped to the active year range.

Source:

- `app/(authenticated)/monthly/page.tsx`
- `lib/use-calendar-data.ts`
- `components/filter-bar.tsx`

### 2.5 Weekly calendar

Route: `/weekly`

**Confirmed**

- Monday-to-Friday-style navigation with seven day cells.
- Filter bar.
- Runs, staff initials, fill counts, training, leave, and holiday indicators.
- Clicking a run or day jumps to the daily/seating page.
- Week navigation is clamped to the active year range.
- Weekly push action is available.

Source:

- `app/(authenticated)/weekly/page.tsx`

The sidebar does not expose this route as a primary menu item, but it exists and is reachable by URL.

### 2.6 Daily run planner

Route: `/daily`

**Confirmed**

- Day/date navigator and URL deep-link support.
- Run list sorted by slot time.
- Create, edit, and delete a run.
- Run fields:
  - date,
  - slot time,
  - simulator,
  - exercise,
  - status,
  - notes,
  - required positions,
  - required staff count.
- Confirm, postpone/completion/cancel status transitions.
- Cancellation dialog with reason.
- Confirm/cancel permissions are separate from general edit permission.
- Daily view shows freed staff after cancellations and lets a user assign downtime/reassignment to another task.
- Run notifications.

Source:

- `app/(authenticated)/daily/page.tsx`
- `components/run-editor-dialog.tsx`
- `components/cancel-run-dialog.tsx`
- `components/notify-run-dialog.tsx`

### 2.7 Seating plan / availability

Route: `/seating`

**Confirmed**

- Day-scoped active runs, excluding cancelled runs.
- Each run shows exercise, simulator, status, filled/required seats.
- Named assignment popover for every required position.
- Live block/warning evaluation:
  - operational validation,
  - expired/expiring currency,
  - leave,
  - training,
  - other task,
  - duplicate position in the same run,
  - required/preferred/excluded qualifications,
  - exercise-level qualifications.
- Flexible support-seat support:
  - link a flexible seat to a primary position,
  - completed-run currency credit is given to the linked primary,
  - training-mode flexible seats waive validation and record no currency.
- Manual override/reason handling.
- Single-run and day/week/all-schedule fill operations.
- Clear positions operation.
- Dirty-notification indicator if a run changed after its last notification.

Source:

- `app/(authenticated)/seating/page.tsx`
- `components/staff-assign-popover.tsx`
- `components/fill-positions-dialog.tsx`
- `lib/assignment-eval.ts`
- `lib/store.tsx`

### 2.8 Exercise and course catalogue

Route: `/exercises`

**Confirmed**

- Exercise tree by program, course/validation category, simulator bucket, and course.
- Exercise search.
- Exercise CRUD.
- Exercise fields:
  - code,
  - name,
  - program,
  - description,
  - duration,
  - simulator,
  - required staff,
  - validation flag,
  - required named positions,
  - active state.
- Position reference CRUD.
- Position fields:
  - code,
  - name,
  - description,
  - validity days,
  - program,
  - group,
  - category,
  - simulator unit,
  - airport,
  - active,
  - sort order.
- Course CRUD.
- Course fields:
  - code,
  - name,
  - program,
  - kind (`exercise` or `training`),
  - exercises,
  - date range,
  - required people,
  - notes,
  - active/cancelled.
- Courses can be assigned to operational/non-operational SIM buckets.
- Qualification rules can be edited for exercises.

Source:

- `app/(authenticated)/exercises/page.tsx`
- `components/exercise-tree.tsx`
- `components/exercise-editor-dialog.tsx`
- `components/course-editor-dialog.tsx`
- `components/position-editor-dialog.tsx`

### 2.9 Yearly course Gantt

Route: `/gantt`

**Confirmed**

- Program/year-sliced course timeline.
- Add/edit course dialog.
- Course kind and inactivity filters.
- Exercise-course bars across each year it overlaps.
- Per-course required people, cancellation marks, and training dashed styling.
- Cancelled run days appear against matching course exercise IDs.

Source:

- `app/(authenticated)/gantt/page.tsx`
- `components/course-gantt.tsx`
- `lib/store.tsx`

### 2.10 Training sessions and OJT

Route: `/training`

**Confirmed**

- Training session CRUD.
- Session fields:
  - title,
  - type,
  - date,
  - slot,
  - instructor,
  - simulator,
  - duration,
  - positions,
  - linked run,
  - notes,
  - status,
  - attendees,
  - attachments.
- Day view and view-all mode.
- Type categories include Initial, Continuation, Refresher, Assessment, Conversion, Simulator Familiarisation, Instructor, Continuation Training, and Other fallback.
- Attendance toggle for enrolled staff.
- Private file upload/download/delete for training/custom messages.
- OJTI daily training log CRUD:
  - date,
  - RADAR/TOWER,
  - pool/group,
  - positions,
  - OJTI,
  - trainee,
  - hours,
  - rating,
  - strengths,
  - areas to improve,
  - feedback.
- Initial validation cap of 40 OJT hours per pool.
- Trainee progress and OJTI instructor rollups.
- Average rating, trainee count, position count, last date, and hours by program/pool.

Source:

- `app/(authenticated)/training/page.tsx`
- `components/training-log.tsx`
- `components/training-attachments.tsx`
- `components/ojti-metrics.tsx`
- `lib/training-groups.ts`
- `lib/training-log-analytics.ts`

### 2.11 Validity/currency

Route `/validity`

**Confirmed**

- Team view for SUP and above; SP only sees their linked staff record.
- Each staff/operational-position currency row.
- Statuses:
  - valid,
  - expiring,
  - expired,
  - never.
- Expiry = latest actual completed run date + position validityDays.
- Expiring window: 14 days inclusive.
- Group by person or sort by soonest expiry.
- Filters for person, position, status.
- No manual static update: the store derives lastDateSat from completed runs.

Source:

- `app/(authenticated)/validity/page.tsx`
- `lib/dates.ts`
- `lib/store.tsx`

### 2.12 Staff profiles

Route `/staff`

**Confirmed**

- Program-scoped searchable staff directory.
- Staff detail view.
- Profile fields include initials, name, rank, email, phone, home positions, programs, active state, joined date, notes.
- Staff CRUD where permitted.
- Staff qualifications assignment.
- Qualifications and restrictions.
- Year-to-date and detail activity:
  - exercises sat,
  - simulator hours,
  - attended training,
  - leave days,
  - other duty days.
- Run history.
- Training history.
- OJT progress.
- Other tasks.
- Leave.
- Validity.

Source:

- `app/(authenticated)/staff/page.tsx`
- `components/staff-editor-dialog.tsx`
- `components/staff-ojt-progress.tsx`
- `components/charts/person-activity-chart.tsx`

### 2.13 Leave

Route `/leave`

**Confirmed**

- Leave types: Annual, Sick, Training, Course, Compassionate, Other.
- Add/edit/delete leave.
- Approval states: pending, approved, rejected.
- Full-day flag.
- SPs view only own leave; SUP+ may view all.
- SUP and SOO/STO can manage but approval requires approve_leave, currently defaulted to TL/Admin.
- Admin can edit/delete records.
- Approving leave in the store immediately:
  - vacates that staff member from all affected non-cancelled runs,
  - attempts to backfill with an available, qualified, current replacement,
  - leaves seats open if no replacement is found.
- Deleting leave does not explicitly re-open/reassign old assignments and is not described as a compensation operation.
- Rejected leave is excluded from availability and analytics.

Source:

- `app/(authenticated)/leave/page.tsx`
- `lib/store.tsx`

### 2.14 Other tasks

Route `/other-tasks`

**Confirmed**

- CRUD for non-simulator commitments.
- Fields:
  - title,
  - description/area,
  - staff assignments,
  - start/end date,
  - optional start/end time,
  - duration,
  - classroom,
  - program.
- Staff assigned to a task are unavailable on every date in the inclusive span.
- Tasks block assignment evaluation and auto-fill.
- Delete removes the commitment.

Source:

- `app/(authenticated)/other-tasks/page.tsx`
- `lib/store.tsx`

### 2.15 Notifications

Recipient route: `/notifications`

**Confirmed**

- In-app inbox for the notification recipient linked to an account via `staffId`.
- All/unread/important filters.
- Search.
- Bulk select/delete.
- Open marks notification read once.
- Recipients may flag and soft-delete their own notifications.
- Soft-deleted messages remain in the server/snapshot and admin notification viewer.
- In-app inbox is the implemented delivery mechanism. Email/SMS fields remain for compatibility.

Source:

- `app/(authenticated)/notifications/page.tsx`
- `components/my-notifications/inbox-item.tsx`
- `components/notification-detail-dialog.tsx`
- `lib/store.tsx`
- `lib/use-notify.ts`

Admin/Team Leader notification viewer: `/admin/notifications`

**Confirmed**

- Select a staff member and view received booking/digest messages.
- View read/opened status.
- Preview sent message details.
- TL/Admin capability.

Source:

- `app/(authenticated)/admin/notifications/page.tsx`

### 2.16 Send custom messages

Route `/messages`

**Confirmed**

- Search/select staff recipients.
- Select-all/clear.
- Subject and free-text body.
- Attach private files.
- Records one in-app notification per recipient.
- Email/SMS delivery is not the implementation of in-app delivery; `/api/notify` is a separate optional email provider endpoint.

Source:

- `app/(authenticated)/messages/page.tsx`
- `components/training-attachments.tsx`
- `lib/use-notify.ts`

### 2.17 SIM hours utilization

Route `/sim-hours`

**Confirmed**

- One line chart per simulator per selected program.
- Chart range is full year or YTD.
- Delivered hours are exercise duration for confirmed/completed runs.
- Status breakdown includes confirmed, completed, tentative, postponed, cancelled.
- Status table and chart.

Source:

- `app/(authenticated)/sim-hours/page.tsx`
- `components/charts/sim-hours-chart.tsx`
- `components/charts/sim-hours-status-chart.tsx`
- `components/charts/sim-hours-status-table.tsx`
- `lib/analytics.ts`

### 2.18 Management overview

Route `/management`

**Confirmed**

- Independent program and retained-year range controls.
- Year or month granularity.
- Metrics:
  - delivered sim hours,
  - delivered runs,
  - total runs,
  - cancellations,
  - cancel rate,
  - fill rate,
  - training count,
  - leave days,
  - distinct staffed people.
- Lifetime totals.
- Year comparison cards.
- Trend and utilization charts.

Source:

- `app/(authenticated)/management/page.tsx`
- `lib/management-analytics.ts`
- `components/management/*`

### 2.19 Forecasts/projections

Route `/projections`

**Confirmed**

- Twelve-month linear regression for:
  - simulator hours,
  - delivered runs,
  - leave days,
  - training sessions.
- 95% prediction interval.
- R² goodness-of-fit.
- Requires at least three monthly history points to show results.
- Monthly series is zero-filled across first-to-last month.

Source:

- `app/(authenticated)/projections/page.tsx`
- `lib/forecast.ts`
- `components/projection-chart.tsx`

### 2.20 Reports and Power BI exports

Route `/reports`

**Confirmed**

- Preview normalized dimension and fact tables.
- Dimensions:
  - staff,
  - positions,
  - simulators,
  - exercises,
  - qualifications.
- Facts:
  - runs,
  - assignments,
  - leave,
  - training attendance,
  - validity,
  - exercise status history.
- Per-table CSV download.
- “Excel” button uses the same CSV export in the current implementation.
- “Export full dataset” only emits a success toast in the current source; it is **not** confirmed to download all tables.
- The `/api/powerbi/*` endpoint structure is UI documentation/future design only; no such routes are implemented.

Source:

- `app/(authenticated)/reports/page.tsx`

### 2.21 Excel import

Route `/import`

**Confirmed**

- UI-only 3-stage import simulation:
  1. upload/select sample file,
  2. map five hard-coded columns,
  3. preview five hard-coded sample rows.
- Detection categories and accept/reject decisions.
- Save writes an import-history record only.
- **It does not parse an uploaded workbook, upload a file, or create/update schedule rows.**

Source:

- `app/(authenticated)/import/page.tsx`

### 2.22 DIM/reference settings

Route `/settings`

**Confirmed Admin**

- Positions.
- Simulators.
- Slot times.
- Public holidays.
- Qualifications.
- Assignment codes.
- OJTI training pools/groups.
- Read-only for non-Admin roles.

Source:

- `app/(authenticated)/settings/page.tsx`
- the corresponding editor dialogs
- `lib/store.tsx`

### 2.23 User and permission administration

Route `/admin`

**Confirmed**

- Add/edit/delete app users.
- Change roles.
- Editable role-permission matrix.
- Admin always retains all permissions.
- Reset matrix to shipped defaults.
- Server audit log UI and CSV export.
- Verify server audit chain.
- Data archive tab.
- Storage assessment tab for Admin.
- Risk register tab for Admin.
- Client-side audit log remains visible as a legacy/browser log.

Source:

- `app/(authenticated)/admin/page.tsx`
- `components/server-audit-log.tsx`
- `components/archive-panel.tsx`
- `components/storage-assessment-panel.tsx`
- `components/risk/risk-register-panel.tsx`

### 2.24 Archive

**Confirmed**

- Data older than the rolling five-year live window is not shown in normal scoped views.
- Admin archive lists archived years and record counts.
- Admin can download a JSON bundle containing archived runs, assignments, leave, training, attendance, and other tasks.

Source:

- `lib/store.tsx`
- `lib/retention.ts`
- `components/archive-panel.tsx`

### 2.25 System logs

Route `/logs`

**Confirmed read-only UI**

Five tabs:

- fault log,
- browser audit log,
- operator log,
- firewall/security log,
- administrator log.

The arrays are primarily seeded snapshot data. The UI is not a confirmed editing surface for creating these operational logs.

Source:

- `app/(authenticated)/logs/page.tsx`
- `lib/types.ts`

### 2.26 Backup and restore

Route `/backup`

**Confirmed**

- List private Blob backups.
- Create manually named snapshot backups.
- Restore/roll back/roll out a backup over live state.
- Delete backup blobs.
- Backup includes the entire persisted snapshot.
- Restore is audited and rejects audit-unavailable operations.
- Scheduled backup runs daily at 02:00 UTC.

Source:

- `app/(authenticated)/backup/page.tsx`
- `app/api/backup/route.ts`
- `app/api/backup/restore/route.ts`
- `app/api/backup/delete/route.ts`
- `app/api/cron/backup/route.ts`
- `vercel.json`

### 2.27 Search

Route `/search?q=...&type=...`

**Confirmed**

- Program-scoped text search across:
  - staff,
  - exercises,
  - courses,
  - training sessions.
- Result type tabs.
- Links to staff/exercise/training/courses via deep links.

Source:

- `app/(authenticated)/search/page.tsx`
- `lib/use-deep-link.ts`

### 2.28 Risk register

The Admin page contains an ISO 31000-style risk register backed by PostgreSQL.

**Confirmed**

- List, filter, search, heat-map, create, baseline import, export JSON, and detail editing.
- Risk fields include category, title, description, cause, consequence, assets, observed/potential basis, evidence, inherent likelihood/impact, controls, residual likelihood/impact, owner, treatment strategy, plan/treatments, target date, status, acceptance, review date, closure data.
- Scores are likelihood × impact.
- Bands:
  - 1–4 low,
  - 5–9 medium,
  - 10–14 high,
  - 15–25 critical.
- Risk updates use optimistic `version` concurrency.
- Closed risks cannot be modified.
- Accepted risks require acceptance data.
- Closed risks require closure reason and closed timestamp.
- Risk reviews are append-only.
- Risk deletion is prohibited.

Source:

- `components/risk/*`
- `lib/risk/model.ts`
- `lib/risk/apply.ts`
- `lib/risk/repository.ts`
- `app/api/risks/route.ts`
- `app/api/risks/[id]/route.ts`
- `db/migrations/0003_risk_register.up.sql`

---

## 3. Roles and permissions

### 3.1 Roles

Confirmed role hierarchy:

| Role | Level | Intended description |
|---|---:|---|
| SP | 1 | Sim pilot |
| SUP | 2 | Supervisor |
| SOO | 3 | Simulator Operational Officer |
| STO | 4 | Simulator Training Officer |
| TL | 5 | Team lead |
| Admin | 6 | Administrator |

SOO and STO share the Supervisor tier for server authorization, despite being display levels 3/4 in the UI matrix.

Source: `lib/types.ts`, `lib/permissions.ts`, `lib/security/authz.ts`.

### 3.2 Default permission baseline

**SP:** view operational pages and export reports.

**SUP/SOO/STO:** SP view pages, plus import, messages, edit runs/assignments, fill positions, manage other tasks, notify staff, push notifications, manage leave, import, export.

**TL:** view pages, notification viewer, messages, projections, import, management, edit/confirm/cancel/override/fill, manage tasks/leave/training, notify/push, view read status, approve leave, import/export, audit, logs.

**Admin:** every permission.

All permissions are runtime-editable except that Admin is immutable and always all permissions. Brand-new permissions are default-granted according to shipped defaults in old snapshots.

Source: `lib/permissions.ts`, `lib/store.tsx`, `app/api/state/route.ts`.

---

## 4. Backend automations and algorithms

### 4.1 Snapshot loading and migrations

Trigger: authenticated StoreProvider mount.

Inputs: `/api/state` response, persisted snapshot, seed arrays.

Process:

1. GET snapshot.
2. Store revision/ETag.
3. If the snapshot has `__autonoma`, apply it verbatim for test isolation; transaction slices absent become empty, reference slices absent keep seed defaults.
4. Otherwise apply slices present in the snapshot.
5. Dedupe exercises by case-insensitive name and remap courses/runs/rules.
6. Append missing spare flexible positions.
7. Reconcile permission matrix.
8. Backfill history or reseed by snapshot version.
9. Rename legacy training “Group” labels to “Pool”.
10. Enable autosave only after hydration succeeds.

Outputs: complete in-memory store and a safe saving state.

Error handling: read failure disables saving for that session.

Source: `lib/store.tsx` around the hydration effect; `lib/persisted-state.ts`.

### 4.2 Snapshot autosave

Trigger: 800 ms after any persisted slice changes.

Inputs: complete snapshot plus If-Match revision.

Process:

- latest-only save queue coalesces superseded edits.
- PUT `/api/state`.
- protect two slices (`permissionMatrix`, `users`) from lower-role mutation.
- server compares JSON with the current snapshot.
- server rejects stale revisions with 409/428.
- unchanged snapshot returns existing revision without writing.
- server diff is converted into audit events.
- state save is committed inside/with audit evidence.

Outputs: ETag/revision or save-conflict alert.

Errors: save paused and alert shown; user must reload.

Source: `lib/store.tsx`, `lib/latest-save-queue.ts`, `app/api/state/route.ts`, `lib/audit/diff.ts`.

### 4.3 Currency/validity derivation

Trigger: store recalculates on runAssignments or runs changes.

Inputs: completed runs, run date, staff ID, position ID, position validity days.

Rules:

- Flexible training seats produce no credit.
- A flexible non-training seat can credit:
  - its own position,
  - its linked primary position.
- Only runs completed on or before real today count.
- The latest completed run date per staff/position is used.
- Expiry = lastDateSat + validityDays.
- Expired if days remaining < 0.
- Expiring if 0–14 days remain.
- Valid otherwise.
- Never if no last date.

Source: `lib/store.tsx`, `lib/dates.ts`.

### 4.4 Manual assignment validation

Trigger: StaffAssignPopover/auto-fill.

Inputs: staff, seat position, exercise, run date, leave, training, other tasks, qualifications, validity, operational positions.

Hard blocks:

- staff not operational/validated for the position;
- already seated elsewhere in the same run;
- leave on date;
- training on date;
- other task on date;
- excluded qualification;
- missing required position qualification;
- missing required exercise qualification.

Warnings:

- expired or expiring currency;
- temporary restriction.

Manual override may bypass hard blocks but must record reason and a manualOverride flag.

Source: `lib/assignment-eval.ts`, `components/staff-assign-popover.tsx`.

### 4.5 Fill Positions auto-assignment

Trigger: fill dialog.

Scopes: one run, entire day, seven days, entire schedule.

Candidate eligibility:

- active;
- validated for the position;
- not already assigned elsewhere in this run;
- no expired/never currency;
- not on leave/training/other task;
- no excluded/missing qualification.

Priority:

1. expiring currency in ascending days remaining;
2. avoid staff already on another position that day;
3. keep staff on the same position within a day;
4. avoid repeating yesterday’s position;
5. least times on position;
6. lowest existing day workload;
7. currency score;
8. stable staff ID.

For a full-schedule rebuild, all seats are cleared first. Cancelled runs are never cleared/filled.

Source: `lib/store.tsx` `fillPositions`, `clearPositions`, `scoreCandidate`; `components/fill-positions-dialog.tsx`.

### 4.6 Leave reconciliation

Trigger: add/update leave with approved status.

Process:

- find affected non-cancelled runs whose date is inside inclusive leave span;
- remove the staff member from every such seat;
- for each vacated seat, find active replacement with the position in homePositions and available under candidate rules;
- sort replacements by currency score;
- leave seat open if no replacement.

Source: `lib/store.tsx` `reconcileLeaveAssignments`.

### 4.7 Exercise/course/run relationships

Rules confirmed:

- exercise names are deduplicated case-insensitively across old/new snapshots;
- course exercises reference exercise IDs;
- run exercise selection is filtered to exercises matching the chosen simulator program;
- creating a run creates a RunAssignment row for each required position, initially empty;
- editing a run refreshes required positions from the selected exercise;
- deleting a run deletes its assignment rows;
- deleting an exercise does not retroactively alter existing runs, as explicitly documented by the UI.

Source: `lib/store.tsx`, `components/run-editor-dialog.tsx`, `lib/persisted-state.ts`.

### 4.8 OJT progress

Trigger: training log add/update/delete.

Rules:

- 40 standard hours per trainee per pool.
- completed at 40 or more hours.
- over-cap is true over 40.
- remaining is max(0, 40 - hours).
- percentage is clamped to 0–1.
- average rating excludes unrated entries.
- OJTI rollups split by group and trainee.

Source: `lib/training-log-analytics.ts`.

### 4.9 Analytics

- Delivered run statuses: confirmed/completed.
- SIM hours = exercise duration in minutes / 60.
- Leave analytics split one leave day per person/day and split multi-month spans across month boundaries.
- Rejected leave excluded.
- Staff with both programs count in both for appropriate charts.
- YTD is January to current month in current year, all 12 for past year, none for future year.
- Management fill rate = filled assignment rows / total assignment rows.
- Staff rostered = distinct staff on assignments.
- Cancel rate = cancelled runs / all runs.
- Management uses 5-year live window plus independent local year slicer.

Source: `lib/analytics.ts`, `lib/management-analytics.ts`, `lib/forecast.ts`.

### 4.10 Notification automation

Assignment notification: per staff/position/run.

Daily digest: staff’s seat, training, and other tasks for one date.

Weekly digest: Monday–Friday inclusive, seating, training/attendance/instruction, overlapping tasks, currency snapshot.

All notifications default to in-app delivery. Optional `/api/notify` email can send through Resend; if no key is configured it returns simulated success.

Notification changes:

- assignment/leave/training/save marks schedule keys dirty;
- push clears notified dirties;
- read status is set once;
- soft delete sets deletedAt.

Source: `lib/use-notify.ts`, `lib/notify.ts`, `lib/notification-actions.ts`, `app/api/notify/route.ts`.

### 4.11 Scheduled backup

Trigger: Vercel cron daily at 02:00 UTC.

Inputs: live `sim-roster/state.json`, Bearer `CRON_SECRET`.

Process:

- read live Blob snapshot,
- JSON parse validation,
- calculate SHA-256,
- create immutable private Blob backup,
- read it back,
- verify hash,
- write manifest,
- record audit.

Outputs: success/verification_failed/failed JSON.

Source: `app/api/cron/backup/route.ts`, `vercel.json`, `lib/continuity/backup-manifest.ts`.

### 4.12 Manual backup/restore/delete

- Manual backup requires `page_backup`, validates label, reads live state, creates private immutable backup, writes manifest, records audit.
- Restore requires `page_backup`, validates backup JSON shape, overwrites live state inside audit transaction, invalidates permission cache.
- Delete requires `page_backup`, deletes blob inside audit wrapper.

Source: `app/api/backup/*.`

### 4.13 Server audit

Trigger: auth hooks and snapshot mutation, backup/risk/export operations.

Rules:

- append-only PostgreSQL rows,
- `SHA-256(prevHash || canonical payload)` chain,
- advisory lock serializes concurrent inserts,
- state writes fail closed if audit is unavailable,
- login/logout telemetry is fail-open for non-critical flows,
- verification recomputes chain.

Source: `lib/audit/log.ts`, `lib/audit/query.ts`, `db/migrations/0002_audit_trail.up.sql`.

### 4.14 Health check

Trigger: `GET /api/health`.

Checks: PostgreSQL, audit table, Blob, Better Auth secret, Resend, backup age/RPO.

Public response is only aggregate status/time. Detailed response is Admin-only.

Source: `lib/continuity/health.ts`, `app/api/health/route.ts`.

### 4.15 Retention/archive

Trigger: every store view derivation and current date.

Rules:

- live window = current year and prior four years.
- older data is excluded by normal views;
- older archived years remain in snapshot and are downloadable by Admin;
- currency derivation retains full run history.

Source: `lib/retention.ts`, `lib/store.tsx`.

### 4.16 Autonoma test isolation

Trigger: signed `POST /api/autonoma`.

Rules:

- HMAC/HMAC-like SDK handling,
- per-test-run private snapshot,
- real Better Auth test users,
- auth cookie plus `autonoma_run` cookie,
- one run snapshot blob write after seeding,
- whole snapshot deletion before teardown,
- endpoint dark in production unless preview or explicit opt-in.

Source: `app/api/autonoma/route.ts`, `lib/autonoma/run-store.ts`, `lib/autonoma/factories.ts`, `lib/autonoma/auth.ts`.

---

## 5. Database architecture

### 5.1 Live operational persistence

The live application state is a JSON snapshot, not the checked-in `ops` relational tables. The snapshot is stored at private Blob pathname `sim-roster/state.json`.

Snapshot keys:

- `version`
- `staff`
- `positions`
- `simulators`
- `exercises`
- `courses`
- `courseSimClass`
- `exerciseQualRules`
- `qualifications`
- `assignments`
- `staffQualifications`
- `users`
- `slotTimes`
- `publicHolidays`
- `trainingGroups`
- `permissionMatrix`
- `runs`
- `runAssignments`
- `leaveRecords`
- `otherTasks`
- `trainingSessions`
- `trainingAttendance`
- `trainingLogs`
- `staffValidity`
- `auditLogs`
- `importHistory`
- `notifications`
- `notifyDirty`
- `faultLogs`
- `operatorLogs`
- `firewallLogs`
- `adminLogs`

Source: `lib/persisted-state.ts`, `lib/store.tsx`.

Lifecycle:

- load once at provider mount,
- mutate React state,
- debounce 800 ms,
- write whole snapshot,
- protected `If-Match`,
- restore snapshot over live Blob,
- manually/scheduled backup copies.

### 5.2 Better Auth PostgreSQL tables

`public.user`

- `id` text PK
- `name`
- `email` unique
- `emailVerified`
- `image`
- `appRole`
- `createdAt`
- `updatedAt`

`public.session`

- `id`
- `expiresAt`
- `token` unique
- `createdAt`
- `updatedAt`
- `ipAddress`
- `userAgent`
- `userId` FK → user, cascade delete

`public.account`

- `id`
- `accountId`
- `providerId`
- `issuer`
- `userId` FK → user, cascade
- OAuth/access/refresh/id tokens and expiry
- scope/password
- timestamps

`public.verification`

- identifier
- value
- expiry
- timestamps

Source: `lib/db/schema.ts`.

### 5.3 Operational migration schema (`ops`)

This schema exists in checked-in migrations and migration scripts, but is not the confirmed live source of operational UI data.

Reference and configuration tables:

- `ops.simulator`
- `ops.position`
- `ops.qualification`
- `ops.assignment_code`
- `ops.slot_time`
- `ops.public_holiday`

Staff and access:

- `ops.staff`
- `ops.staff_program`
- `ops.staff_home_position`
- `ops.staff_qualification`
- `ops.staff_validity`
- `ops.app_user`
- `ops.role_permission`

Exercises/courses/rules:

- `ops.exercise`
- `ops.exercise_required_position`
- `ops.exercise_qual_rule`
- `ops.exercise_qual_rule_item`
- `ops.course`
- `ops.course_exercise`

Runs/seating:

- `ops.run`
- `ops.run_required_position`
- `ops.run_assignment`
- `ops.run_status_history`

Leave/tasks:

- `ops.leave_record`
- `ops.other_task`
- `ops.other_task_staff`

Training:

- `ops.training_group`
- `ops.training_group_position`
- `ops.training_session`
- `ops.training_session_position`
- `ops.training_attendance`
- `ops.training_log`
- `ops.training_log_position`
- `ops.attachment`
- `ops.notification`
- `ops.notify_dirty`

Evidence/logs:

- `ops.audit_event`
- `ops.admin_log`
- `ops.fault_log`
- `ops.operator_log`
- `ops.firewall_log`
- `ops.import_history`
- `ops.migration_run`
- `ops.migration_quarantine`

Common row conventions:

- text IDs
- created/updated timestamps
- createdBy/updatedBy
- `row_version`
- optimistic update trigger

Source: `db/migrations/0001_ops_schema.up.sql`.

### 5.4 Audit schema

`audit.event`

- identity and sequence,
- timestamp,
- actor user ID/email/role,
- action/entity,
- previous/new values,
- reason/correlation/result/failure,
- source/IP/user agent,
- previous hash,
- chain hash,
- recorded timestamp.

Rules:

- no UPDATE/DELETE/TRUNCATE,
- sequence/advisory lock chain,
- SELECT export/query/verify.

Source: `db/migrations/0002_audit_trail.up.sql`.

### 5.5 Risk schema

`risk.risk`

- ID, category, title, description, cause, consequence, assets, basis, evidence,
- inherent likelihood/impact/score,
- controls/effectiveness,
- residual likelihood/impact/score,
- owner,
- treatment strategy/plan/treatment owner,
- target date,
- status/acceptance/review,
- closure fields,
- version/timestamps/actors.

`risk.review`

- append-only review history,
- outcome, notes, residual values, next review date.

Source: `db/migrations/0003_risk_register.up.sql`.

### 5.6 Data lifecycle

Create: React mutations write React state, then the complete snapshot.

Update: React mutation plus snapshot diff plus optional PostgreSQL audit/risk transaction.

Read: Blob snapshot for operational entities; PostgreSQL for auth/audit/risk.

Archive: older years remain snapshot but normal views exclude them.

Delete:

- staff delete clears assignments and validity,
- leave delete removes leave record,
- training delete removes session and attendance,
- course/exercise delete generally removes catalogue entities,
- notifications use soft delete,
- run delete removes assignments,
- backup delete permanently deletes Blob.

Data lifecycle nuance: audit is append-only and backup restore is a full snapshot replacement.

---

## 6. API documentation

All routes are Next.js route handlers under `app/api`.

### 6.1 Authentication

**`/api/auth/*`**

- Methods: Better Auth GET/POST handlers.
- Purpose: sign-in, sign-out, sign-up, password/session/social OAuth operations.
- Dependencies: PostgreSQL, Better Auth secret, optional Entra client credentials.
- Source: `lib/auth.ts`, `app/api/auth/[...all]/route.ts`.

### 6.2 Demo users

**POST or GET `/api/seed-users`**

- Creates/updates six demo Better Auth accounts.
- Disabled in production unless demo seed is enabled.
- Same-origin and per-IP rate limited.
- Response: `{ ok, results }`.
- Source: `app/api/seed-users/route.ts`.

### 6.3 Operational snapshot

**GET `/api/state`**

- Requires session/rate limit.
- Returns `{ state, revision }`, or `{ state:null, revision:null, error:"read_failed" }`.
- If the `autonoma_run` cookie exists, reads the isolated run Blob snapshot.
- Source: `app/api/state/route.ts`.

**PUT `/api/state`**

- Requires session/rate limit.
- Body: complete snapshot JSON.
- Header: `If-Match` once snapshot exists.
- 400 invalid/empty JSON.
- 413 too large.
- 428 revision required.
- 409 concurrency conflict.
- 503 audit unavailable.
- 200 `{ ok:true, revision }`.
- Protects user/permission slices against unauthorized lower-role changes.

### 6.4 Email notifications

**POST `/api/notify`**

- Requires `notify_staff` or `push_notifications`.
- Body:
  - `to`
  - `name?`
  - `subject`
  - `body`
- Returns:
  - 400 invalid
  - 429 rate limited
  - 502 provider error
  - 500 send failure
  - `{ simulated:true }` without provider key
  - `{ id }` from Resend.
- Source: `app/api/notify/route.ts`.

### 6.5 Training attachments

**POST `/api/training-attachments/upload`**

- Requires notify/push/training manage permission.
- Multipart form field `file`.
- Max 4.5 MB.
- Blocks executable/script-like extensions.
- Stores private Blob under `training/`.
- Returns name/pathname/url/contentType/size.

**GET `/api/training-attachments/file?pathname=...&download=1`**

- Requires authenticated session.
- Supports ETag/304.
- Inline-safe types include PDF and selected image/text types.
- Other types download as attachments.

**DELETE `/api/training-attachments/delete`**

- Body `{ url }`.
- Requires notify/push/training manage permission.
- Deletes only recognized training-prefixed Blob URL.

Source: `app/api/training-attachments/*`.

### 6.6 Audit

**GET `/api/audit`**

- Requires audit read admin guard.
- Pagination/facet/filter parameters:
  - `facets=1`,
  - `page`,
  - `pageSize`,
  - `from`,
  - `to`,
  - `actor`,
  - `action`,
  - `entityType`,
  - `entityId`,
  - `result`,
  - `correlationId`,
  - `q`.

**GET `/api/audit/export`**

- CSV stream, max 100,000 rows.
- Records export event itself.
- Formula-neutralized cells.

**GET `/api/audit/verify`**

- Recomputes tamper-evident chain.

Source: `app/api/audit/*`, `lib/audit/*`.

### 6.7 Backup

**GET `/api/backup`**

- Requires `page_backup`.
- Lists private backup metadata.

**POST `/api/backup`**

- Requires `page_backup`.
- Body `{ label? }`.
- Creates private full-state backup.

**POST `/api/backup/restore`**

- Requires `page_backup`.
- Body `{ id }`.
- Validates and overwrites live snapshot.

**DELETE `/api/backup/delete`**

- Requires `page_backup`.
- Body `{ id }`.
- Permanently deletes backup.

**GET `/api/cron/backup`**

- Protected by bearer `CRON_SECRET`.
- Creates and verifies scheduled backup.

Source: `app/api/backup/*`, `app/api/cron/backup/route.ts`.

### 6.8 Health

**GET `/api/health`**

- Public aggregate status/time.
- `?detail=1` requires Admin.

Source: `app/api/health/route.ts`.

### 6.9 Storage assessment

**GET `/api/admin/storage-assessment`**

- Admin only.
- Refuses test-run requests.
- Reads up to 16 MB snapshot.
- Returns aggregate slice counts/bytes and issue codes.

Source: `app/api/admin/storage-assessment/route.ts`, `lib/storage-assessment.ts`.

### 6.10 Risk register

**GET `/api/risks`**

- Requires risk read guard.
- Returns all risks.

**POST `/api/risks`**

- Requires risk write guard and rate limit.
- `op=create` with risk data.
- `op=import_baseline`.
- Returns created/import count.

**GET `/api/risks/{id}`**

- Returns risk plus reviews.

**PATCH `/api/risks/{id}`**

- Operations:
  - update,
  - assign_owners,
  - record_controls,
  - record_treatment,
  - update_residual,
  - record_review,
  - accept,
  - close.
- Requires matching `version`.
- Rejects closed risks and concurrency conflicts.

Source: `app/api/risks/*`, `lib/risk/*`.

### 6.11 Autonoma

**POST `/api/autonoma`**

- SDK HMAC/signed test-data endpoint.
- Operations are defined by SDK model actions/factories: up/down likely.
- Dark in production except preview/explicit opt-in.

Source: `app/api/autonoma/route.ts`.

### 6.12 Unimplemented documented endpoints

The Reports UI documents `/api/powerbi/{table}` but no such route handlers exist.

Source: `app/(authenticated)/reports/page.tsx`.

---

## 7. External integrations

### 7.1 PostgreSQL / Neon

- `DATABASE_URL`.
- Used by Better Auth, Drizzle, audit, health, and risk.
- TLS legacy `sslmode` values are rewritten to `verify-full` unless `uselibpqcompat=true`.

Source: `lib/db/index.ts`, `lib/db/connection-string.ts`, `lib/auth.ts`.

### 7.2 Vercel Blob

- private snapshot storage,
- private backups,
- private training attachments,
- per-run test snapshots.

Source: `lib/repository/state-repository.ts`, `lib/continuity/backup-manifest.ts`, `app/api/training-attachments/*`.

### 7.3 Better Auth

- email/password,
- optional Microsoft OAuth,
- secure cookie/session behavior,
- auth audit hooks.

Source: `lib/auth.ts`.

### 7.4 Microsoft Entra ID

- Optional social provider.
- `common` tenant by default.
- Implicit signup disabled unless explicitly opened.
- Configuration names are documented in source and environment inventory but values must not be copied.

Source: `lib/auth.ts`, `lib/security/env.ts`.

### 7.5 Resend

- Optional real email send.
- In-app notifications remain operational without it.
- Sender email defaults in code to a Resend onboarding sender if no custom from address is configured.

Source: `app/api/notify/route.ts`.

### 7.6 Vercel Cron

- scheduled `/api/cron/backup`,
- daily at 02:00 UTC,
- requires cron secret bearer.

Source: `vercel.json`, `app/api/cron/backup/route.ts`.

### 7.7 Autonoma

- test scenario endpoint,
- HMAC shared/signing secrets,
- per-run test account/snapshot isolation.

Source: `app/api/autonoma/route.ts`, `lib/autonoma/*`.

---

## 8. Business rules and calculations

### 8.1 Availability

A person is unavailable if:

- inactive;
- on approved or pending leave (the store excludes only rejected leave);
- attending a training session;
- assigned to an overlapping other task;
- already seated elsewhere in a run;
- not validated for a position;
- expired/never current for auto-fill;
- holds excluded qualifications;
- missing required qualification.

### 8.2 Currency

- `expiry = last completed run date + position validityDays`.
- `expiring` includes exactly 0–14 remaining days.
- expired is less than zero.
- currency never fabricates a last-sat date: it is derived from actual completed runs.

### 8.3 Run status

Statuses: tentative, confirmed, cancelled, postponed, completed.

- only confirmed/completed count as used/delivered in utilization;
- cancelled is excluded from seating/availability fills;
- cancel operation records reason/user/time;
- completing a run refreshes currency.

### 8.4 Leave

- end date cannot precede start date.
- approved leave causes vacancy/backfill;
- leave is rejected if on the leave record? The application prevents end-before-start in the UI.
- pending requests have to be approved.
- SP cannot manage/approve all; SUP manages; TL/Admin approve by default.

### 8.5 Staffing priority

The auto-fill priority order is not a contract from an external specification but the confirmed implementation:

- expiring first,
- same position all day,
- next-day position rotation,
- least repeated position,
- overall workload,
- most-expired currency first,
- stable ID.

### 8.6 5-year retention

- current year plus previous four.
- oldest live year is seed start minus? The archive seed includes one older year.
- admin-only archive download.

### 8.7 OJT

- initial validation cap 40 hours.
- at least 40 means complete.
- over 40 is extension zone.

### 8.8 Risk

- inherent score = likelihood × impact.
- residual score = residual likelihood × residual impact.
- critical ≥15, high ≥10, medium ≥5, low under 5.
- accepted requires acceptance payload.
- closed requires reason/timestamp.
- closed no modification.

### 8.9 Notification working week

- weekly Monday to Friday (`weekStart + 4 days`).
- cancelled seats omitted.
- includes staff attendance or instructor role.
- currency sorted expiring first.

### 8.10 Data snapshot concurrency

- a snapshot without `If-Match` cannot overwrite an existing snapshot;
- stale write is 409;
- protected slices cannot be escalated by lower role;
- same-content write no-op.

---

## 9. Rebuild specification

A rebuilding team should implement the following in order.

### 9.1 Foundation

1. Implement App Router or equivalent authenticated shell.
2. Implement six roles and permission matrix.
3. Implement server session validation and route protection independent of UI hiding.
4. Implement normalized relational database or a documented snapshot/relational hybrid.
5. Preserve all entity fields and relationships in sections 4 and 5.
6. Implement program and year scope as first-class query/view scopes.
7. Implement audit logging for every mutation.
8. Implement private file/object storage and backup/restore.

### 9.2 Core scheduling

Implement:

- staff/profiles/positions/simulators/exercises/courses;
- named run seats;
- run status lifecycle;
- completed-run currency derivation;
- leave/training/other task availability;
- assignment validation;
- manual override;
- flexible seats/links/training mode;
- fill/clear algorithms;
- leave backfill.

### 9.3 User workflows

Reproduce every route in section 2. Ensure:

- deep links,
- program/year filters,
- permission-gated actions,
- direct URL guards,
- staff self-view restrictions,
- responsive table/card layouts,
- in-app notifications,
- read/flag/delete behavior,
- audit status details.

### 9.4 Integrations

Implement or deliberately replace:

- PostgreSQL auth,
- Resend email fallback,
- Microsoft Entra OAuth,
- Vercel/compatible Blob,
- cron backup,
- test-run isolation,
- HMAC test endpoint.

### 9.5 Recommended implementation changes

These are recommendations because the original has prototype or data-architecture limitations, not confirmed behavior:

- Replace the whole-snapshot autosave with per-entity transactions where scale requires it.
- Add server-side validation for every mutation, not just `/api/state` and selected APIs.
- Implement real workbook parsing and schedule reconciliation on import.
- Implement Power BI direct endpoint export or define that “future” feature as out of scope.
- Add explicit database representation for snapshot-only operational entities to remove JSON Blob as the system of record.
- Add audit for all mutations and log edits beyond current snapshot diffs.
- Implement full notification provider/SMS abstractions.
- Add test coverage for timezone/day arithmetic and leap year/year clipping.
- Add optimistic locking to all relational writes, not only state/risk.

---

## 10. Acceptance tests

### 10.1 Authentication and authorization

1. An unauthenticated direct request to `/daily` redirects to `/login`.
2. Signing in as SP hides `/admin`, `/settings`, `/gantt`, `/management`, `/backup`, and most editing actions unless the runtime matrix grants them.
3. Direct navigation to a forbidden route shows “Access restricted.”
4. Admin retains every permission after any matrix edit/reset.
5. SUP cannot change the protected `users` or `permissionMatrix` slice through `/api/state`.
6. `/api/state` with stale If-Match returns 409.
7. A login/logout/password action is visible in server audit records.

### 10.2 Program/year scoping

8. In RADAR scope, TOWER staff/runs/courses/trainings are excluded.
9. ALL scope shows both.
10. Staff on both programs remains visible in both.
11. Year slicer clamps monthly/weekly/daily navigation to live range.
12. Normal reports exclude archived years.
13. Admin archive exposes exactly the old seeded archived year and downloadable counts.

### 10.3 Scheduling

14. Create a run with an exercise and required positions; verify assignment rows are created empty.
15. Edit run exercise; verify required positions refresh.
16. Delete run; verify assignment rows are deleted.
17. Confirming a run then completed status updates currency to the run date.
18. Cancelling a run marks status, reason, actor, timestamp and excludes seat fill.
19. Deleting an exercise leaves an existing run intact.
20. Dedupe exercise names on load and remap course/run/rule references.

### 10.4 Assignment validation

21. Staff not holding a position is blocked.
22. Staff on approved leave is blocked.
23. Staff in training is blocked.
24. Staff on another task is blocked.
25. Staff in a second position in the same run is blocked.
26. Missing required qualification blocks.
27. Excluded qualification blocks.
28. Missing exercise qualification blocks.
29. Expiring currency is warning only.
30. Expired currency is warning only for manual assignment but auto-fill rejects it.
31. Manual override records reason and override flag.

### 10.5 Flexible seats

32. Link flexible seat to primary; completed run credits primary currency.
33. Unlink flexible seat; primary currency is no longer credited.
34. Training flexible seat waives validation and does not create currency.
35. Unvalidated staff can occupy training flexible seat.

### 10.6 Fill/clear

36. Fill one run fills eligible seats.
37. Fill day covers only that date.
38. Fill week covers seven inclusive dates.
39. Full-schedule rebuild clears cancelled seats untouched and replans others.
40. Currency-expiring staff are selected ahead of valid staff.
41. Staff do not repeat positions on consecutive days.
42. Staff stay on one position throughout a day where possible.
43. No eligible candidate leaves seat empty and increments skipped.
44. Clear positions empties seats except cancelled runs.

### 10.7 Leave

45. End-before-start is rejected.
46. Approving leave vacates assignments in the inclusive span.
47. Backfill selects qualified/available replacement.
48. No replacement leaves seat empty.
49. Rejected leave does not count in availability/analytics.

### 10.8 Currency

50. No completed run means “never.”
51. Run at D today + position validity 60 gives expiry D+60.
52. 14 days remaining gives expiring.
53. 15 days remaining gives valid.
54. Negative remaining gives expired.
55. Flexible support linked to a primary updates primary expiry.

### 10.9 OJT

56. 39.5 hours gives in_training and 0.9875 percentage.
57. 40 hours gives complete.
58. 45 hours gives over-cap true and remaining zero.
59. Average rating excludes unrated entries.
60. OJTI rollup totals delivered hours/trainees/groups.

### 10.10 Notifications

61. Assignment notification appears in recipient’s inbox.
62. Unlinked account still has in-app notification record; it has no active account.
63. Opening notification sets readAt once.
64. Flag/delete acts only for the matching recipient.
65. Soft delete remains visible in admin viewer.
66. Weekly digest spans Monday–Friday and excludes cancelled runs.
67. Change to a run sets dirty marker and push clears/replaces it.
68. `/api/notify` without key returns simulated success.
69. `/api/notify` with invalid email/subject/body returns 400.

### 10.11 Training attachments

70. Allowed PDF/image/text file under 4.5 MB uploads.
71. Blocked script/executable content returns 415.
72. Private file GET requires session.
73. Inline-safe PDF displays; executable/script/download-only returns attachment.
74. Delete removes training-prefixed blob and audit record.

### 10.12 Analytics and reports

75. SIM-hours chart only counts confirmed/completed.
76. Cancelled scheduled hours appear by status in breakdown, not delivered chart.
77. Leave spanning month boundaries is counted in each month.
78. Rejected leave excluded.
79. Projection with 3 months produces; below 3 displays no result.
80. Projection interval values are floored at zero.
81. CSV export includes only scoped/year-filtered facts.
82. Import UI save writes import history only and does not alter schedule.

### 10.13 Backups and restore

83. Manual backup captures every snapshot slice.
84. Invalid backup label cannot create.
85. Restore requires valid JSON object.
86. Restore overwrites live state and server audit state.
87. Delete backup does not alter live state.
88. Scheduled cron rejects missing/incorrect bearer.
89. Scheduled backup verifies a read-back SHA-256 match.

### 10.14 Audit

90. Snapshot writes produce per-row create/update/delete audit events.
91. Bulk changes above threshold become a bulk summary event.
92. Audit export requires audit permission and records export event.
93. Chain verification succeeds immediately after one create.
94. Any DB update/delete/truncate on `audit.event` is rejected.

### 10.15 Risk

95. Create risk allocates unique R-### ID.
96. Inherent score and bands calculate correctly.
97. Patch with stale version returns 409.
98. Accepted risk requires acceptance.
99. Closed risk cannot be patched.
100. Closed risk requires reason/timestamp.
101. Risk review is append-only.

### 10.16 Health/storage

102. Public health hides dependency detail.
103. Admin detail shows dependency statuses.
104. Storage assessment rejects test-run cookie.
105. Storage assessment caps snapshot at 16 MB.
106. Broken orphan references are reported as issue codes, not record values.

### 10.17 Test isolation

107. Concurrent Autonoma runs receive separate snapshots.
108. A run auth cookie cannot see another run’s snapshot.
109. `beforeDown` deletes only its run snapshot.
110. Endpoint is dark in production unless explicitly enabled.

---

## 11. Known limitations and incomplete areas

These are confirmed from source:

1. The live operational store is a whole JSON Blob snapshot, not the PostgreSQL `ops` schema.
2. The `ops` schema and migration scripts are a cutover target/rehearsal, not current UI storage.
3. Excel import is hard-coded/demo; no real workbook parsing or schedule commit.
4. Power BI direct endpoint UI is mock/future; `/api/powerbi/*` is not implemented.
5. Daily/weekly notification sends deliver in-app; `/api/notify` real email is optional.
6. “Full dataset export” and “Export cleaned CSV” are incomplete success/mock actions unless their implementation behind the button is absent.
7. Fault/operator/firewall/admin log UIs do not confirm CRUD APIs/editing.
8. The system logs are seeded snapshot records and may not be live operational feeds.
9. The app has no confirmed row-level database transaction for Blob operational mutations.
10. Snapshot saves are all-or-nothing; stale browser tabs alert/reload.
11. Demo seed uses predictable data and weak demo password only when explicitly enabled/development mode.
12. The notification route is not used for in-app delivery; in-app uses store state directly.
13. The migration schema has known storage-assessment blockers for `in_app` channel/older fields, explicitly documented as legacy importer limitations.
14. `course.cancelled` and per-run cancellation are separate mechanisms.
15. The seed snapshot migration system mutates snapshots at version bumps and may overwrite user schedule slices on version changes.
16. A role preview in TopBar may not be the real server role; server routes use Better Auth `appRole`.

---

## 12. Source map

Key entry points:

- Store: `lib/store.tsx`
- Types: `lib/types.ts`
- Permissions: `lib/permissions.ts`
- Assignment rules: `lib/assignment-eval.ts`
- Snapshot migrations: `lib/persisted-state.ts`
- Seed data: `lib/sample-data.ts`
- API state: `app/api/state/route.ts`
- Auth: `lib/auth.ts`
- Blob repository: `lib/repository/state-repository.ts`
- Audit: `lib/audit/log.ts`, `lib/audit/query.ts`, `lib/audit/diff.ts`
- Risk: `lib/risk/*`
- Navigation: `components/app-sidebar.tsx`
- Layout: `app/(authenticated)/layout.tsx`
- Database migration: `db/migrations/*.up.sql`

