# Sprinklr VoiceConnect Mobile App — User Stories 11–15: Notifications & Offline Mode

---

**Story 11: Push Notifications for Task Assignments**
**As a** field operations manager, **I want** to receive an instant push notification when a task is assigned to me, **so that** I can respond quickly without having to manually check the app throughout the day.

**Acceptance Criteria:**
- [ ] AC1: A push notification is delivered within 30 seconds of a task being assigned to the user, including the task title, assigning user's name, and project name.
- [ ] AC2: Tapping the notification deep-links directly to the assigned task detail screen with no intermediate navigation required.
- [ ] AC3: Notifications are delivered on both iOS and Android, and respect the device's native Do Not Disturb settings.
- [ ] AC4: If the user is currently active on that task's screen, no duplicate notification badge or alert is shown.

**Priority:** High
**Persona:** Operations / Field Manager

---

**Story 12: Push Notifications for Comments & Mentions**
**As a** product manager, **I want** to receive a push notification when someone comments on my task or @mentions me in any comment, **so that** I can stay in the async conversation loop without polling the app manually.

**Acceptance Criteria:**
- [ ] AC1: A push notification is delivered within 30 seconds of a new comment being posted on a task the user owns or is a watcher of.
- [ ] AC2: A push notification is delivered within 30 seconds any time the user is @mentioned in a comment, regardless of task ownership or watch status.
- [ ] AC3: The notification preview displays the commenter's name, the first 80 characters of the comment text, and the task name.
- [ ] AC4: Tapping the notification opens the task detail screen scrolled to the specific comment that triggered it.

**Priority:** High
**Persona:** Product Manager

---

**Story 13: Notification Preferences & Quiet Hours**
**As a** founder / CEO, **I want** to configure which notifications I receive and set quiet hours during which notifications are silenced, **so that** I stay informed during work hours without being interrupted during personal time.

**Acceptance Criteria:**
- [ ] AC1: Users can independently toggle on/off each notification type (task assignments, comments, mentions, due date reminders) from a Notifications settings screen in the app.
- [ ] AC2: Users can define a daily quiet hours window (start time and end time) per time zone, during which push notifications are held and delivered in a batch when quiet hours end.
- [ ] AC3: Notification preference changes take effect within 60 seconds and persist across app restarts and device reboots.
- [ ] AC4: A summary badge on the app icon accumulates held quiet-hours notifications and clears once the user opens the notification center or marks items as read.

**Priority:** High
**Persona:** Founder / CEO

---

**Story 14: Offline Task Viewing**
**As a** project manager, **I want** to view my assigned tasks and their details when I have no internet connection, **so that** I can stay oriented on my work during flights, field visits, or areas with poor connectivity.

**Acceptance Criteria:**
- [ ] AC1: The app automatically caches the user's full task list (all tasks assigned to them, due within the next 30 days) during the last successful sync, and this data is readable without any network connection.
- [ ] AC2: Task detail screens — including description, attachments (images up to 10 MB), and comment history — are accessible offline for any cached task.
- [ ] AC3: A persistent "Offline" banner is displayed at the top of the screen whenever the device has no network connection, clearly indicating the last sync timestamp.
- [ ] AC4: The app launches and displays cached content in under 2 seconds when offline, with no error screens or spinners that block access.

**Priority:** High
**Persona:** Project Manager (construction / events)

---

**Story 15: Offline Task Editing & Sync**
**As a** field operations manager, **I want** to update task statuses, add comments, and edit task details while offline, with those changes automatically syncing when connectivity is restored, **so that** I can capture real-time field updates without waiting for a signal.

**Acceptance Criteria:**
- [ ] AC1: Users can change task status, edit title and description, add comments, and check off subtasks while offline; all changes are queued locally and indicated with a "Pending sync" label on the task.
- [ ] AC2: Within 10 seconds of network connectivity being restored, all queued offline changes are automatically synced to the server without any manual user action.
- [ ] AC3: If a conflict is detected (another user modified the same field while the current user was offline), the app surfaces a clear conflict resolution prompt showing both versions before committing either change.
- [ ] AC4: After a successful sync, "Pending sync" labels are removed and a brief in-app confirmation toast ("Changes synced") is shown; if sync fails, a persistent error state with a manual retry button is displayed.

**Priority:** High
**Persona:** Operations / Field Manager

---
*Stories 11–15 authored by Sprinklr VoiceConnect PM Office | Based on mobile-app-research-synthesis.md*
