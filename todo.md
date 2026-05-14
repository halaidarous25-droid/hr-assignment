# Project TODO - نظام إدارة المسؤوليات

- [x] Database schema (users, responsibilities, steps, reviewers, approvers, follow-ups, channels, audit logs)
- [x] Global RTL Arabic styling with Cairo font and elegant color palette
- [x] Role-based access control (Admin / HR Specialist)
- [x] DashboardLayout with Arabic sidebar navigation
- [x] Responsibilities listing page with professional table
- [x] Advanced filters (owner, classification, channel, impact, completion, status)
- [x] Excel file upload and import with preview
- [x] Wizard-based responsibility entry form (6 steps)
- [x] Step 1: Basic information
- [x] Step 2: Request channels and action type
- [x] Step 3: Work steps (dynamic, sortable)
- [x] Step 4: Reviews, approvals, and follow-up
- [x] Step 5: Completion, duration, and KPIs
- [x] Step 6: Weight, burden, and analysis
- [x] Automated weight calculation (1-5 based on impact + request volume)
- [x] Automated burden calculation (1-5 based on channels + steps + duration)
- [x] Automated completion percentage calculation
- [x] Executive dashboard with charts and KPI cards
- [x] Bar charts, pie charts, donut charts, progress indicators
- [x] Audit logging (who created/modified, timestamps, field changes)
- [x] Demo/seed data pre-loaded
- [x] Responsive design (desktop + tablet)

## Future Scope (Not in Current Requirements)

- [ ] PDF export preparation

## Phase 2 - New Requirements

- [x] Login page with username/password authentication
- [x] Forgot password form/flow
- [x] Change password functionality for logged-in users
- [x] Three-tier role system: User, Reviewer, Admin
- [x] User role: view own responsibilities only, edit data (not owner name, title, or doc status), doc status locked to draft
- [x] Reviewer role: same as User + can edit owner name, title, and documentation status
- [x] Admin role: all Reviewer permissions + delete responsibilities + manage employees
- [x] Admin can add/manage employees (users)
- [x] Responsibility final score (combining weight + burden) out of 5 with summary explanation
- [x] Enhanced dashboard: User sees own summary, Reviewer/Admin sees all responsibilities summary
- [x] Admin report page showing all responsibilities with owners, weight, burden, score, and per-responsibility analysis
- [x] Responsive and flexible dashboard design

## Phase 3 - Development Improvements

- [x] Admin: Excel import button for employees (bulk upload users from Excel)
- [x] Admin: Download employee template Excel file based on system tables
- [x] Admin: Excel import for responsibilities list (only: owner name, responsibility name, classification, impact)
- [x] Admin: Download responsibilities template Excel file with dropdowns based on system data
- [x] User cannot edit: owner name, responsibility name, classification, impact (admin-imported fields)
- [x] User cannot add new responsibilities (only admin can add)
- [x] Dropdown menus in Excel templates based on system constants
- [x] Improve final score calculation and make score explanation clearer to user
- [x] Simplify usernames and set default password to 123456
- [x] Admin and Reviewer: can edit employee data, add, delete, activate/deactivate employees
- [x] Remove /5 from weight, burden, and score cells (show only in column headers)
- [x] Fix completion bar calculation to reach 100% when all fields are filled
- [x] User account: doc status shows only "مسودة" (draft) - no other options visible

## Phase 4 - Dashboard & Features Improvements

- [ ] Redesign Home dashboard: smaller cards grouped by category (completion group, documentation status group)
- [ ] Completion group: مكتمل / غير مكتمل cards
- [ ] Documentation status group: مسودة / تحتاج مراجعة / تحتاج اعتماد cards
- [ ] Link responsibilities to users: owner name dropdown from users list
- [ ] Owner dropdown in responsibility form taken from users list
- [ ] User cannot change owner name (only admin/reviewer)
- [ ] Add professional skills and personal skills fields to users
- [ ] Add skills fields to Excel import/export template for users
- [ ] Skill matching assessment in responsibility: متطابق / شبه متطابق / غير متطابق
- [ ] User login shows only their responsibilities based on username/name match
- [ ] Admin feature toggle control panel to show/hide features (skill matching, dashboard info, etc.)
- [ ] Feature toggles: show/hide user evaluation and skill matching
- [ ] Feature toggles: show/hide dashboard information sections
