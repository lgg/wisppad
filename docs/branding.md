# Visual identity

Status: three official icon designs approved by the owner.

Name: WispPad. Tagline proposal: Text, weightless.

## Approved icon variants

The owner selected variants 1, 3 and 4 from the four-image generation batch (the glass-heavy variant 2 was not selected).

| ID | Working display name | Design |
| --- | --- | --- |
| classic | Classic | Silver folded page with a rising luminous wisp on a graphite tile (variant 1) |
| minimal | Minimal | Clean upright white folded page with a restrained horizontal wisp (variant 3) |
| flow | Flow | Floating curved page with three text lines and swirling wisp (variant 4) |

Classic is the proposed default; the display names are working names. The three designs themselves are approved. Preserve the selected original artwork; do not silently substitute the earlier SVG concept.

## Confirmed product requirement

- Ship all three icon variants as a built-in appearance setting.
- Show a visual preview of each choice; allow switching independently of the editor theme.
- Persist the choice across restarts. Apply to the window and taskbar when technically supported without restart.
- Include multi-resolution Windows ICO assets. Verify appearance at 16, 24, 32, 48, 64, 128 and 256 px and on light/dark backgrounds.
- Explorer executable icon and pinned shortcut behavior are distinct Windows shell concerns; validate separately. Do not promise changing a static EXE resource at runtime.
- No network, background rendering, or startup penalty for switching icons.

## Source artwork identity

Original PNGs (1254 × 1254) are identified by their SHA-256 hashes:

- classic.png: `824dee1caadb9a5d134a7081ae0baef70df506e096b4b1fd1d3a5dd2a315bfd8`
- minimal.png: `7b84e11cca31df946905f20c531c76d5e06a68f1d8cc6efc561e2b96c1685744`
- flow.png: `7bd7a48a52345f4b487af7f52f91eb9f31eb10e3a2aa0d9ef9aeb79b238d1829`

Original PNGs are now stored in this directory: [Classic](../assets/branding/classic.png), [Minimal](../assets/branding/minimal.png), [Flow](../assets/branding/flow.png). Generate and verify multi-resolution ICOs for release; the existing icon-concept-01.svg is historical only.

The dark full-editor visual direction is approved; the minimal layout must additionally support a completely hidden title area. See [visual design references](design/README.md). Light variants and settings remain to be reviewed. No application implementation yet.
