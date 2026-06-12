# Sprinklr VoiceConnect Mobile App — User Stories 1–5: Onboarding & Core Navigation

*Based on: mobile-app-research-synthesis.md | June 2026*

---

**Story 1: First App Launch / Onboarding Flow**
**As a** new Sprinklr VoiceConnect mobile user, **I want** a guided onboarding experience when I first launch the app, **so that** I can connect my account, understand key mobile features, and start working within minutes rather than getting stuck at setup.

**Acceptance Criteria:**
- [ ] AC1: User can sign in with existing Sprinklr VoiceConnect credentials (SSO and email/password) within the first screen — no new account creation required
- [ ] AC2: Onboarding prompts user to enable push notifications with a clear explanation of what types of alerts they will receive (task assignments, comments, due dates)
- [ ] AC3: Onboarding prompts user to enable offline mode and explains that up to 7 days of project data will be cached locally for access without a connection
- [ ] AC4: Onboarding completes in 5 steps or fewer and can be skipped entirely; skipped steps surface again as in-app nudges on first relevant action

**Priority:** High
**Persona:** Founders / CEOs (David, who paid $800 for an iPad workaround — first impression must justify the switch back)

---

**Story 2: Dashboard / Home Screen**
**As a** remote team member, **I want** a home screen that shows my most urgent tasks, recent activity, and upcoming deadlines at a glance, **so that** I can orient myself instantly after opening the app without navigating through multiple screens.

**Acceptance Criteria:**
- [ ] AC1: Home screen displays "My Tasks" section showing tasks due today and overdue, sorted by due date, loading within 1 second on a 4G connection
- [ ] AC2: Home screen displays a "Recent Activity" feed showing comments, status changes, and assignments across all my projects from the past 24 hours
- [ ] AC3: Home screen displays a "Upcoming" section with tasks due in the next 7 days, grouped by project
- [ ] AC4: Each item on the home screen is tappable and navigates directly to the relevant task or comment without intermediate loading screens

**Priority:** High
**Persona:** Operations / Field Managers (James, who reverted to phone calls because the tool was too slow — speed and clarity on load are critical)

---

**Story 3: Navigation Between Projects**
**As a** project manager overseeing multiple workstreams, **I want** to switch between projects quickly from any screen in the app, **so that** I can monitor and act on multiple projects during a single mobile session without excessive back-and-forth tapping.

**Acceptance Criteria:**
- [ ] AC1: A persistent project switcher (bottom nav or sidebar) is accessible from every main screen and lists all projects the user belongs to, sorted by most recently accessed
- [ ] AC2: Switching projects loads the project's task board or list view within 1.5 seconds; previously visited projects load from local cache instantly when offline
- [ ] AC3: The active project is clearly indicated with a visual highlight; the user always knows which project context they are in
- [ ] AC4: Users can mark up to 5 projects as "Favorites" that appear pinned at the top of the project switcher for one-tap access

**Priority:** High
**Persona:** Product Managers (Priya, who screenshots her board before flights — fast project navigation is the direct replacement for that workaround)

---

**Story 4: Quick Task Search**
**As a** team member in the field or between meetings, **I want** to search for any task by keyword across all my projects, **so that** I can find and update a specific task in seconds without scrolling through boards or remembering which project it lives in.

**Acceptance Criteria:**
- [ ] AC1: A search icon is accessible from every main screen; tapping it opens a full-screen search input with the keyboard raised automatically
- [ ] AC2: Search returns results as the user types (after 2+ characters) with results appearing within 500ms, drawing from locally cached data so search works offline
- [ ] AC3: Search results display task title, project name, assignee, and due date; results are grouped by project when multiple projects match
- [ ] AC4: Tapping a search result opens the task detail view directly; the user can update task status, add a comment, or change the due date from that view without navigating elsewhere

**Priority:** High
**Persona:** Operations / Field Managers (James and field workers who need to reference or update a specific task mid-conversation or on-site)

---

**Story 5: User Profile & Settings**
**As a** Sprinklr VoiceConnect mobile user, **I want** to manage my notification preferences, offline sync settings, and account details from a single profile screen, **so that** I can tailor the app's behavior to my working style without contacting support or using the desktop app.

**Acceptance Criteria:**
- [ ] AC1: Profile screen is accessible from the home screen in one tap and displays the user's name, avatar, role, and the organization/workspace they are logged into
- [ ] AC2: Notification settings allow granular control: user can toggle push notifications on/off per category (task assigned, comment mentions, due date reminders, status changes) with changes taking effect immediately
- [ ] AC3: Offline sync settings show current cache size, last sync timestamp, and let the user choose which projects to sync locally (all projects or selected favorites only)
- [ ] AC4: Profile screen includes a "Help & Support" link that opens in-app documentation and a direct path to submit a support ticket without leaving the app; enterprise users see an additional "MDM / Security" section surfacing their organization's compliance status

**Priority:** Medium
**Persona:** Founders / CEOs and Operations / Field Managers (enterprise buyers like Atlas Manufacturing require MDM/compliance visibility; all users need notification control to avoid alert fatigue)

---
*Stories 6–10 (Task Management & Collaboration) to follow.*
