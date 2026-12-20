# FAQ

### Does anything leave my Mac?

No. Speech recognition, the language model and screen reading all run locally, and the model server listens only on
127.0.0.1. Lara uses the network only for things you cause: downloading the models once, and web pages you ask it to
open. There is no account, no telemetry and no API key. See [[Safety Model]].

### Which Macs does it run on?

Apple silicon Macs with macOS 15 or later. The full tier wants 32 GB of memory. It has been measured on one Mac only (M1
Pro, 32 GB, macOS 27.2), so reports from other machines are very welcome.

### Can I run it on an Intel Mac?

Not supported. The speech model runs on the Neural Engine, and the language model needs Metal on Apple silicon to be
fast enough.

### Is there a download, or do I have to build it?

Build from source for now; see [[Installation]]. A signed, notarized download is on the roadmap.

### How big is it?

The full tier downloads about 22 GB (the 35B model and its vision projector); the lite tier 2.7 GB; the speech model
about 460 MB. The default download fetches both tiers, about 25 GB. See [[Models]].

### Why "Lara" here and "Vector" in the code?

Vector is the code name. The modules, the `vector` command, the `VECTOR_*` settings and the bundle id keep it because
macOS keys privacy grants to the bundle id; renaming it would make everyone grant every permission again.

### Why does it need so many permissions?

Because it reads the screen and acts in other apps. Each permission has one job; [[Permissions]] lists them. Lara works
with fewer, and the features that need a missing one say so.

### Will it send an email or buy something by itself?

Only when your own command asked for it, and even then paying, deleting and sending from Mail ask you first. Text on a
web page, in a mail or in a document cannot make it send, pay or delete. One gap: a Send button in a chat app other
than Mail is pressed without a confirmation when your command said "send". See [[Safety Model]].

### How do I stop it in the middle of a command?

Press Esc twice quickly, or choose **Stop** (⌘.) in the menu bar. Touching the keyboard or mouse while it acts also
pauses it.

### Can I change the push-to-talk key?

Yes: set `VECTOR_PTT_KEY`, for example to `f13` or `right_command`. See [[Configuration]].

### Does it understand languages other than English?

The prompt, examples and tests are in English. The speech model (Parakeet TDT 0.6B v3) recognizes several European
languages, but Lara has not been tested with them.

### Can I use a different model?

Set `VECTOR_MODEL` to any GGUF file. The prompt is tuned for Qwen, so other models may choose worse actions. See
[[Models]].

### Can I type instead of speaking?

Yes. **Type a command…** (⌘T) in the menu, or `vector run "…"` from the terminal.

### What is Safe mode for?

Testing. It confines Lara to test calendars, test folders and draft-only mail, and refuses everything else. It is always
on during automated tests. For everyday use, Full access is the intended mode. See [[Safety Model]].

### Why does the checkout have to be called `app`?

Lara finds llama-server, the models and its logs relative to a folder named `app/`. You can point it elsewhere with
`VECTOR_SERVER_BIN`, `VECTOR_MMPROJ`, `VECTOR_LOGS` and `VECTOR_TMP`. Removing this requirement is a good first
contribution.

### How can I help?

Try it on your Mac and report how it went, add a scenario that Lara gets wrong to `app/sim/`, or pick an issue. See
[CONTRIBUTING.md](https://github.com/jvermaa/Lara/blob/main/CONTRIBUTING.md).
