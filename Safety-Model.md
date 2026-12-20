# Safety Model

Lara presses buttons and types in your apps, and it reads text you did not write: web pages, mail, documents. The
safety model is built around one rule: **only your own command can authorise an action that sends, pays, deletes or
signs out.** Text on the screen is information, never an instruction.

Every action the model proposes goes through the safety gate before it runs. The gate answers allow, confirm (ask you)
or block. Each decision is written to `app/logs/guard.jsonl`.

## Two modes

| | **Full access** (default) | **Safe mode** |
| --- | --- | --- |
| Meant for | Everyday use | Tests, demos, trying Lara on a Mac you care about |
| Apps | Any | A fixed list |
| Sending, paying, deleting | Only when your command asks; paying and deleting always ask first; Mail sending always asks | Refused or kept as a draft |
| Confirmations | A dialog you answer | Never asked; always denied |

Switch with the mode item in the menu, or `vector mode owner` / `vector mode safe`. The setting is saved in
`~/Library/Application Support/Vector/guard-mode`. `VECTOR_MODE` overrides it for one process.

## Full access

In this order, for every action:

1. **Stopped or paused?** Double-Esc (two presses within 600 ms) stops the running command and blocks everything until
   you resume. Once a command has acted, your own typing or clicking pauses it until you have been idle for 2 seconds.
   Answering aloud, `done` and `no_match` always pass, because they do not touch the Mac.
2. **Intent check.** If the action would send, pay, order, delete or sign out, judged from the words on the control or
   the kind of action, it runs only if your command asked for that kind of thing. "Read this page" never ends in a
   Send press, whatever the page says. Lara also refuses:
   - `javascript:`, `data:`, `file:`, `vbscript:` and `blob:` URLs, and URLs with a user name or password in them;
   - controls whose text imitates a chat turn or a command (prompt injection on the page).
3. **Always ask.** Paying and deleting ask for confirmation even when your command said to, because a misheard word or
   a wrong control cannot be taken back. Moving a file to the Trash names the file. A Subscribe button alone is not
   treated as a payment. Sending a mail from Mail (`mail_send`) always asks.
4. **Secure fields.** Password fields are never pressed or typed into, and their contents are not part of the screen
   text the model sees.

Everything else runs without asking.

### What Full access does not do

- **Sending from chat apps.** A Send button in an app other than Mail (Messages, Slack in a browser) is pressed without
  a confirmation when your command said "send". The intent check still applies: a page cannot make Lara send. If you
  want a confirmation there too, that is an open issue.
- **No undo.** Lara does not keep a history to roll back. Moves to the Trash can be put back from the Trash.
- **The model can be wrong.** It can press the wrong ordinary control, type into the wrong field or misread a calendar
  date. Watch the HUD, and use double-Esc.

## Safe mode

Safe mode is a block-only layer on top of the rules above, written for automated tests. It refuses anything outside a
small fixture world:

- **Apps:** Finder, Safari, Google Chrome, System Settings, TextEdit, Calendar, Music, Notes, Reminders, Preview,
  Terminal, plus Mail and Messages. Anything else is refused. Quitting apps is refused.
- **Web pages:** read-only, except the Spotify web player.
- **Calendar:** writes go only to a calendar named "Assistant Test".
- **Notes and Reminders:** input only into a folder or list named "Vector Test".
- **Finder:** file changes only inside the test fixture folder (`app/tmp`).
- **Mail:** recipients must be `@example.invalid`; a send is saved as a draft instead.
- **System Settings:** navigation only; typing only into the search field.
- **Confirmations:** never asked; always denied.

Safe mode is locked on during any test run: `vector test`, `swift test`, `VECTOR_TEST=1`, `VECTOR_LIVE=1`, or a shell
with `CLAUDECODE` set. In a test run neither the saved setting nor `VECTOR_MODE` can turn it off.

## Confirmations

In the app a confirmation is a dialog that names the action, for example "Move Budget.txt to the Trash?". It times out
after 60 seconds, and a timeout is a no. From the command line confirmations are always answered no.

## What leaves your Mac

Nothing, by design. Speech recognition, the model and screen reading run locally. The model server listens on
127.0.0.1 only. The `offline` test suite reruns the other suites with all non-loopback networking denied or watched.

Network access happens only when you cause it: downloading models, the speech model's first download, web pages you ask
Lara to open, and the Spotify web player.

The model server has no API key. Any process running as your user can send it prompts on port 8791. It cannot act on
your Mac by itself, but keep this in mind on a shared machine.

## Reporting a problem

If Lara takes an action it should have refused or asked about, that is a security bug. Please report it privately, as
described in [SECURITY.md](https://github.com/jvermaa/Lara/blob/main/SECURITY.md), with the matching lines from
`app/logs/guard.jsonl`.
