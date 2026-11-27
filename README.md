# BALIY SYSTEMS PRIVATE LIMITED — Employee & Operations CRM

**Build:** Consolidated development package · **Version:** 11 (priority/design-reference release) · **Date:** 21 November 2026

Internal company CRM only. The public company website remains separate; its enquiry form can submit to `/public/tickets`. This is not a public customer portal.

## 20 modules included in the consolidated build

1. Role-based Dashboard
2. Employee Management
3. Recruitment & Onboarding
4. Team & Department Management (HR-approved add/remove change requests)
5. Product Management
6. Project Management (project owner, PM, team, dates, members, milestones)
7. Task Management (own tasks, manager-assigned tasks, team lead scoping, progress, blockers, history)
8. Attendance & Break Management (email OTP for check-in/out; break start/end; 15-minute daily allowance with excess calculation)
9. Leave Management (casual, sick, paid, unpaid, permission with start/end time and duration; approvals; balances; leave calendar)
10. Payroll (salary records, LOP input, draft/approval workflow, employee-restricted visibility)
11. Finance (income/expense, invoice/vendor fields, approval and summary)
12. Customers & Leads (lead assignment, stage, follow-up, activity history)
13. Support Tickets (public enquiry intake, auto ticket ID, assignment, status, messages, response/resolution timestamps)
14. Announcements (Director/Admin publish, in-app delivery, read tracking)
15. Document Centre (private file storage metadata, owner/company visibility, restricted sensitive categories)
16. Calendar & Events (separate admin/HR schedule calendar)
17. Notification Centre (in-app alerts, read/unread)
18. Reports & Analytics (headcount, projects, overdue tasks, leave, tickets, finance totals for authorized roles)
19. Settings & Permissions (company settings, role permission matrix)
20. Audit Logs (login, employee, project/task, finance, leave, settings and other recorded actions)

## Roles

- Director — company-wide visibility and approvals.
- Admin — CRM administration and operational access; finance is not automatically granted.
- HR — employees, recruitment, teams, attendance, leave and payroll records.
- Project Manager — assigned project delivery, milestones and task allocation.
- Team Lead — own-team task assignment and project coordination.
- Employee — own profile, attendance, leave, tasks, project memberships, announcements and own documents.
- Support — support tickets and customer enquiry workflow.
- `finance` is an additional permission role accepted by finance endpoints for finance staff; it does not replace the seven blueprint roles.

Backend API permissions are enforced independently of frontend navigation. Project membership and team membership are relational tables. Employee capacity has no hard-coded 20-account ceiling. Employee accounts must use individual company email identities; shared mailboxes are not shared employee logins.

## Local setup (Windows PowerShell)

1. Install Docker Desktop.
2. This handoff ZIP includes placeholder `.env` files so Compose will not fail on missing files. Before startup, edit root `.env` and `backend/.env`: set a unique PostgreSQL password, a unique 32+ character `SECRET_KEY`, a unique 16+ character `INITIAL_ADMIN_PASSWORD`, and actual Purelymail SMTP password. Never commit `.env`.
3. Run `docker compose up --build`. This starts PostgreSQL, Redis, FastAPI, Celery worker and Next.js. To start only infrastructure, use `docker compose up -d db redis`.
4. Backend (only needed for the separate/manual run):
   ```powershell
   cd backend
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   alembic upgrade head
   python -m app.seed
   uvicorn app.main:app --reload --port 8000
   ```
5. Frontend (new terminal, only needed for the separate/manual run):
   ```powershell
   cd frontend
   copy .env.local.example .env.local
   npm install
   npm run dev
   ```
6. Open `http://localhost:3005`; API docs at `http://localhost:8005/docs`. Host ports are configurable in the root `.env` file (defaults: 3005, 8005, 5437, 6384).

## Purelymail configuration

`SMTP_HOST=smtp.purelymail.com`, `SMTP_PORT=465`, `SMTP_USERNAME=crmnotification@baliysys.com`, `SMTP_FROM=crmnotification@baliysys.com`, `SMTP_USE_TLS=false`, `SMTP_USE_SSL=true`. Configure `SUPPORT_FROM=support@baliysys.com` only if the mailbox/alias is authorized by Purelymail. Add the actual mailbox password only to `backend/.env`. OTP is 6 digits, expires after 5 minutes, is stored as a password hash, is single-use and has attempt/resend limits. Development OTP fallback prints only in development when SMTP is not configured; production must have SMTP configured.

## Important workflows

- **Project → team → members → tasks:** Director/Admin/Project Manager/Team Lead creates a project; PM/Team Lead assigns relevant people; relational project membership controls employee project visibility. Team Lead task assignments are restricted to members of their own team. Project Manager can assign across teams.
- **Own task vs assigned task:** employee can create a personal task assigned to self, and separately receive PM/Team Lead tasks. Employees can update their own task status/progress/blocker. Completion timestamp is generated server-side and the assigner receives an in-app notification. Task history is retained.
- **Attendance:** employee requests email OTP separately for check-in and check-out. Break start/end are recorded; the configured daily allowance is 15 minutes and excess is calculated after allowance. HR can review attendance records.
- **Leave:** employee sees own leave only; HR/Admin/Director sees company leave and can approve/reject. Calendar endpoint: `/leave-calendar`.
- **Finance/payroll:** salary and finance routes are restricted. Payroll LOP is an input day count and the package computes a simple illustrative net amount; statutory tax/EPF/ESI/gratuity rules and company payroll policy are not inferred. Review with a qualified payroll/accounting professional before use.
- **Website enquiries:** website should post to `/public/tickets`; public endpoint must be protected with production reverse-proxy rate limiting, bot/spam controls, validation and attachment policy. Ticket data is internal.

## API route index

- Auth: `/auth/login`, `/auth/me`, `/auth/change-password`, `/auth/forgot-password`, `/auth/reset-password`, `/auth/logout`
- Employee/recruitment/team: `/employees`, `/recruitment/openings`, `/recruitment/candidates`, `/departments`, `/teams`, `/teams/change-requests`
- Delivery: `/products`, `/projects`, `/tasks`, `/tasks/{id}/history`
- HR: `/attendance`, `/attendance/{id}/correct`, `/attendance/otp`, `/attendance/verify`, `/attendance/break/start`, `/attendance/break/end`, `/leaves`, `/leave-calendar`, `/leave-balances`
- Operations: `/payroll`, `/finance`, `/customers`, `/leads`, `/tickets`, `/public/tickets`
- Communications: `/announcements`, `/documents`, `/calendar/events`, `/notifications`, `/notifications/email-history`
- Governance: `/reports/overview`, `/reports/attendance`, `/settings/permissions`, `/settings/company`, `/audit-logs`

## Validation status and known production gates

This package is a broad integrated development build, not a claim of production certification. Static Python compilation and archive integrity are the validation targets for this handoff. Before live company use, run the included API in Docker, complete full role-by-role acceptance tests, frontend production build, live SMTP delivery tests, file access/virus scanning, CSRF/session hardening, login throttling/lockout, refresh-token rotation/revocation, backups and restore drills, monitoring, HTTPS, privacy/retention review and a security review. Alembic initial migration is included; all future schema changes must be new migrations. The Celery/Redis worker is wired as an infrastructure service; business email/background jobs can be moved to worker tasks as operational load grows.

## Backup example

```bash
docker compose exec -T db pg_dump -U baliy baliy_crm > baliy_crm_backup.sql
```
Restore only into a controlled target after validating the backup:
```bash
cat baliy_crm_backup.sql | docker compose exec -T db psql -U baliy -d baliy_crm
```

## V10 Phase 1 deployment ports
Host ports in this package are Frontend `3005`, Backend `8005`, PostgreSQL `5437`, and Redis `6384`. See `DEPLOY_V10_PORTS_5.md` and `V10_PHASE1_DEPLOYMENT_SCOPE.md`.
