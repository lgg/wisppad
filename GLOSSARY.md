# WispPad

A lightweight Windows text editor for opening, editing and saving plain-text files.

## Language

**Document**:
An editable text buffer, either associated with a file or not yet saved to a file.

**Independent window**:
A top-level editor window in which a **Document** is presented independently of other windows.

**Tab**:
A presentation of a **Document** within a shared editor window.

**Open mode**:
The preference determining whether a newly opened **Document** is presented in an **Independent window** or a **Tab**.

**File placement**:
The remembered size, screen position and monitor of a window associated with a particular file.

**Window layout**:
The arrangement of editor windows and their associated documents.

**Session**:
A collection of open **Documents**, their tabs and **Window layout** at a given point in time.

**Preserved session**:
A **Session** explicitly retained for restoration after a deliberate application exit.

**Recovery draft**:
Locally retained unsaved document content intended for recovery after unexpected termination, separate from the original file.

**Autosave**:
Optional saving of changed content to an existing file without an explicit manual save action, distinct from a **Recovery draft**.

**External change**:
A modification to a file on disk that did not originate from the current **Document**.

**Reload policy**:
The preference controlling whether an **External change** is loaded automatically or after user confirmation, separately for documents with and without unsaved changes.

**File override**:
A preference for an individual file that takes precedence over the corresponding global preference.

**Text profile**:
A named editor typography preference for proportional or monospaced text.

**Source view**:
A presentation of the editable original Markdown text.

**Preview**:
A rendered presentation of a Markdown **Document**, distinct from its source.

**Split view**:
A presentation combining the **Source view** and **Preview** of the same **Document**.

**Highlighting mode**:
The preference to display a **Document** as plain text, automatically identify its syntax, or use an explicitly chosen syntax.

**Validation**:
An optional syntax check of a **Document** that reports errors without modifying its content.

**Text transformation**:
An explicit edit that changes selected text, or the whole **Document** if nothing is selected.

**Storage mode**:
The chosen location for WispPad's settings and local state: Portable, Standard or Custom.

**Portable distribution**:
A WispPad release that runs without an installer, independent of the selected **Storage mode**.

**Surface family**:
The editor's visual material, Solid or Liquid Glass, independent of its color scheme and interface visibility.

**Color scheme**:
The light or dark appearance of the editor, independent of its **Surface family**.

**Chrome element**:
An optional non-document interface element surrounding or accompanying the editor, such as a header, menu, tab strip, line numbers or status bar.

**Visibility mode**:
The preference for a **Chrome element** to remain visible, appear on hover or remain hidden.

**Rendering backend**:
A selectable way of rendering a visual material on a supported platform.

**Theme definition**:
A named collection of appearance values, including colors, typography and spacing, independent of interface visibility and rendering backend.

**Visibility preset**:
A named combination of visibility modes for chrome elements, such as Full or Minimal, independent of visual material and color scheme.
