# Permissions

Lara reads the screen and controls other apps, so macOS asks you to grant several privacy permissions. Each one is
listed below with what Lara uses it for. Lara works with fewer permissions, but the features that depend on a missing
one fail with a message that names it.

## Granting them

The fastest way is **Run setup** in the permissions window, which opens on first launch (or from the menu: **Run setup
(permissions)…**). It triggers every prompt in one go: for Automation it sends each app one harmless, read-only Apple
event, which is what makes macOS ask. Then open **System Settings → Privacy & Security** and switch Lara on where needed.
The window's **Re-check** button refreshes the list.

From the terminal, `vector setup` does the same and prints one line per permission. Permissions requested by `vector`
in Terminal belong to Terminal (or your terminal app), not to Lara.

## The list

| Permission | Where in Privacy & Security | What Lara uses it for | Without it |
| --- | --- | --- | --- |
| **Accessibility** | Accessibility | Read the controls in the window in front, press them, type, scroll and send keys | Lara cannot see or act on apps; nothing works |
| **Input Monitoring** | Input Monitoring | A listen-only keyboard tap for the push-to-talk key and the double-Esc stop, and to notice your own typing so it can pause | No push-to-talk and no double-Esc stop; use the menu instead |
| **Screen Recording** | Screen & System Audio Recording | Screenshots and recordings you ask for, on-device text recognition and vision grounding when the accessibility tree is thin | Those fallbacks and capture commands fail |
| **Microphone** | Microphone | Record while you hold the push-to-talk key. The input is not running otherwise | No voice commands; typed commands still work |
| **Calendars** (full access) | Calendars | Read, add, edit, move and delete events | Calendar commands fail |
| **Contacts** | Contacts | Look up a person's email address when you ask Lara to write to them. Read-only | Use an email address instead of a name |
| **Automation** | Automation, per app | Script Mail, Music, Finder, Safari, Chrome, TextEdit, Notes, Calendar, System Settings and System Events | Commands for that app fall back to clicking, or fail |
| **Speech Recognition** (optional) | Speech Recognition | A fallback recognizer | Parakeet is used; nothing is lost |

### Browser setting: JavaScript from Apple Events

Lara reads and acts on web pages in Safari and Chrome through JavaScript sent by Apple Events. Both browsers keep this
off by default:

- **Safari:** Settings → Advanced → turn on "Show features for web developers". Then Develop → "Allow JavaScript from
  Apple Events".
- **Chrome:** View → Developer → "Allow JavaScript from Apple Events".

Without it, Lara still works on pages through the accessibility tree, more slowly and with fewer page actions.

### Things to know

- **Grants follow the signing identity.** macOS ties each grant to the bundle id (`app.vector.Vector`) and the code
  signature. Build with the same identity every time (see [[Installation]]); an ad hoc build loses its grants on every
  rebuild.
- **Screen Recording asks again.** Recent macOS versions ask you to confirm screen-recording access again from time to
  time. Click Allow to keep the fallbacks working.
- **Home folder named `*.app`.** If the app runs from below a folder whose name ends in `.app`, macOS refuses Automation
  without a dialog (error -1743). The build script installs to `/Users/Shared/Vector` in that case.
- **Lara never changes Contacts**, and the microphone runs only while you hold the key.

## Resetting

To start over, quit Lara and reset its grants:

```sh
tccutil reset All app.vector.Vector
```

Or reset one service at a time:

| Permission | Service name |
| --- | --- |
| Accessibility | `Accessibility` |
| Input Monitoring | `ListenEvent` |
| Screen Recording | `ScreenCapture` |
| Microphone | `Microphone` |
| Calendars | `Calendar` |
| Contacts | `AddressBook` |
| Automation | `AppleEvents` |
| Speech Recognition | `SpeechRecognition` |

```sh
tccutil reset ScreenCapture app.vector.Vector
```

Then open Lara and run setup again. If a switch in System Settings stays on but Lara still reports the permission
missing, remove Lara from that list with the minus button, rebuild with your usual identity, and grant it again.
