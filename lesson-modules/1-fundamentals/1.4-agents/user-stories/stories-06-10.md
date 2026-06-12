# User Stories 6–10: Task Management & Updates
*Sprinklr VoiceConnect Native Mobile App — Product Requirements*

---

**Story 6: View Task Details**
**As a** remote project manager, **I want** to open a task and see all its details in a single scrollable view on my phone, **so that** I can stay informed about task context, assignees, and progress without needing to open a laptop.

**Acceptance Criteria:**
- [ ] AC1: Tapping a task from any list opens a detail screen showing title, description, status, assignee, due date, priority, and attached files within 2 seconds on a 4G connection.
- [ ] AC2: Task details are available offline if the task was previously loaded, with a clear "last synced" timestamp displayed.
- [ ] AC3: All comments and activity history are visible in chronological order below the task metadata.
- [ ] AC4: A back button and swipe-left gesture both return the user to the previous list view without losing scroll position.

**Priority:** High
**Persona:** Project Managers (construction/field teams; 90% would pay more for native app)

---

**Story 7: Update Task Status**
**As a** field operations manager, **I want** to change a task's status with a single tap directly from my phone, **so that** my remote team always has an accurate, real-time picture of where work stands without me needing to find a desktop.

**Acceptance Criteria:**
- [ ] AC1: A status selector (e.g., To Do, In Progress, In Review, Done) is accessible from both the task list view and the task detail view with no more than one tap.
- [ ] AC2: Status changes made while offline are queued and automatically synced when connectivity is restored, with no data loss.
- [ ] AC3: A push notification is sent to the task's assignee and followers within 30 seconds of a status change being synced.
- [ ] AC4: The status update is reflected in the task list view immediately after the change, without requiring a manual refresh.

**Priority:** High
**Persona:** Operations / Field Managers (Atlas Manufacturing's $240K ARR renewal tied to this capability)

---

**Story 8: Create a New Task**
**As a** product manager on the go, **I want** to create a new task from my phone in under 30 seconds, **so that** I can capture action items the moment they arise in meetings or in the field before they are forgotten.

**Acceptance Criteria:**
- [ ] AC1: A persistent "+" button is visible on all main navigation screens and opens a task creation form with title, assignee, due date, priority, and project fields.
- [ ] AC2: Only the task title is required to save; all other fields are optional so users can capture quickly and fill in details later.
- [ ] AC3: Tasks created while offline are saved locally and synced to the server automatically once connectivity is restored.
- [ ] AC4: After saving, the user is taken to the new task's detail view and can immediately add comments or attachments.

**Priority:** High
**Persona:** Product Managers (85% would pay more; cited losing context between meetings and mobile sessions)

---

**Story 9: Add Comment to a Task**
**As a** remote team member, **I want** to add a comment to a task from my phone, **so that** I can communicate async updates, ask questions, and keep all task-related discussion in one place rather than fragmenting it across Slack or email.

**Acceptance Criteria:**
- [ ] AC1: A comment input box is displayed at the bottom of the task detail screen and supports text of up to 5,000 characters.
- [ ] AC2: Comments can include @mentions that trigger push notifications to the mentioned user within 30 seconds of syncing.
- [ ] AC3: Comments drafted while offline are saved locally and submitted automatically when the device reconnects, preserving the timestamp of when they were written.
- [ ] AC4: After posting, the new comment appears at the bottom of the activity feed immediately, with the author's avatar and timestamp.

**Priority:** High
**Persona:** Operations / Field Managers and Project Managers (async comment collaboration cited as a critical mobile use case across interviews and survey)

---

**Story 10: Attach Photo or File to a Task**
**As a** field operations manager, **I want** to attach a photo taken on my phone or a file from my device storage directly to a task, **so that** I can document site conditions, proof of work, or relevant documents without switching to a desktop.

**Acceptance Criteria:**
- [ ] AC1: From the task detail screen, a user can tap an "Attach" button and choose between taking a new photo with the device camera or selecting an existing file from device storage or cloud storage (iCloud, Google Drive).
- [ ] AC2: Photos are compressed to under 5 MB before upload without perceptible quality loss for standard documentation purposes, and the original is preserved locally.
- [ ] AC3: Upload progress is shown inline; if the upload fails due to connectivity loss, the attachment is queued and retried automatically when connectivity is restored.
- [ ] AC4: Attached files and images are visible in the task's Attachments section as thumbnails with file name, size, and upload date, and are viewable full-screen with a single tap.

**Priority:** High
**Persona:** Operations / Field Managers (image/attachment viewing cited as a high-priority feature in research synthesis; field teams need photo documentation on-site)

---
*Stories authored for Sprinklr VoiceConnect Mobile MVP — June 2026*
*Based on: mobile-app-research-synthesis.md | Sprinklr VoiceConnect PM Office*
