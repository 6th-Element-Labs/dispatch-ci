# Dispatch design guide

Status: approved for release with the compact folder rail as default. This is the current presentation guide. Older feature specifications remain implementation history; this guide takes precedence for presentation decisions.

## Purpose

Keep email visually primary while the user works with the real Codex harness beside it. Use Apple interaction guidance and existing Tabler controls. Do not introduce a second agent experience or simulate provider outcomes in the working client.

## Navigation

The leading sidebar contains mailboxes only. It defaults to the compact icon-and-label rail. The adjacent toolbar menu selects Compact or Expanded; the sidebar button toggles visibility. Hidden state and the last visible style persist. Expanded mode renders compactly below 1000 pixels and returns to expanded when space is available. A toolbar button shows or hides it; the folder menu remains available when space is limited. Messages, reader and Codex remain independently adjustable, with at least one visible. Mailboxes do not compete with recovery, send history or download utilities for navigation space.

Compact message rows are the default. They retain sender, subject, time, account, unread state and attachment indicators. The density button restores avatars and previews. Grounded AI search excerpts remain visible in either density. Density and sidebar choices persist in this browser.

## Appearance

Dispatch follows the macOS appearance by default. In Dispatch.app, View → Appearance offers System, Light, and Dark; the choice persists in the web client and the shell mirrors it in the menu and the native window theme. The browser build follows the OS. Dark uses neutral near-black greys with hairline borders and the macOS blue accent (`services/web/src/dark.css` retunes the Tabler tokens); do not reintroduce tinted greys. Mail follows the theme. In dark mode the renderer rewrites inline colours the way Apple Mail does (`services/web/src/mail-colors.ts`): near-black and grey text inherits the theme colour, dark saturated colours are lightened until they read, light backgrounds are dropped. Only real layouts (coloured backgrounds, background images, three or more images) keep a light surface, and every message header has a Show in light / Show in dark switch for the cases the rule gets wrong.

## Reading and writing

Use a clear 18px subject, 14px message content, 13px controls and 12px supporting information. Keep the title above actions. Reserve stronger colour for selection and intentional actions. The thread and composer are the only main content surfaces that need cards.

Replies keep the original thread above one rich editor. The thread and draft content
scroll independently. Send, Attach, formatting, pop-out and Minimize stay in the
draft's top toolbar; long messages and attachment lists never scroll those actions
away. Formatting is disclosed with Aa, and Cc/Bcc appear when used. Quoted history
is folded in the editor, remains in the outgoing message, and can be expanded and
edited. There is no second rendered Preview. Minimize keeps an explicit Unsent
draft and Resume draft control, preserves all edits, and gives the reader its space
back. New messages use the same composer without an empty thread above them.

Attachments stay grouped in their conversation. Existing file identities, native open behavior and all-thread attachment disclosure are preserved. Sent messages offer an inline Sent details disclosure that reads the actual mail-owned receipt or verifies the provider's sent record. Receipt details must never be inferred from a draft or fabricated by the UI.

Recovery is a conditional notice near the message list. Restore remains a focused task. Send history and downloaded-mail settings open nonmodal panels from Mail activity so the reader remains usable. Close and Escape dismiss these panels and return focus to their entry point.

## Codex

Use subdued neutral user bubbles and flat assistant responses. Healthy connection state can stay quiet. Work, connection problems and requests for attention have visible text, without requiring the user to interpret a coloured dot. Retain the configured model, reasoning controls and existing full Codex tool surface.

## Current scope

The wireframe's proposed-revision diff and Quick Look were exploration examples. This release retains the current editor revision workflow and native file-opening behavior; it does not ship new editing or file APIs. Test and approve those interaction changes separately if desired.

## References

- [Apple: designing for macOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos)
- [Apple: sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars)
- [Apple: toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars)
- [Apple: modality](https://developer.apple.com/design/human-interface-guidelines/modality)

## Local preview

Keep the installed Dispatch app running. In this worktree, run:

```sh
DISPATCH_LOCAL_PREVIEW=1 npm --prefix services/web run dev -- --port 8414 --strictPort
```

Open `http://127.0.0.1:8414`. The development-only Vite proxy uses the installed mail and agent services at ports 8411 and 8412. It starts no service, reads no private database and adds no credentials. Mail actions in this preview are real; use synthetic fixtures for automated sends and destructive-operation tests. This origin has its own presentation preferences and local editor recovery storage.

Normal builds and automated tests keep the existing direct service addresses. Opening the local preview does not change the installed app.

### Inbox layout trial

Use [the inbox trial](http://127.0.0.1:8414/?layout=inbox) to try the redesigned main window. The plain [local URL](http://127.0.0.1:8414/) opens the existing layout. Both use the running Dispatch services, including the work service on port 8413. Keep the installed app open. Mail actions in this browser affect the connected accounts.

The top row filters by account. The sidebar button toggles folders. On narrow desktop windows Codex takes the folder column's space. Close Codex to restore the folders. The button beside the list title changes row density. Use **C** to compose when the browser reserves **⌘N**.

Stars and the three colored labels are stored in this browser under the account and thread ID. They do not change Gmail. Starred, label and attachment views filter the current mailbox. Use **Find more in this mailbox** to continue through the index. The subject area and the menu retain printing, thread attachments and cross-thread work. In the reader, **Suggest replies** asks Codex for text in chat. The top Send button uses the regular Dispatch outbox. Separate pop-out windows retain their existing layout.

## Web pages

Mail links must never replace the workbench. A separate web window has permanent Dispatch-owned navigation, a readable current host and an explicit Return to Mail action. The website cannot draw over or remove these controls. Standard window close and keyboard commands work. Returning preserves the selected email and any unsaved draft; it does not reload mail. Use a real child webview for websites, because many sites reject iframe embedding.

## EA and To-dos rail extension

The approved work wireframe extends the mail rail with EA and To-dos above Inbox.
Both use the existing list, reading and Codex panes. Task details show quiet status,
owner/date, source trail and direct actions; contact/topic chats remain scoped.
Suggestions are separate from explicit commitments. Review progress stays within
work views, without adding mail popups. See `docs/EA_TODOS.md`.
