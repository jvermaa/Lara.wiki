# Permissions

This page tells you which macOS permissions Lara uses, and why.

## Grant them

1. Click **Run setup** in the permissions window (at first launch, or from the menu).
2. In **System Settings → Privacy & Security**, set Lara to on for each permission.
3. Click **Re-check**.

`vector setup` does the same, but the grants go to the terminal app.

## The list

Permission | Lara uses it to | Without it | Reset name
--- | --- | --- | ---
**Accessibility** | Read and act in the front window | Lara cannot operate | `Accessibility`
**Input Monitoring** | Monitor Right Option, Esc and your keys | No push-to-talk or Esc stop | `ListenEvent`
**Screen Recording** ("Screen & System Audio Recording") | Screen captures, text recognition, vision | These fail | `ScreenCapture`
**Microphone** | Record while you hold Right Option | Typed commands only | `Microphone`
**Calendars** (full access) | Read, add, change and delete events | No calendar | `Calendar`
**Contacts** (read-only) | Find email addresses | Say the address | `AddressBook`
**Automation** (each app) | Control Mail, Music, Finder, Safari, Chrome, TextEdit, Notes, Calendar, System Settings, System Events | Lara clicks or fails | `AppleEvents`
**Speech Recognition** (optional) | A fallback recognizer | No loss | `SpeechRecognition`

## Browser setting

For web pages, set "Allow JavaScript from Apple Events" to on:

- **Safari:** Settings → Advanced → "Show features for web developers". Then use the Develop menu.
- **Chrome:** View → Developer.

Without it, Lara has fewer page actions.

## Facts

- **Use the same signing identity.** Ad hoc builds lose their grants.
- **Screen Recording asks again** from time to time. Click Allow.
- **Below a `*.app` folder**, macOS refuses Automation with no dialog (error -1743). See [[Installation]].

## Reset

1. Quit Lara.
2. Reset all grants: `tccutil reset All app.vector.Vector`. Or reset one service: `tccutil reset ScreenCapture app.vector.Vector`.
3. Open Lara.
4. Click **Run setup**.

If Lara says that a permission is missing, see [[Troubleshooting]].
