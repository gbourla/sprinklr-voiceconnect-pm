# User Stories 16–20: Enterprise & Power User Features
*Sprinklr VoiceConnect Native Mobile App — Sprint Planning*

---

**Story 16: Team Workload View on Mobile**
**As a** Operations Manager, **I want** to see a real-time overview of my team's task load and capacity on my phone, **so that** I can identify bottlenecks and rebalance work assignments without needing to be at my desk.

**Acceptance Criteria:**
- [ ] AC1: A "Team Workload" screen displays each team member with their count of open, in-progress, and overdue tasks.
- [ ] AC2: Tasks can be reassigned directly from the workload view by tapping a task and selecting a new assignee.
- [ ] AC3: Workload data refreshes in real time (or on pull-to-refresh) and is available offline showing the last-cached snapshot with a clear timestamp.
- [ ] AC4: Color-coded indicators (green / yellow / red) visually signal whether a team member is under, at, or over capacity based on configurable thresholds set in the web app.

**Priority:** High
**Persona:** Operations / Field Manager

---

**Story 17: MDM / Enterprise Security (SSO Login)**
**As an** IT Administrator at an enterprise customer, **I want** the Sprinklr VoiceConnect mobile app to support SSO via SAML 2.0 / OIDC and be enrollable through our Mobile Device Management platform, **so that** we can provision and revoke access centrally and meet our corporate security policies.

**Acceptance Criteria:**
- [ ] AC1: Users can authenticate exclusively through the company's identity provider (e.g., Okta, Azure AD) without needing a Sprinklr VoiceConnect password.
- [ ] AC2: The app supports MDM silent enrollment (zero-touch) so IT can push the app and pre-configure the SSO tenant URL without user intervention.
- [ ] AC3: Remote wipe of Sprinklr VoiceConnect data (cached tasks, attachments, session tokens) can be triggered by an MDM policy without uninstalling the app.
- [ ] AC4: The app enforces admin-set session timeout and device PIN/passcode requirements, blocking access if the device does not meet the MDM compliance profile.

**Priority:** High
**Persona:** Enterprise IT Administrator (buyer-side persona tied to Atlas Manufacturing $240K ARR renewal)

---

**Story 18: Biometric Authentication (Face ID / Fingerprint)**
**As a** Product Manager, **I want** to unlock the Sprinklr VoiceConnect app using Face ID or my fingerprint instead of typing my password, **so that** I can access my tasks quickly and securely when I'm between meetings or on the go.

**Acceptance Criteria:**
- [ ] AC1: On first launch after install, the app prompts the user to opt in to biometric authentication (Face ID on iOS, fingerprint / face unlock on Android).
- [ ] AC2: Subsequent app opens authenticate via biometrics within 1 second; the user is never asked for their full password unless biometric fails three consecutive times.
- [ ] AC3: If biometric authentication fails three times consecutively, the app falls back to password entry and does not lock the account.
- [ ] AC4: Biometric preference is stored per device; disabling biometrics on one device does not affect settings on other devices.

**Priority:** High
**Persona:** Product Manager / Founder-CEO

---

**Story 19: Quick Capture (Siri Shortcut / Widget)**
**As a** Founder / CEO, **I want** to create a new Sprinklr VoiceConnect task via a Siri voice shortcut or a home-screen widget without opening the full app, **so that** I can capture action items instantly during calls or while commuting without losing context.

**Acceptance Criteria:**
- [ ] AC1: A Siri Shortcut titled "Add Sprinklr VoiceConnect Task" accepts a spoken task title and optional due date, creating a draft task assigned to the user's default inbox project.
- [ ] AC2: An iOS and Android home-screen widget provides a single "+" tap target that opens a minimal quick-capture sheet (title + project picker) and dismisses back to the home screen after save.
- [ ] AC3: Tasks captured via Siri or widget while offline are queued locally and synced automatically when connectivity is restored, with no data loss.
- [ ] AC4: The quick-capture sheet surfaces the 5 most recently active projects as suggestions so the user can assign the task to the right project in under 3 taps.

**Priority:** High
**Persona:** Founder / CEO

---

**Story 20: Sprint / Project Progress Overview**
**As a** Project Manager, **I want** to view a visual summary of sprint and project progress — including completion percentage, days remaining, and blocked tasks — directly on my phone, **so that** I can give accurate status updates to stakeholders without pulling up a laptop.

**Acceptance Criteria:**
- [ ] AC1: A "Progress" tab displays all active sprints and projects with a progress bar showing % of tasks completed, tasks remaining, and days until deadline.
- [ ] AC2: Blocked tasks (those flagged as blocked or with overdue dependencies) are surfaced in a distinct "Blockers" section at the top of the progress view.
- [ ] AC3: Tapping any sprint or project drills into a task list filtered to that sprint/project, sortable by due date or assignee.
- [ ] AC4: The progress overview is available offline using the last-synced data, with a visible "last updated" timestamp so the user knows data currency before sharing a status update.

**Priority:** High
**Persona:** Project Manager / Operations Manager

---
