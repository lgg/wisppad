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

## Block 2 — Session lifecycle, tray and saving (approved)

### Windows and new documents

- Tab support, default placement for opening existing files, and the Ctrl+N action must be independently configurable. With tabs enabled, multiple windows can each contain their own tabs; a single global tabbed window is not mandatory.
- Ctrl+N can be configured to create a new window or a new tab; the default follows the classic independent-window experience. If tabs are disabled, the new-window action remains available. Detach and reattach behavior from block 1 still applies.

### Startup, session and recovery

- Default ordinary startup without an explicit file is a new blank focused document. Optional startup preferences: reopen the last document/file or restore the previous complete session, including its windows, tabs, document associations, sizes, positions and monitors.
- Tray entry while editor windows are open: provide a compact system-integrated context menu, showing the number of open windows, a compact way to navigate to individual windows, access to settings and explicit application-wide exit commands. Do not dump a long list on the top level. Detailed visual treatment and exact tray lifecycle remain for design review.
- Provide distinct explicit exit commands: close all windows and preserve the session; close all windows without preserving the session. A deliberately preserved session must be available to reopen on the next launch, even when the ordinary default is a blank document. A deliberately discarded session must not unexpectedly reopen. Neither choice implies permission to overwrite original files or silently discard unsaved changes; the normal save/discard/cancel protection applies when necessary.
- Crash or forced termination: local recovery cache restores unsaved content without modifying original files; recovery can be disabled. Store enough session layout information to recover windows/documents when applicable. Distinguish unexpected termination from deliberate clean exit and explicit session discard.
- Session preservation and crash recovery are separate from auto-saving original files; startup preferences do not disable recovery of unsaved data. Restoration must handle unavailable monitors using block 1 rules.
- Exact precedence for explicit file launch versus pending recovery/preserved session, recovery cache retention and clean-exit handling are to be specified in the technical/edge-case review.

### Saving

- Manual saving is the default (Ctrl+S); show a standard save/discard/cancel prompt when closing a document with unsaved edits unless the user has explicitly chosen a safe session-preserving operation.
- Optional autosave for existing writable files only, with sensible periodic and focus-loss triggers, debouncing/coalescing and dirty-state checks. Do not save an unchanged file, create an untitled file automatically, repeatedly rewrite identical content or maintain unnecessary file locks. Avoid concurrent duplicate writes.
- Check writability and access errors; never silently elevate privileges, change file permissions, remove read-only attributes or overwrite a protected file to make saving succeed. A protected file (e.g. hosts) must remain safely viewable, with a clear unobtrusive read-only/save-error indication and no autosave retry storm. Keep unsaved text safe if saving fails or permissions change.
- External file modification/conflict and exact encoding-preservation behavior remain open for the next block.

## Open decisions

- File identity, external modification conflicts, encoding and save integrity; precise lifecycle edge cases.
- Core editing functionality, optional features, settings, integration, performance, compatibility, testing and release.
- Detailed visual design is a separate explicit review: interface references, layout, themes, styling and interactions must be approved before implementation. Do not equate behavioral agreement with visual approval.

## Discovery cadence

Use grill-with-docs in small focused blocks (approximately 2–3 related decisions), with recommendations and incremental recording of confirmed outcomes. Do not start implementation or CI during discovery.
