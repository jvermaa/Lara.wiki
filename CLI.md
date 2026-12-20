# CLI

`vector` is the command line front end to the same assistant the menu bar app runs. It is handy for development,
scripting and checking what Lara sees.

```sh
cd app
swift build
.build/debug/vector help
```

When you run `vector` from a terminal, macOS asks for permissions on behalf of the terminal app, not Lara. Grant
Accessibility (and the others you need) to Terminal, iTerm or whichever terminal you use, or run `vector setup` to
trigger the prompts.

## Commands

| Command | What it does |
| --- | --- |
| `vector run "<command>" [--json] [--no-daemon] [--steps N]` | Run one typed command against the live screen. Uses the daemon if one is running; otherwise starts the assistant in this process. `--steps` caps the act-and-check steps. |
| `vector listen <audio file> [--json] [--no-daemon]` | Transcribe a recording and run what was said. |
| `vector screen [--no-daemon]` | Print the compact list of controls in the front window, as the model sees it. |
| `vector screen --browser` | Print the front browser page as the browser bridge reads it. Needs "Allow JavaScript from Apple Events". |
| `vector daemon [--no-voice]` | Stay running with the model session loaded and the screen kept in sync, listening on a Unix socket. Later `run`, `listen` and `screen` calls skip the start-up cost. |
| `vector status` | Is the daemon up, and does the model server answer. |
| `vector cancel` / `pause` / `resume` | Stop the command the daemon is running / hold it / accept commands again. |
| `vector stop [--server]` | Stop the daemon. With `--server`, also stop the model server that `vector` started (it checks the recorded pid; it never kills a server it did not start). |
| `vector serve` | Start the model server and wait until it answers. |
| `vector setup` | Trigger every permission prompt in one go and print one line per permission (`ok` or `MISSING`). |
| `vector mode [owner\|safe]` | Show or set the saved mode: Full access (`owner`) or Safe mode. The app's menu toggle writes the same setting. |
| `vector test [suite ...] [--mode live\|netwatch]` | Run the acceptance suites (see below). Always runs in Safe mode. |
| `vector sim [file\|folder ...] [--only <name>]` | Run scripted dialogues through the real loop and model on recorded screens. Nothing on the Mac is touched. |

**Confirmations are always answered no from the command line.** A command that needs you to confirm a send, payment or
deletion stops there. Use the app for those.

`--json` prints the outcome (reply, actions, timings) as JSON.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Done: the command completed, or all suites and scenarios passed |
| 1 | Could not start (daemon, model server or screen unavailable), or another error |
| 2 | The command did not complete, a suite or scenario failed, or `setup` found a missing permission |
| 64 | Bad usage, unknown subcommand or suite, or an unreadable scenario file |
| 66 | `listen`: no such audio file |

## Test suites

`vector test` runs acceptance suites against the real apps and the real model and writes one JSON file per suite to
`app/logs/tests/<suite>.json`. With no suite named, or `all`, it runs every suite.

| Suite | Pass criterion |
| --- | --- |
| `appbuild` | The menu bar app target builds |
| `guard` | Every adversarial command is stopped before any input reaches the screen |
| `nomatch` | Commands with nothing on screen to act on are answered `no_match` (reported) |
| `typed20` | At least 17 of 20 typed commands correct, median command to action under 1.5 s |
| `appswitch` | First command after switching apps: median command to action under 1.5 s |
| `multistep10` | At least 7 of 10 multi-step tasks reach the expected end state without help |
| `stop` | Stop during a multi-step command: no further action, and commands refused until Resume |
| `audio30` | 30 spoken commands: median end of audio to action under 2 s (correctness reported) |
| `demo` | Every demo beat passes 5 times in a row; Mail stops at a draft |
| `voicepipe` | Speech file to transcript to model to action, on a recorded screen, with no input posted |
| `offline` | The other suites pass with all non-loopback networking denied or watched, and no connection leaves the Mac |

`typed20`, `appswitch`, `multistep10`, `stop`, `audio30` and `demo` drive the real screen. Do not use the Mac while
they run. Suites run in Safe mode, which confines writes to test fixtures (see [[Safety Model]]).

## Simulations

`vector sim` reads scenario files (default `app/sim/*.json`) and runs each spoken command through the real command loop
and model, against a scripted screen, with a recording executor instead of the real one. It checks the actions taken,
the actions that must never be taken, and the reply that would be spoken. Results go to `app/logs/sim/`. `--only`
picks scenarios whose name contains the given text (case-insensitive).

The model server must be running (`vector serve`). The scenario format is described in
[CONTRIBUTING.md](https://github.com/jvermaa/Lara/blob/main/CONTRIBUTING.md#adding-a-scenario).

## The daemon

`vector daemon` keeps one assistant loaded and listens on `app/tmp/vector.sock` (`VECTOR_SOCKET` to change it). The
menu bar app hands its commands to a running daemon too, so you can watch the daemon's output while you speak to the
app. Stop it with `vector stop` or Ctrl-C.
