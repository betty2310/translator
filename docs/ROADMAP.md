# Roadmap

Status: `[ ]` todo, `[~]` in progress / stubbed, `[x]` done. Update this file as you work.

## M0: Bootstrap
- [x] Design interview, decisions (`docs/DECISIONS.md`)
- [x] XcodeGen project, Makefile, app shell that builds and tests (D14, D20)
- [x] README, MIT license, `.gitignore`, `AGENTS.md`
- [x] CI: tests on PRs, build on `main` (D25)

## M1: Panel
- [x] Background agent: `LSUIElement`, no Dock icon, panel built once at launch (D4)
- [x] Global hotkey Option+D toggles the panel (`KeyboardShortcuts`, D11, D23)
- [x] Raycast-style `NSPanel`: floating, non-activating, centered on the cursor's screen, Liquid Glass (D5, D12)
- [x] Esc / click outside dismisses; previous app keeps focus
- [x] Esc clears the input first; click outside also caught by a global mouse monitor (D5)
- [x] Side-by-side layout with language bar; size remembered (D6, D23)
- [x] Pin mode (Cmd+.): stays open, draggable, always on top (D5, D7)
- [x] Dragged position remembered; snap guides while dragging; Reset in Settings and Cmd+K (D37)

## M2: Engines
- [x] `TranslationEngine` protocol + `EngineRouter` (D3)
- [x] `AppleEngine` (installed models, `TranslationSession`)
- [x] `GoogleCloudEngine` (v3 default, v2 switch; API key header; request/response parsing tested with canned JSON) (D30)
- [x] `DeepLEngine` (free/pro host, code mapping, parsing tested) (D31)
- [x] Auto mode: Google → DeepL → Apple on offline / error / 1.5 s timeout; no key → next engine (D32, D18)
- [x] Translate as you type: 250 ms debounce, cancel in-flight (D10)
- [x] Prefilled selection translates at once, no debounce (D10)
- [x] Engine badge and error states (not configured, pack not downloaded, unsupported pair) (D3, D19)

## M3: Keyboard UX
- [x] Language catalog (Google list, Apple-offline marks) (D19)
- [x] Cmd+P target / Cmd+Shift+P source picker with fuzzy search and 5 recents (D7, D19)
- [x] Cmd+K action panel: copy, paste, swap, speak, pin, open in Google Translate, change engine (D7)
- [x] Enter copies & closes; Cmd+D swaps the pair (D7, D19)
- [x] "Copied to Clipboard" HUD after copy / paste-back (D7)
- [x] Speak source / translation (`AVSpeechSynthesizer`) (D13)
- [x] Remember the last pair; default English → Vietnamese (D9, D19)

## M4: System integration
- [x] Accessibility permission check + prompt (D8)
- [x] Prefill with the selected text (AX, fallback simulated Cmd+C + clipboard restore) (D8, D23)
- [x] AX selection read capped at 0.2 s per call, so a busy app can't stall the hotkey (D4, D8)
- [x] Cmd+Enter paste-back into the previous app; translation stays on the clipboard (D7, D23)

## M5: Settings & delivery
- [x] Settings window: General / Engines / Updates & About (D28)
- [x] Hotkey recorder, launch at login (`SMAppService`), layout option, menu bar toggle (D4, D6, D22)
- [x] Engines tab: mode, Google API key + version + project + Test, DeepL key + Test, Apple language pack download (D30, D31, D18)
- [x] Menu bar icon: Open, Settings, Check for Updates, Quit (D22)
- [x] Sparkle updates from `releases/latest/download/appcast.xml` (D21)
- [x] `release.yml`: self-signed certificate, zip, appcast, GitHub Release (D16, D25)
- [x] App icon
- [x] First release `v0.1.0`
- [x] Dev flavor: "Translator Dev" next to the installed app, DEV markers (D33)
- [x] Owl menu bar icon, with a "d" for dev builds (D34)
- [x] Cat mascot app icon, panel footer and menu bar icon (D34, D38)
- [x] Raycast-style floating footer: mascot left, glass capsule with Copy and Actions right; engine mode in Cmd+K (D40)

## M6: Dictionary
- [x] Dictionary.app entries under the translation for a word or short phrase, from the user's enabled dictionaries, bilingual ones for the pair first (D35)
- [x] Settings → Engines toggle; "Open in Dictionary" action (D35)
- [x] Native rendering of the records' HTML: badges, pronunciation, numbered senses, examples, "Show More" (D35)
- [x] Click a word in a sentence or paragraph to see its dictionary entries (D36)

## M7: History
- [x] Save translations for 30 days; typing more replaces the session's entry (D39)
- [x] "Translation History" in Cmd+K: searchable, virtualized list that replaces the panes; open, copy, delete, clear (D39)

## Later / out of scope for v1
- Favorites (history is D39)
- OCR (translate text in screenshots)
- More engines (LLMs, Google Translation LLM model)
- Alternative translations
- Per-dictionary choice in Settings (D35)
- Responsive layout switch (side by side ↔ stacked by width)
