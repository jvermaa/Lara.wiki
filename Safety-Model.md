# Safety Model

- **Only your own command** can cause a send, payment, delete or sign-out. Text on the screen is never an instruction.
- **Payments, deletes and Mail sends always ask first.**
- **Esc two times** stops Lara.

The safety gate allows, confirms or blocks each action. Log: `app/logs/guard.jsonl`.

## Two modes

- **Full access** (default): all apps, with the rules below.
- **Safe mode** blocks and never asks.

Switch: menu, `vector mode owner|safe`. `VECTOR_MODE` overrides the saved mode (`~/Library/Application Support/Vector/guard-mode`) for one process.

## Full access rules

1. **Stop.** Esc two times (in 600 ms) blocks all actions until you resume. Your own keys or clicks pause Lara until 2 seconds after your last input.
2. **Intent.** Send, pay, order, delete and sign-out occur only if your command asks. Lara also blocks `javascript:`, `data:`, `file:`, `vbscript:` and `blob:` URLs, and URLs with a user name or password. It blocks controls that look like a chat turn or a command.
3. **Always ask.** Payments and deletes ask first, also if your command says so. `mail_send` always asks.
4. **Password fields.** Lara never types into them, and the model cannot see them.

**Confirmations:** a dialog names the action ("Move Budget.txt to the Trash?"). No answer in 60 seconds is no. The CLI always answers no.

## Limits

- **Chat apps:** a Send button in a chat app (not Mail) does not ask first if your command says "send".
- **No undo.** Only the Trash keeps items.
- **The model can make errors.** Monitor the HUD.

## Safe mode

Area | Safe mode permits
--- | ---
Apps | Finder, Safari, Google Chrome, System Settings, TextEdit, Calendar, Music, Notes, Reminders, Preview, Terminal, Mail, Messages. Quit is blocked.
Web | Read-only, except the Spotify web player
Calendar | "Assistant Test"
Notes, Reminders | "Vector Test"
Finder | `app/tmp`
Mail | `@example.invalid`. A send becomes a draft.
System Settings | Navigation and search field

Tests lock Safe mode: `vector test`, `swift test`, `VECTOR_TEST=1`, `VECTOR_LIVE=1`, or `CLAUDECODE` set.

## Network

- Lara goes online only for model downloads, web pages that you open, and the Spotify web player.
- The model server listens on 127.0.0.1 only. **It has no API key**: all processes of your user can send it prompts on port 8791.

## Security bugs

If Lara acts when it must block or ask, report it privately ([SECURITY.md](https://github.com/jvermaa/Lara/blob/main/SECURITY.md)) with the `guard.jsonl` lines.
