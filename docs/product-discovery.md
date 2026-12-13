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

## Block 3 — File handling (approved)

### External changes

- Detect changes made to an open file by another application. By default show a compact, styled, non-blocking notification with an explicit reload action, including when there are no unsaved local edits.
- Global default for clean documents: ask before reloading; optional automatic reload. Allow individual files to override the global policy and reset to inherited defaults.
- Global default for documents with unsaved edits: ask every time; offer to load the disk version or preserve/save the user's version. Allow an explicit per-file policy to always load the new disk version even when local edits exist. Make clear when configuring that this can discard unsaved edits; retain a recovery draft if recovery is enabled. Never silently overwrite external changes on disk, including through autosave. Recheck conflicts before committing any write; an intentional overwrite requires explicit user authorization, or save to a separate file.
- Clean and dirty reload policies are distinct. Avoid repeated notifications for the same change; own successful writes must not trigger external-change prompts. Handle external delete, rename, replacement and inaccessible files safely; detailed edge cases remain for technical review.

### Duplicate opens

- By default opening an already-open file activates its existing window/tab. Make this behavior configurable, allowing separate document instances when disabled.
- Use robust file identity rather than merely comparing raw path strings; duplicate editing must still honor external-change and save-conflict protection.

### Encoding and line endings

- Detect encoding and line ending style automatically where possible; preserve the original encoding, BOM and line endings, including mixed endings on unedited content. Opening and saving without modifications must not damage the original bytes.
- New document defaults: UTF-8 without BOM and CRLF, configurable. Support convenient manual encoding and LF/CRLF selection via status bar/menu, comparable in accessibility to Notepad++.
- Distinguish reopening/interpreting bytes with another encoding from converting and saving to another encoding. Never silently perform lossy conversion; surface ambiguous detection or unrepresentable characters and offer safe alternatives.
- Exact supported encoding list, handling of binary/very large files and save integrity are for technical review.

## Block 4 — Editing tools (approved)

- Include the classic Windows Notepad baseline: new/open/save/save as/exit, cut/copy/paste/delete/select all, keyboard and mouse selection/navigation, undo/redo with multiple levels, find/find next/find previous/replace, go to line, word wrap, optional line numbers, zoom via Ctrl+mouse wheel and keyboard/menu with reset, F5 insert date/time, status bar and its visibility, font selection, system print and page setup (margins, headers/footers). Include normal Windows Unicode/IME and clipboard behavior. Classic baseline does not imply modern AI or cloud features.
- All application commands with shortcuts are remappable through settings, with conventional default bindings, conflict detection, reset to defaults and displayed current bindings in menus. Keep standard system text editing and accessibility functional.
- Additional text operations: duplicate/delete/move lines up/down; change case; trim unnecessary whitespace; remove all spaces as a distinct explicit command; remove empty lines; sort lines with easily selected sort modes; create numbered and unnumbered lists with selectable bullet/prefix (asterisk, dash or user-entered arbitrary literal prefix, including bracketed text). Detailed operation semantics and safety review remain open.
- JSON formatting on demand, with clear parse failures rather than silently changing invalid text; quickly toggle optional syntax highlighting. Highlighting is not required for normal plain-text opening.
- Toggleable syntax validation for JSON and YAML/YML (confirmed in block 5). Show errors at the relevant line/column and understandable diagnostics. Do not silently rewrite invalid content. Keep validation distinct from highlighting and formatting.
- Markdown has three selectable document-view modes: Source (default), Split (source editor alongside rendered preview), Preview (rendered view only). Switching modes preserves source and unsaved content. Render locally; detailed safety, preview capabilities and defaults to be finalized.
- Two font profiles: Text (proportional) and Code (monospace). Choose exact default fonts during visual design; allow selection of installed/custom system fonts and adjustable size and line spacing.
- Keep additional tools in menus/shortcuts and compact contextual controls, not permanent toolbars. Optional expensive processing is lazy and disabled by default unless agreed otherwise.

## Block 5 — Smart editing tools (approved)

- Syntax highlighting has three modes: Off (default), automatic language detection and explicit manual language selection. Support JSON, YAML/YML, TOML, XML, HTML, CSS, JavaScript, TypeScript, Python, Rust, C/C++, PowerShell, Bash, SQL, INI, ENV and Markdown, plus common DevOps/configuration formats including OpenSSH client/server configuration, Docker Compose, Vim configuration (vimrc), Dockerfile and other common configuration conventions where supported by the selected lexer. Recognize conventional basenames and paths (e.g. .ssh/config, ssh_config, sshd_config, compose.yaml, docker-compose.yml, .vimrc, .env) as well as extensions. Docker Compose is a YAML dialect; recognize its identity without promising full semantic schema validation.
- JSON: opt-in validation, explicit formatting and minification; formatting/minification are undoable and preserve parsed meaning. Pretty-printing cannot reconstruct exact original whitespace after minification; undo must restore the actual prior text.
- YAML/YML (confirmed, not EML): opt-in syntax validation; XML: opt-in validation and explicit formatting. Where YAML formatting is offered, preserve comments, anchors, tags, ordering and semantics; never silently perform a lossy rewrite. Keep format actions separate from validation and highlighting.
- Show precise validation errors using unobtrusive underlines, line/column location and a clear explanation on hover or equivalent accessible interaction. Validation is local, opt-in and does not silently edit content. Disable external XML entity resolution and network loading.
- Search supports regular expressions, case sensitivity, whole words, and match counts; search/replace errors must be understandable. Text transformations include alphabetic and numeric sorting, reverse sorting and duplicate-line removal, in addition to block 4 operations.
- Text transformations operate on the selected text when present and otherwise the whole document. Each transformation is a single undoable operation (default Ctrl+Z). For structured format operations, reject an invalid/incomplete selection rather than corrupting surrounding content.
- Optional processing remains lazy, cancellable/bounded on large input, and hidden from the normal plain-text workflow until used; no unnecessary work while disabled.

## Block 6 — Settings storage, Windows integration and distribution (approved)

- Storage modes: Portable (settings/cache beside executable), Standard (per-user AppData), Custom (user-selected directory). All modes available regardless of distribution format and switchable later. Portable ZIP recommends Portable on first launch; a potential future installer recommends Standard. First-run storage chooser only once, not a recurring welcome screen. If a location is inaccessible, offer a safe writable alternative; never silently lose settings or recovery data.
- Support importing, exporting and resetting settings. Changing storage location must safely migrate settings and relevant recovery/session data, validate permissions, preserve the old data on failure, and avoid competing instances writing to different locations. Exact bootstrap locator, data retention and migration semantics remain for technical review.
- Opt-in reversible Windows integration: Explorer context menu Open in WispPad, registration as a candidate for text file associations/default-app selection through Windows, desktop and Start menu shortcuts. Never take over associations silently, require elevation unnecessarily or remove unrelated registry entries/shortcuts. Handle moved portable executables and cleanup.
- CLI/deep-link extensibility from block 1 remains a future architectural seam.
- First release and initial CI: Windows x64 portable ZIP only, distributed through GitHub Releases. No installer, other OS/architecture build or mandatory installation in this phase. Future installer must not hard-code storage mode.
- External release tracking/updating is preferred initially. Owner mentioned Obtainium; clarify Windows-specific updater recommendation (Updainium is the Windows-oriented candidate previously discussed; Obtainium is Android-oriented).
- Provide local version/About and GitHub release links; design an optional update-provider seam so later versions can add manual GitHub Releases checks and opt-in background update checks similar to Leaf. Built-in network update checking and automatic downloading/installing are not required for v0.1.0; no updater daemon.

## Block 7 — Performance and architecture (partially approved; design first)

- Native Rust + Win32, a native text editing component and GPU-accelerated glass effects without Electron, Tauri, WebView or mandatory third-party runtimes are the provisional direction, not a final architecture decision. Revisit after approving detailed visual design, with actual feasibility checks.
- Prioritize fast launch, responsive editing, rational resource use and low idle overhead. Earlier numerical targets are proposals only; establish measurable budgets and representative baseline hardware after design and stack selection.
- Do not impose an arbitrary document size cap. For large documents, offer automatic lightweight mode that suspends costly highlighting, validation and Markdown preview while retaining practical text viewing/editing within device resources. Thresholds must have sensible measured defaults and be user-configurable without rebuilding. Define thresholds, manual override behavior and safety limits during technical review.
- Next discovery phase: explicitly review visual references, main editor layout, theme behavior, typography, settings, menus and other UI states in small focused blocks before finalizing technology choices and performance targets.

## Design block 1 — Main editor visual direction (approved with minimal-mode correction)

- Separate the surface family (Solid / Liquid Glass), color scheme (Dark / Light, optionally follow system), and chrome visibility. Do not equate any of these with a different feature set.
- Solid Dark must be fully opaque pure black (#000000) with slightly softened white text. No graphite editor fill, transparency, wallpaper or colored gradients in Solid mode. Solid Light is the corresponding fully opaque white direction (#FFFFFF), with soft dark text (#222222), approved in design block 3.
- Liquid Glass supports dark and light color schemes. Realistic optical depth, backdrop blur and subtle rim/refraction should come from the actual backdrop, not a hardcoded purple wallpaper or decorative color accent. Preserve text contrast.
- Full editor dark and dark glass references are approved. Full presentation includes only the compact title area, window controls, menus, optional tabs, editor, optional line numbers/syntax highlighting, and slim status bar. No IDE workspace, project tree, Git rail, terminal, AI assistant, outline or persistent secondary tool panels.
- All optional chrome can be switched off independently, including title/header area, filename, app name and logo. The most minimal presentation is a floating black or glass window containing only the plain text; no header, menus, tabs, gutter, syntax highlighting, status bar or window controls when pointer is outside the hover region. Window controls may appear on hover; retain keyboard/accessibility, move/resize and system window behaviors without content reflow. Necessary unsaved/conflict/error indications must remain discoverable.
- See [visual design references](design/README.md). References with visible header illustrate the minimal surface only; the true minimal state must hide the header as stated above. Earlier IDE mockups are rejected.
- Platform roadmap: v0.1.0 Windows x64 portable ZIP only. Next target macOS with native system Liquid Glass on supported OS versions and native opaque presentation; later Ubuntu/Linux (architecture-ready only). Do not build, release or prematurely design other platforms in the Windows milestone.
- Windows architecture must evaluate pluggable native/system backdrops (OS-dependent acrylic/backdrop options) and a true GPU-based optical glass renderer inspired by the owner's LiquidGlassPro fork for Flow Launcher. Inspect its actual implementation, license, performance and capture constraints during stack selection; reuse only where justified. Avoid unnecessary dependency on Flow Launcher/WPF. Graceful fallback, actual hardware measurements and motion/idle performance are technical review topics. No promise of native Apple Liquid Glass on Windows or of a measured frame rate yet.

## Design block 2 — Independent visibility modes (approved)

- Each optional editor chrome element has independent visibility preferences: Always, On hover (reveal when the pointer enters its associated region), or Hidden. This applies to the header as a whole, logo, application name, filename, menu, tabs, line numbers and status bar. Window controls retain the previously approved hover-reveal capability. Syntax highlighting is a separate preference (Off, automatic detection, explicit language); it is not hover-revealed.
- The complete header can be hidden or hover-revealed; individual header items retain their own preferences. Exact parent/child precedence, hover target behavior, reveal timing and accessibility details remain for design review; do not infer them as approved.
- Full and minimal presentations remain independent of Solid/Liquid Glass and Dark/Light. The true minimal configuration can hide all optional chrome, including the complete header; no IDE panels. Preserve keyboard access, window movement/resizing and necessary safety indications.
- Light-theme mockups were subsequently approved in design block 3; typography and detailed UI design remain pending. The saving/session questions proposed in the follow-up chat were not accepted and do not supersede approved blocks 1–6.

## Design block 3 — Theme composition and extensibility (approved architecture requirements)

- Material (Solid / Liquid Glass), color scheme (Light / Dark / System), and per-element visibility are independent preferences. Changing material or scheme must not reset visibility.
- Liquid Glass rendering must have a separate, selectable backend abstraction: native system Liquid Glass by default on supported Apple platforms when that platform is implemented; on Windows evaluate the multiple native/system and GPU optical rendering approaches already described in design block 1. Exact backend list, defaults, capabilities and fallback behavior remain subject to technical feasibility review.
- Architect themes from the start as extensible, data-driven definitions rather than hardcoded branches: support future custom themes/material-compatible palettes, semantic colors, font families, font sizes and other typography/layout tokens. Separate theme definitions from rendering backends and visibility preferences, with sensible defaults and fallback for unsupported values. Future user-defined theme loading/editor/sharing is an architectural requirement, not an approved v0.1.0 feature or file-format commitment.
- Light visual references (Solid Light and Liquid Glass Light, full and fully minimal) are approved. Solid Light uses an opaque white editor with soft dark text; Liquid Glass Light uses neutral translucent optics and actual backdrop-dependent refraction, with legible dark text. The fully minimal state contains only text, without persistent header or other chrome. All four combinations preserve the same layout principles as the dark references. The illustration's placeholder icon is not authoritative. Exact optical parameters and accessibility thresholds remain for technical review.

## Next design frontier (not yet approved)

- Header/child visibility precedence, hover reveal behavior without content reflow, and emergency access to controls in fully minimal mode.
- Typography defaults, then settings layout, menu structure, and transient UI (find/replace, notifications, dialogs, tray). Review each in focused rounds before technology selection.

## Open decisions

- Technical file identity, conflict edge cases, supported encodings, save integrity and precise lifecycle edge cases.
- Detailed transformation semantics, storage migration edge cases, updater naming, performance, compatibility, testing and release.
- Detailed visual design is a separate explicit review: interface references, layout, themes, styling and interactions must be approved before implementation. Do not equate behavioral agreement with visual approval.

## Discovery cadence

Use grill-with-docs in small focused blocks (approximately 2–3 related decisions), with recommendations and incremental recording of confirmed outcomes. Do not start implementation or CI during discovery.
