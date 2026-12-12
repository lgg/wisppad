# Product discovery — confirmed decisions

Status: discovery in progress. This document records owner-approved decisions, not a complete implementation spec.

## Block 1 — Opening files, windows and tabs (approved)

- Independent windows are the default, as in classic Notepad.
- Tabs are optional. Settings can make subsequent file-open requests always open as tabs rather than independent windows.
- A tab can be detached into a separate window and moved back into another window as a tab. Moving a document must retain its editing state and unsaved content.
- Keep the file-opening request separate from the persisted default: architecture must allow future CLI arguments and deep links to override the opening behavior for an individual invocation without changing global preferences. Actual deep-link registration and additional CLI options are not yet committed first-release features.
- Launch without a file opens an empty editable document with keyboard focus in the editor; no welcome screen, recent-files screen or startup menu.
- Remember window size, position, monitor and file-to-window layout, including the number of open windows/files. Preserve a bounded local cache of individual file placements across close/reopen, so reopening a file can restore its last window geometry.
- If the original monitor is unavailable, restore the window visibly on an available monitor. Account for work area and DPI differences; never strand an inaccessible window off-screen.
- Provide settings to disable remembering window state and file-specific placement. The exact cache retention policy is delegated to the technical specification.

## Open decisions

- Whether to automatically reopen the complete last session (distinct from remembering placement when a file is explicitly reopened); default startup behavior remains a blank focused document.
- Unsaved changes, recovery, save behavior.
- Core editing functionality, optional features, settings, integration, performance, compatibility, testing and release.
- Detailed visual design is a separate explicit review: interface references, layout, themes, styling and interactions must be approved before implementation. Do not equate behavioral agreement with visual approval.

## Discovery cadence

Use grill-with-docs in small focused blocks (approximately 2–3 related decisions), with recommendations and incremental recording of confirmed outcomes. Do not start implementation or CI during discovery.
