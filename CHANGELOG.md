# Changelog

Format: `## [Unreleased]` / `## [x.y.z] - YYYY-MM-DD` with Added, Changed, Fixed, Removed, Known Issues.
### Fixed
- Key bindings note (settings, README): the real path in the Forever client is ESC > Options > Controls > Key Bindings
  (German: ESC > Optionen > Steuerung > Tastaturbelegung), reported by the owner 2026-11-29.
History before this file: `git log`.

## [Unreleased] — planned 0.5.0
### Added
- Sheep buttons (owner 2026-11-18): "Sheep" marks your living enemy target with the marker you choose (Moon by
  default) and writes "Please sheep: {Moon} Name" to the group chat; "Re-sheep" only writes "Please re-sheep: {Moon}"
  as a reminder (no target needed, nothing marked). Both work in combat, never cast anything, send one line per click
  (1.5 s apart at most) and nothing when solo; test mode only prints. Settings → Sheep: marker and on/off.
- Locking or unlocking the window (••• menu, slash command or settings) now answers with a chat line,
  e.g. "Window locked." (PaTiShared, owner 2026-11-07).
- Theme **Soft Fantasy** (PaTiShared, owner wish 2026-10-19): calm slate blue, grey and violet with a muted
  lavender accent — the fourth choice in the settings and in PaTiSuite.
- Themes (owner wish 2026-10-03): Settings → Window → Theme — Default (the PaTi look as before), WoForever (warm brown, gold/bronze) or Dracula (dark, purple/pink/cyan accents). Colours only; layout, secure buttons and behaviour are unchanged. Saved per character in this addon (`theme`, unknown values → Default); Restore Defaults returns to Default. PaTiSuite can switch all PaTi windows at once.
- Window settings (PaTiShared): panel opacity 30–100 % (default 75 %, the header stays opaque). The window registers
  itself for the optional PaTiSuite control panel, which shows/hides it with this addon's own rules. (Snapping to
  other PaTi windows was tried and removed again: it did not work in the client.)
- MIT license (`LICENSE`, not part of the release zip).
- All eight raid markers plus Clear; marker choice and order in the settings.
- Current target with its marker, group leader/assists and role counts; local note.
- Settings modal (pull buttons, group info, note, lock, language, scale), test mode, saved position (PaTiLeadDB).
- Key bindings for every marker, Clear and Show/Hide in WoW's key binding menu.
- Settings: own "Key bindings" section with a highlighted help note ("ESC > Key Bindings > PaTiLead", fallback
  path via Options) instead of the small grey hint line.
- `/plead settings, test, lock, unlock, reset, debug, version, about, changelog`; English texts, German translation.
- Own icon (owner-provided 2026-10-02, PaTiSuite style: crown over the group with raid markers, red and gold):
  `Media/icon.tga` + `## IconTexture`, platform images in `assets/`.
### Changed
- Diagnostics (hardening 2026-10-02): errors that are caught so the addon keeps running are no longer silent — the debug command shows the last caught error per source (no chat spam, nothing saved).
- **Renamed from PaTiGroup to PaTiLead** (2026-10-02, repository and Git history kept): addon folder, TOC, frames,
  key binding entries and buttons (`PaTiLeadMarker1..8`, `PaTiLeadBindMarker1..8`, `PaTiLeadBindClear`), slash commands
  `/plead` and `/patilead` (`/pg`, `/ptg`, `/patigroup` now belong to the new PaTiGroup). SavedVariables are now
  `PaTiLeadDB`: nothing is taken over from the old `PaTiGroupDB` (pre-release reset, owner decision 2026-10-02) —
  settings, note and key bindings start fresh.
- AddOns list description in English with a German translation (`## Notes-deDE`); README rewritten for players
  (features, installation, first steps, commands, known limitations).
- New PaTiShared look: header with ••• menu instead of the close button, flat buttons.
- Reset All runs the /tm commands as secure macrotext; the character macro PaTiG_Reset is no longer created or edited.
- Collapse/Expand in the ••• menu: only the header stays; saved in PaTiLeadDB.collapsed (old saves: expanded).
  Disabled in combat (the bar holds secure buttons). Restore Defaults expands the bar.
### Fixed
- Hardening: a damaged marker list (duplicates, out-of-range or non-numeric entries) or a non-text note in SavedVariables is replaced instead of reaching the bar buttons (audit 2026-11-08).
- "Reset All" left the last marker (skull) on you when you had none before — or moved the target's marker to you
  (owner 2026-10-06). A single click cannot fix this (the client drops the final "/tm [@player] 0" while it still
  thinks you are unmarked); the button now reads "Click again" until your own marker is gone. Label only, out of
  combat; the secure macro is unchanged.
- "Interface action failed because of an AddOn" in combat (owner 2026-10-03; taint.log: `Bar.lua` Paint →
  `Button:SetEnabled()`): the bar holds secure marker buttons, so WoW blocks `SetEnabled` on its Ready Check and Pull
  buttons in combat. Paint no longer touches them in combat (a click does nothing there anyway); they are updated
  after combat.
- Hardening: a broken SavedVariables save (not a table, a broken schema or scale) no longer breaks the login; only the broken value is replaced, every valid setting (also `false`) stays, and the migration is idempotent (tests/robustness_spec.lua).
- Settings: the first section title showed the key "GENERAL" (no text for it); now "General" / "Allgemein".
- Target marker, names, roles and leader/assist flags are checked for restricted (secret) values before they
  are compared or tested; unreadable values show as "no marker" / "no role".
- Leader/assist detection also accepts the value 1 that older client APIs return (the secret-value fix above
  briefly required exactly true).
### Removed
- Automatic binding of Ctrl + Left click to Quick Skull on login, SaveBindings on login,
  and the removal of an ALT-G binding on login.
- The group icon moved to the new PaTiGroup.
### Known Issues
- Not tested in game yet: marker/clear/reset via secure buttons, key bindings, macrotext support of this client.
