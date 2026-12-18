# ToneSnap: implementation plan

> Working name. A desktop app (Windows first, macOS later): select text (Vietnamese, English or Japanese) in any
> app → a popup suggests several versions in the chosen language (Vietnamese by default) and tones (concise,
> natural, formal), translated or rewritten → Apply replaces the selection in
> place when the field is editable.
>
> How the built parts behave, rule by rule: [specs/](specs/README.md).

## Decisions

| Topic | Decision |
|---|---|
| Stack | Tauri 2: Rust core (UIA/AX, OCR, clipboard, API calls) + React/TS interface |
| First audience | Individuals and small teams; users bring their own API key |
| Order | Phase 0 → 1 → 2 → 3 (macOS) → 4 (enterprise) → 5 (release) |
| AI (2026-10-18) | Cloud providers only, chosen in Settings with one API key each (Credential Manager): **Gemini** (free tier, default), **Groq** (free tier), **OpenRouter** (free models) and **Claude API** (paid). They share one prompt and one JSON schema; Gemini, Groq and OpenRouter use one OpenAI-compatible client (`llm/openai_compat.rs`). The local Ollama provider was removed (it needed a GPU and a multi-GB model); its benchmark script and the `/prompt-bench` skill were removed too; the reports stay in `bench/` as history. Free tiers may let the provider train on the content: Settings warns about it |
| Claude model | `claude-opus-5-5` at effort `low`; switchable to Sonnet 5.5 / Haiku 4.5 |
| Development process | Harness: `AGENTS.md`, `.claude/rules/`, `scripts/harness/` (quality gates, Rust ⇄ TS contracts, code rules), Claude Code hooks and the `/check` `/feature` `/smoke-test` skills ([details](HARNESS.md)) |
| Agent guide (2026-10-20) | `AGENTS.md` replaces `CLAUDE.md`: Claude Code (v2.1.277 or later) reads it when there is no `CLAUDE.md`, and so do other coding agents. Older Claude Code versions, or a personal `CLAUDE.local.md`, load no project instructions. It is sent with every request, so it holds only what applies everywhere; the Rust and TypeScript rules are path-scoped `.claude/rules/` files that load when a matching file is opened, and the code map is in [HARNESS.md](HARNESS.md#code-map) |
| Repository language | Everything is written in English. Vietnamese appears only in the interface dictionaries (`src/lib/i18n.ts`, `src-tauri/src/i18n.rs`), in Vietnamese test inputs and in recorded model output |
| Code structure (2026-10-07 refactor) | Rust: one module per concern (`session`, `request`, `window`, `trigger`, `tray`, `commands`, `state`); OS calls go through the `platform` facade so macOS (Phase 3) only adds an implementation; provider errors are a typed `llm::Error`. Commands that wait on I/O are async. React: each window is a state hook plus small components; Rust events are subscribed through typed wrappers in `api.ts` |
| Testing (2026-10-08) | Automate everything that can be; test by hand only what depends on other apps, the global hotkey or the mouse hook. Layers: Rust unit and contract tests, provider tests against a local HTTP server, Win32 integration tests on windows the test owns (`--full`), key-press tests on request (`--only=input`), vitest + Testing Library with Tauri's `mockIPC` for the UI. Windows tests are written on Windows, macOS tests on a Mac |
| Code control (2026-10-08) | Tools enforce the code rules: Clippy lints in `Cargo.toml` (a `// SAFETY:` comment on every `unsafe` block, no `dbg!`/`println!`/`todo!`/`panic!`, `#[allow]` with a reason), ESLint (type-aware, React hooks, no unhandled promises), Prettier for TS/CSS/JSON (rustfmt for Rust), LF line endings (`.gitattributes`, `.editorconfig`), and `cargo deny` + `pnpm audit` for vulnerabilities and licenses (permissive plus MPL-2.0). The hooks format each edited file; `check.mjs` runs every tool |
| Settings file | Loaded field by field: a value ToneSnap does not understand resets only that field; a damaged file is moved to `settings.broken.json` (then `-2`, `-3`… so older backups survive); a file that cannot be read right now (locked) is left untouched. Settings opens with a warning until the next save. Saving writes a temporary file and renames it |
| Specifications (2026-10-08) | Implemented behavior is written down in `docs/specs/`, one page per area, each rule with a stable ID (`CAP-07`) and the tests that pin it. This plan keeps decisions and the roadmap; a change in behavior updates its spec in the same change |
| Start with Windows (2026-10-08) | Off until the user ticks it in Settings. Windows keeps the choice (the autostart plugin's `Run` registry entry), so it is not in `settings.json`; Settings reads it on open and changes it on Save. The `ANTHROPIC_API_KEY` environment fallback works only in debug builds, so a developer's key is never billed silently |
| Default trigger (2026-10-18) | `triggerMode` defaults to `icon`: the floating icon shows next to a selection and the hotkey still works. A settings file that already holds a `triggerMode` keeps it; only new installs and fields that fell back to the default change |
| Get Key button (2026-10-19) | The API key card has a *Get Key* button that opens the selected provider's key page in the default browser through `opener:default`. Those pages (`aistudio.google.com`, `console.groq.com`, `console.anthropic.com`) are listed in `BROWSER_LINK_HOSTS` in the harness config, apart from `ALLOWED_HOSTS`: the app sends nothing to them. |
| Target language and modes (2026-10-19) | The popup has two quick controls: the **target language** (`vi` default, `en`, `ja`) and the **mode** (`translate` default: faithful to the meaning and structure; `rewrite`: rephrases freely). Every variant is in the target language whatever language the selection is in; Settings holds the defaults, the popup's choice applies to one session. Tones were cut from six to three (`concise`, `natural`, `formal`). The old "translated from Vietnamese" hint and the Vietnamese letter test went away: the model detects the language |
| Explanations removed (2026-10-19) | The model no longer lists the mistakes in the selection or writes a note per variant, and the `explainLanguage` setting is gone: the explanations made every answer longer and slower. The answer is now only the text of each variant. Nothing was kept for older settings files, because no version with the old shapes was released |
| macOS platform layer (2026-10-21) | `platform/mac/` implements the facade step by step (issue #22). First step: the Accessibility API reads the selection, its context, editability and bounds of the focused element of the frontmost app; the pointer, monitors (work area from `NSScreen`, read on the main thread) and the frontmost app come from Core Graphics and AppKit. Coordinates are points times the scale of their screen, y down from the top of the primary screen. No new crate is compiled: `objc2`, `objc2-foundation`, `objc2-app-kit` and `dispatch2` were already in the lockfile through Tauri, and the Accessibility and Core Foundation calls are declared by hand in `platform/mac/ax.rs` and `cf.rs`. `blockedApps` ignores `.exe`, so the same names block the macOS executable (`1password`). Until the clipboard and OCR steps, a control that does not expose its selection is refused |
| One capture and paste flow (2026-10-22) | `capture.rs` runs the same steps on every platform over the facade (`foreground`, `read_focused`, `copy_selection`, `recognize_text`); a small `Desktop` trait lets unit tests fake the OS, so the capture decisions (password field, blocked app, own window, clipboard and OCR fallbacks) are tested without other apps. `paste_into` lives once in the facade over per-platform primitives (`is_in_front`, `bring_forward`, `send_paste`, the clipboard). The session keeps an opaque `platform::Target` (window handle on Windows, process id on macOS) instead of an `hwnd`. `platform::win` and `platform::mac` are private, so the compiler keeps other code on the facade. `CommandError` lives in `error.rs` |
| Output integrity (2026-10-22) | Only the provider's stop reason (or the OpenAI-style `[DONE]` marker) proves an answer is whole: a stream that closes before it is the `incomplete` error, so a cut-off answer is never offered. Responses that stay silent for 60 s fail as `timeout`; a body that is not the promised JSON is `bad_response`, no longer a network error. Placeholders the model rewrote (`[email 1]`) are still restored; a version that lost a masked value of the selection says which one and is offered for Copy only (AI-53, AI-56, PRV-14, PRV-17, POP-34) |
| Contract rules (2026-10-22) | The harness compares every Rust type, enum and command the UI shares with `src/lib/api.ts` (`shapes`, `enums`, `commands` rules; lists in `scripts/harness/config.mjs`, parsers in `contracts.mjs`). Before, only `Settings` and two enums were compared, and the other types were checked by Rust tests against hand-copied lists |
| Interface design (2026-10-08) | One design system in `src/styles/` (tokens on a 4 px grid, accent taken from the app icon, light and dark), hand-drawn checkbox, radio and switch with a keyboard-only focus ring, a card per tone in the popup, and a Settings window with a sidebar and one section at a time. No new dependency: system font, inline SVG icons. Rules in [specs/ui-design.md](specs/ui-design.md) |
| Open source (2026-10-19) | Public on GitHub as `nhutruong-struct/tonesnap` (named `struct-tonesnap` until 2026-12-18) under the MIT License, starting from a fresh history. `develop` (default) and `master` are protected by rulesets: pull requests only, CI `check` green, squash into `develop`, merge commits into `master` for releases; head branches are deleted after the merge. Contributor process in `CONTRIBUTING.md`, maintainer process in `docs/MAINTAINING.md`; questions and ideas go to GitHub Discussions |
| Contributor style enforcement (2026-10-19) | CI `check` is the gate (same name, so the rulesets did not change) and a fork PR runs the same gates. Added to it: ESLint for `scripts/`, the project rules over every text file in the repository (secrets and English-only now cover `.github/`, `site/`, root docs), a `whitespace` rule (the `.editorconfig` rules for files no formatter touches), a `suppress` rule (`eslint-disable` needs a reason; `prettier-ignore` and `rustfmt::skip` banned), a PR-title check (English, imperative, under 72 characters; run from `ci.yml` on `pull_request` with the `edited` trigger) and failure hints with line annotations. For contributors: `pnpm run fix`, optional `.githooks/` (`pnpm run hooks:install`), style configuration under CODEOWNERS. Markdown stays unformatted on purpose (hand-aligned tables); the Win32 integration tests stay local. Details in [HARNESS.md](HARNESS.md#enforcement-layers) |
| Uninstall cleanup (2026-10-19) | The `.exe` (NSIS) uninstaller deletes the API keys from Credential Manager only when *Delete the application data* is ticked, like the settings and WebView folders, so a plain reinstall keeps them; an update never deletes them. It is an NSIS hook (`src-tauri/windows/hooks.nsh`, `CredDeleteW` by target name, never reading the key), not a cleanup mode in the app binary. Tauri's template already removes the `Run` entry. The `.msi` cleans up nothing beyond its files: the README documents the manual steps instead of adding a WiX custom action |
| Releases (2026-10-20) | Version 1.0.0 is the first public release. Installers (NSIS and MSI) are built only by `.github/workflows/release.yml` on every merge into `master` whose version has no release yet (the publish creates the `v*` tag), with build provenance attestations and SHA-256 checksums, and the release notes come from `CHANGELOG.md`. Not code-signed yet (issue #25): SmartScreen warns on first run |
| Manual dependency updates (2026-11-01) | Dependabot version updates are off: `.github/dependabot.yml` is removed, because the automatic bumps broke checks while the app itself was fine. The maintainer bumps packages by hand in a dedicated PR when needed (docs/MAINTAINING.md). Dependabot alerts and the weekly dependency audit stay, so known vulnerabilities still surface |
| Release PR checklist (2026-10-22) | A pull request into `master` publishes a release, so it uses `.github/PULL_REQUEST_TEMPLATE/release.md`: the README and the website match the changelog, the shipped issues are closed with a comment and **Done** on the Roadmap project, and the Discussions announcement is drafted (posted once the release is published). CI's `check` runs the `release-pr` gate on PRs into `master`: the title must be `Release v` + the version in `tauri.conf.json`, and no box or placeholder may be left. A version is written as its tag everywhere a person reads it: `## [v1.2.0]` in `CHANGELOG.md` (the `harness` gate checks every heading and link), `ToneSnap v1.2.0` as the release title, `ToneSnap v1.2.0 is released` as the announcement, and `ToneSnap_v1.2.0_x64-setup.exe` (`.msi`, `.dmg`, `.app.tar.gz`) as the file names, which `release.yml` and `sign-macos.sh` set because Tauri names its bundles without the `v`. The earlier releases keep their file names (immutable, and the installed apps download them through `latest.json`); their titles, notes and announcements were renamed to match. `package.json`, `Cargo.toml` and `tauri.conf.json` keep the bare semver their tools require. A checklist rather than automation in `release.yml`: closing issues, moving project items and posting need judgement and a token with more rights than the workflow's read-only one. The `/release` skill does the steps with `gh`, asking before each action on GitHub |
| OpenSSF Scorecard (2026-10-19) | Fix what one maintainer can: branches must be up to date before merging, and the redaction is fuzzed with cargo-fuzz (`src-tauri/fuzz/`, `fuzz.yml`, weekly and on PRs that touch it). Branch-Protection (2 approvals, no admin bypass) and Code-Review (approval by someone other than the author) cannot be met alone and are dismissed until a second maintainer joins; SAST and Maintained clear with time. Details in [MAINTAINING.md](MAINTAINING.md#openssf-scorecard) |
| Auto-update (2026-10-19) | The official Tauri updater (`tauri-plugin-updater`, `native-tls` and `system-proxy` features, no rustls), driven from Rust: no JS package, no capability. It reads `latest.json` from the latest GitHub release; installers are signed with minisign in a separate `sign` job of `release.yml` that alone sees the key (a `release` environment secret; public key in `tauri.conf.json`), and a signature must name its version. An MSI install always asks first, because its updates need administrator rights. New allowed hosts: `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`; the requests carry only the version and platform. Setting `updateMode`: `auto` (default; download in the background, install when ToneSnap is idle) or `manual` (announce in the tray and Settings, install on request). 1.0.0 has no updater, so its users install the next version by hand once. Rules in [specs/updates.md](specs/updates.md) |
| Automatic popup (2026-10-22) | Auto mode is Icon mode without the click: the same mouse gestures and vetoes, then a wait of `autoDelayMs` (at least the double-click time after a double click) that any press, scroll or app switch cancels. It reads the selection only through the accessibility API and never sends Ctrl+C / Cmd+C unasked (Ctrl+C interrupts a terminal), and only when that API placed the selection where the gesture ended; otherwise, or for a selection shorter than `autoMinChars`, the icon shows instead. With preview off, selecting is enough to send (privacy PRV-21). Keyboard selections are not seen, since the keyboard is never watched. Failures show no notice. Rules in [specs/trigger.md](specs/trigger.md) TRG-40 to TRG-46 (issue #13) |
| Word through COM (2026-10-22) | Pasting plain text gave the whole selection one formatting, so in Word Apply edits the document in place: a word-level diff (`edits.rs`) replaces only the spans that changed, from the end, in one "ToneSnap" undo record. Word is reached from the focused `_WwG` pane with `AccessibleObjectFromWindow(OBJID_NATIVEOM)`, not `GetActiveObject`, so several Word processes are fine, and with late-bound `IDispatch` calls, so no new crate or feature. The capture's text comes from Word with paragraph marks mapped one to one to `\n`, so offsets stay Word's; fields such as links are mapped around their hidden code so their visible text can be edited in place; selections whose positions still do not map (tables, pictures, hidden text, tracked changes) or that are outside the main text or a column block keep the UI Automation read and the paste. Only plain data is kept between capture and Apply; the text at the offsets is checked again before the first edit. COM runs on dedicated MTA threads with a time limit (1.5 s read, 3 s for Word to start editing), because a call into a hung Word does not return; busy rejections are retried 3 times, and only one call waits on Word at a time. A handshake between Apply and the thread talking to Word means Word never starts editing after Apply has reported failure, and Apply waits for an edit already started. Failures before the first edit paste instead, except a timeout, which reports `apply_failed`. Rules in [specs/capture.md](specs/capture.md) CAP-24 to CAP-26 and [specs/apply-copy.md](specs/apply-copy.md) APL-40 to APL-45 (issue #16) |
| Windows created in setup (2026-10-23) | The Settings and popup windows are `"create": false` in `tauri.conf.json` and built in `setup` after `app.manage(...)`. Tauri builds configured windows before `setup`, and WebView2 pumps messages while it creates a webview, so the Settings page could call `get_settings` before the state existed; the panic aborted the release build at some launches, more often once WebView2's cache made the page load fast. macOS was not affected. Shipped as the patch release v1.2.1. Rule in [specs/app-shell.md](specs/app-shell.md) APP-04 |
| Intro video (2026-10-20) | An 80 s motion-graphics intro with original synthesized music and sound effects. The website shows it in the `#demo` section (`site/media/tonesnap-intro.mp4` and its poster); the README links the poster to that section, because GitHub does not play a video from a repository file. It is made with Remotion, whose license is not open source (free for individuals and small companies) and fails the license policy of `dependency-review.yml`, so the Remotion project is **not** in this repository: the maintainer keeps it locally (`tonesnap-video`) and commits only the rendered files. The popup in the video is redrawn from the app's design tokens, not recorded, and the chat window is made up. Re-render when the popup or the flow changes visibly |

## Architecture

```
Trigger (hotkey / floating icon / automatic popup)
  → Selection + context: UIA → (Word COM / browser extension) → on-device screenshot + OCR → clipboard
  → Safety: skip password fields and blocked apps, redact sensitive data (reversibly)
  → AI call: Gemini | Groq | OpenRouter | Claude API (own key) | enterprise gateway (Phase 4)
  → Popup: one version per tone
  → Apply: refocus the original app → paste through the clipboard → restore the previous clipboard
```

## Context: four layers

1. **UI Automation / AX**: text around the selection, its position, whether the field is editable.
2. **Per-app integrations** (Phase 2): Word COM, a browser extension over native messaging.
3. **On-device screenshot + OCR** (Windows.Media.Ocr / Apple Vision): the image never leaves the machine; only the redacted text is sent.
4. **Image sent to the AI** (Phase 2, off by default): sensitive regions are masked first.

## Data protection

- Nothing is stored by default. User text is never logged.
- Sensitive data is redacted before sending and restored for display: emails, phone numbers, national IDs, card numbers, IPs/URLs, API keys/tokens, and the user's own list of terms.
- Password fields are skipped. Apps can be blocked.
- API keys live in Windows Credential Manager / macOS Keychain.
- A "preview what is sent" mode.
- Selected text is treated strictly as data. The AI only returns JSON in a fixed schema and cannot take any action.
- Enterprise (Phase 4): a self-hosted gateway (SSO, policies, a second redaction pass, quotas, metadata-only logs);
  providers are Claude API (ZDR) / Bedrock / Vertex AI / Foundry / an internal model. Policies are pushed through GPO/Intune/MDM.
  The Fable models require 30-day data retention, so enterprise mode does not offer them.

## Roadmap

| Phase | Scope | Done when |
|---|---|---|
| 0. Technical spike (Windows) | Hotkey → read text (UIA + clipboard) → OCR → popup → stream → Apply. App compatibility table | The app × capability table is filled. First version appears in ≤ 2 s |
| 1. Windows MVP | Tray icon, complete Settings, icon / automatic popup modes (mouse hook), target language and translate / rewrite modes, redaction, a 100-sentence evaluation set | Usable every day in ≥ 80% of the listed apps |
| 2. Richer context | Word COM, browser extension, per-app tones, glossary, encrypted history, image input | Replacing text in Word keeps formatting. Gmail / Google Docs work |
| 3. macOS | AX, NSPanel, Vision OCR, ScreenCaptureKit, permission onboarding, notarization | Parity with Windows |
| 4. Enterprise | Gateway (Docker), SSO, policies, GPO/MDM, security documentation | Internal pilot with 5–10 people |
| 5. Release | Code signing, auto-update, MSI/DMG installers, beta | Public installer available |

## Phase 0 progress

- [x] Tauri 2 skeleton + tray icon + single instance
- [x] Global hotkey (default `Ctrl+Alt+E`; `Ctrl+Alt+Space` is taken by Claude desktop's Quick Entry). Settings shows an error when another app holds the hotkey
- [x] Read the selection with UI Automation (context, position, editability), fall back to Ctrl+C and restore the previous clipboard
- [x] On-device OCR (Windows.Media.Ocr) for context when UIA cannot read the app
- [x] Reversible redaction of sensitive data + unit tests
- [x] Claude call: streaming, JSON output schema, `fallbacks: "default"` for refusals
- [x] Popup: one version per tone, Apply/Copy, keys 1–9 / R / Esc, preview-before-send mode
- [x] Settings: API key (Credential Manager), model, effort, popup trigger, target language and mode, tones, context, privacy, updates
- [x] Bilingual interface, Vietnamese / English (follows Windows by default), including the tray menu
- [x] Use the Windows TLS stack so the app works behind corporate TLS inspection (Netskope, Zscaler…)
- [ ] Fill in the compatibility table below by testing on a real machine
- [x] Add Ollama (local, free) as the default provider, Claude as an option (superseded: removed on 2026-10-18)
- [x] Benchmark 3 small local models and choose qwen3.5:4b (history; no local model any more)
- [x] Replace Ollama with cloud providers: Gemini (default), Groq, OpenRouter, Claude; one API key per provider chosen in Settings
- [ ] Measure quality and latency of the free-tier models (Gemini, Groq, OpenRouter) on the real prompt
- [x] JSON schema pins exactly the requested tones; a reminder line states the output languages (fixes missing versions, untranslated Vietnamese input, explanations in the wrong language)
- [ ] Measure latency of Opus 5.5 / Sonnet 5.5 / Haiku 4.5 (needs an API key)
- [x] Icon mode: selecting text shows the ToneSnap icon next to the pointer (low-level mouse hook + UIA confirmation; the icon is a layered window that never takes focus)
- [x] ToneSnap brand icon for the app, the tray and the floating icon
- [x] Automatic popup on selection: Auto mode reuses the icon's detection, waits `autoDelayMs`, reads only through the accessibility API and falls back to the icon (see Decisions)
- [x] Development harness: quality gates, Rust ⇄ TS contract checks, code rules, hooks, skills; repository converted to English
- [x] Clean-architecture refactor (one module per concern, platform facade, typed errors, async I/O commands) and automated tests: 86 Rust tests (9 Win32 integration, 2 key-press on request), 46 frontend tests
- [x] Fix: a second OCR on a new thread could crash the app after an earlier OCR failed early (the COM apartment was torn down under a cached WinRT factory); the MTA is now kept alive
- [x] Settings survive a damaged settings file (see Decisions)
- [x] "Start ToneSnap when I sign in to Windows" in Settings (see Decisions)
- [x] Interface redesign: design tokens and shared controls, popup cards and key hints, Settings sidebar with row-style cards and switches (55 frontend tests)
- [x] The popup no longer quotes the original selection: the user has just selected it in the other app, and preview mode still shows what will be sent (POP-22)
- [x] Multi-line selections keep their indentation in Chromium apps (Slack): a single UI Automation read moves the spaces that start a line, a paragraph-by-paragraph read keeps them, so ToneSnap reads paragraph by paragraph when the single read lost indentation (CAP-17; no keystroke, no clipboard; confirmed with the hotkey in Slack on 2026-10-08); the prompt keeps indentation ([report](bench/local-models-2026-10-07.md): 11/11 valid, 53/53 Vietnamese explanations)
- [x] The floating icon shows in Google Docs: an empty selection reported by the focused element is believed only when the selection gesture ended inside that element (TRG-21)
- [x] Target language (Vietnamese, English, Japanese) and mode (translate, rewrite) in the popup, defaults in Settings; tones reduced to concise, natural, formal (see Decisions)
- [x] Fix: Apply was offered for selected text on web pages that cannot be edited. A Chromium page or rich-text field has no Value pattern, so editability stayed unknown; the selected text's read-only attribute now tells them apart (CAP-07). Only a probe on Edge's accessibility tree was run; a real selection in Chrome and Slack is still to be checked by hand
- [x] Fixes from the specs review: default tones are the three the local model was benchmarked on; a failed settings write puts the old hotkey back; every way of closing the popup stops its request (Copy and Open Settings used to let it run); the unused `current_session` command is gone
- [x] Settings: the model is a combobox with suggestions (any model name can be typed), and *Get Key* opens the selected provider's key page in the browser (see Decisions; UI-15, SET-04)
- [x] Output quality and structure review (2026-10-22): a stream cut before its stop reason, a stalled response and an unreadable body are errors instead of a finished answer; reworded placeholders are restored and a version that lost one is Copy-only; the harness compares every shared Rust ⇄ TS type, enum and command argument; capture and paste run once over the platform facade (see Decisions)

## Phase 1 progress

- [x] Evaluation set of 100 cases in `scripts/bench-cases.json` (issue #15): chat, email, tickets and code review with mistakes typical of Vietnamese speakers, Vietnamese input with and without diacritics, text that is already fine, multi-line text with spaces and tabs, and fake sensitive data. A `redact.rs` test checks that every `sensitive-` case is redacted and no other case is

## Phase 2 progress

- [x] Word through COM (issue #16): the capture reads the selection, its offsets and its context from Word's object model, and Apply replaces only the words that changed, in one undo step, so the rest keeps its formatting; the paste stays the fallback (CAP-24 to CAP-26, APL-40 to APL-45; see Decisions). Tested against a real invisible Word on request (`cargo test word_tests -- --ignored`). Checked with the hotkey on Word 16 (2026-10-22): a rewrite of a sentence with a bold phrase, and of a paragraph with a bold phrase and a link, kept both and was undone with one Ctrl+Z. The first run found that a link's hidden field code broke the position map, which is now handled (CAP-25). Track Changes and a Word busy with a dialog are covered by the automated tests only

## Phase 3 progress

Tracked in [issue #22](https://github.com/nhutruong-struct/tonesnap/issues/22).

- [x] `platform/mac/` replaces the stub for the pointer, monitors and the foreground app; the selection, context, editability and bounds are read through the Accessibility API (CAP-18 to CAP-23). Checked by hand on TextEdit (2026-10-21): the drag-selected text, its context and editability are read, and the popup shows "Read directly" and "Context: surrounding text"
- [x] Popup as a non-activating `NSPanel`, menu-bar app without a Dock icon, Mac wording and `⌃⌥E` shortcut display (APP-50 to APP-53). Checked by hand on TextEdit with Groq (2026-10-21): Translate gave three Vietnamese versions in about 2 s and Apply put the chosen one over the selection. The popup opens next to the selection without taking the app's focus (TextEdit stays in front and keeps its selection), Esc, the hotkey again and a click elsewhere close it. Over a full-screen app is still to be checked
- [x] Floating icon as a non-activating `NSPanel` with a global mouse monitor and the Accessibility check (TRG-30 to TRG-33); the gesture logic is shared with Windows. Checked by hand on TextEdit (2026-10-21) with a synthetic drag: the icon appears next to the selection and a click on it opens the popup, 4 times out of 4 on a fresh run; one earlier click went through to TextEdit instead, not reproduced
- [x] On-device OCR with Vision, capture with ScreenCaptureKit (CAP-23; needs macOS 14 and the Screen Recording permission). Two crates added for it: `objc2-vision` and `objc2-screen-capture-kit`, plus `objc2-core-foundation` and `objc2-core-graphics` for their types
- [x] Clipboard snapshot and restore (every item and type, transient marker), Cmd+C fallback for the selection, paste with synthetic Cmd+V (CAP-22, APL-30). The clipboard round trip is tested, and an on-request test (`cargo test input_tests -- --ignored`, TextEdit in front with a selection) copies the selection and pastes over it with the clipboard kept
- [x] Permission onboarding: a Permissions section in Settings (status, system prompt, link to System Settings), a notice when Accessibility is missing, Settings opens at startup while it is (SET-70 to SET-72)
- [x] API keys in the Keychain (`keyring` with `apple-native`; a store, replace and delete round trip is tested on a Mac)
- [x] Signing and notarization written: `scripts/release/sign-macos.sh` (Developer ID signature with the hardened runtime, notarization with a notarytool profile or an App Store Connect key, stapling, `.dmg` and update archive), the `release.yml` jobs around it, `darwin-aarch64` in `latest.json`, in-app updates on macOS (UPD-50) and a Mac button on the website. The script was tried on this Mac with a development certificate and no notarization. The first notarized release was 1.2.0 (2026-10-23); Apple took 58 minutes, so the signing job's timeout went from one to three hours
- [x] Fix: the floating icon did not show for a selection in Edge. Edge exposes no page to the Accessibility API, so only the I-beam decides, and it was read only on release, where a drag past the end of a line leaves an arrow. The I-beam at the press now counts too, as on Windows (TRG-31). Still to be checked by hand in Edge and Chrome
- [ ] macOS integration tests

## Phase 5 progress

- [x] Auto-update from the GitHub releases: signed updater artifacts and `latest.json` in `release.yml`, `updateMode` auto (install when idle) or manual (announce, install on request), tray item and Settings section (see Decisions)
- [x] The `.exe` uninstaller deletes the API keys when *Delete the application data* is ticked (see Decisions; APP-41)
- [x] Release PR checklist: README, website, issues, Roadmap project and announcement before a merge into `master`, checked by CI (see Decisions)

## Compatibility table (filled during Phase 0)

| App | Reads selection | Reads context | Knows if editable | Apply | Notes |
|---|---|---|---|---|---|
| Word | ✓ Word COM (CAP-24) | ✓ Word COM (`contextChars` on each side) | Apply offered in the document pane | ✓ edited in place, formatting kept, one Ctrl+Z (APL-40 to APL-42) | Word 16 with the hotkey: bold phrase and link kept, 2026-10-22 |
| Outlook | | | | | |
| Slack | ✓ UIA (indentation kept by the paragraph read, CAP-17) | ✓ UIA (surrounding text) | Apply offered (editable or unknown, not told apart) | ✓ | Message composer, 2026-10-08 |
| Chrome (textarea / contenteditable) | | | | | |
| Edge | | | | | |
| Google Docs (Edge) | ✓ via clipboard (UI Automation sees no selection) | | | ✓ | Floating icon shows (TRG-21), 2026-10-08 |
| Edge / Acrobat PDF | | | | | |
| Notepad | | | | | |
| Teams | | | | | |
