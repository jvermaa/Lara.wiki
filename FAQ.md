# FAQ

This page gives short answers to frequent questions.

Question | Answer
--- | ---
Does data go out of my Mac? | No. Lara uses the network only for the model download and web pages that you ask for. No account and no telemetry.
Which Macs? | Apple silicon, macOS 15+. Full tier: 32 GB. Tested on one M1 Pro only.
Intel Mac? | Not supported.
Is there a download? | Not yet. Build from source ([[Installation]]).
How large? | About 25 GB for all models ([[Models]]).
Why "Vector" in the code? | It is the code name. macOS keeps permissions by bundle id, and a new id resets them.
Why many permissions? | Each permission has one task ([[Permissions]]). Lara operates with fewer.
Will it send or buy by itself? | Only if your command asks. Payments, deletes and Mail sends ask you first. Gap: chat apps ([[Safety Model]]).
How do I stop a command? | Press Esc two times, or **Stop** (⌘.).
Other push-to-talk key? | Set `VECTOR_PTT_KEY` ([[Configuration]]).
Other languages? | English only is tested.
Other model? | Set `VECTOR_MODEL` to a GGUF ([[Models]]).
Type, not speak? | **Type a command…** (⌘T), or `vector run "…"`.
What is Safe mode for? | Tests. Use Full access every day.
Why must the checkout be `app`? | Lara finds its files from `app/`. Or set `VECTOR_SERVER_BIN`, `VECTOR_MMPROJ`, `VECTOR_LOGS` and `VECTOR_TMP`.
How can I help? | Try Lara and report the result, add a scenario to `app/sim/`, or select an issue ([CONTRIBUTING.md](https://github.com/jvermaa/Lara/blob/main/CONTRIBUTING.md)).
