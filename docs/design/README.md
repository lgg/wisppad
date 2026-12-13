# WispPad visual references

The owner approved the four revised dark mockups, with a specific correction to minimal mode: the title/header area must be independently hideable, including filename, application name and logo. The approved full layouts define the upper limit of persistent editor chrome, not an IDE.

## Solid Dark — Full (approved)

![Solid dark full](references/solid-dark-full.png)

Pure black opaque editor and slightly softened white text. Menus, optional tabs, line numbers and status bar. Functional syntax colors only; ignore any accidental branding mark or colored tab accent in the generated image.

## Liquid Glass Dark — Full (approved)

![Liquid glass dark full](references/glass-dark-full.png)

Same layout, using realistic glass optics. Purple shown here comes from the example backdrop and is not an application theme accent. The approved app icon, not the generated placeholder wave mark, is authoritative.

## Solid Dark — Minimal (approved surface, header correction required)

![Solid dark minimal](references/solid-dark-minimal-reference.png)

The true minimal setting hides the entire header as well as all other optional chrome. Only plain editable text remains on a pure black floating panel. No visible window buttons when the pointer is outside the hover region.

## Liquid Glass Dark — Minimal (approved surface, header correction required)

![Glass dark minimal](references/glass-dark-minimal-reference.png)

Exactly the same minimal presentation on glass. The visible title in this original reference is not part of the final fully hidden state.

## Light variants — approved

- Solid Light Full: opaque white editor (#FFFFFF), softened dark text (#222222), same compact chrome as Solid Dark Full.
- Solid Light Minimal: same opaque material, only editable text, no persistent header or chrome.
- Liquid Glass Light Full: same full layout with neutral light translucent glass, subtle rim and backdrop-dependent optics; retain contrast.
- Liquid Glass Light Minimal: same glass material, text only with no persistent chrome.

The owner approved the four light variants in the design discussion. Their generated comparison image has not yet been added to this repository. The approved branding artwork remains authoritative, not the mockup placeholder.

## Non-negotiable constraints

- No sidebars, project trees, terminal, Git, AI or IDE workspace.
- Separate color scheme, material and visibility preferences.
- Independently configure each optional chrome element as Always, On hover or Hidden, including the complete header, logo, app name, filename, menu, tabs, line numbers and status bar. Syntax highlighting remains a separate preference. Parent/child visibility precedence and hover interactions remain to be agreed.
- Use the three approved icon artworks in assets/branding, not the placeholder wave in these mockups.
- No hardcoded purple wallpaper; the glass reflects the real backdrop.
- Preserve move, resize, keyboard access and save/conflict safety even with chrome hidden.
- Detailed settings, typography and hover interactions are pending review. These are static visual references, not verified implementations.
