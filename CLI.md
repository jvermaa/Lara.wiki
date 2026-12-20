# CLI

This page tells you how to use `vector`, the command line tool of Lara.

```sh
cd app && swift build
.build/debug/vector help
```

- **Permissions** go to your terminal app, not to Lara. Use `vector setup`.
- **Confirmations:** always no. Use the app for a send, payment or delete.
- `--json` prints the reply, actions and timings as JSON.

## Commands

Command | What it does
--- | ---
`vector run "<command>" [--json] [--no-daemon] [--steps N]` | Do one typed command. `--steps` sets a step limit.
`vector listen <audio file> [--json] [--no-daemon]` | Do the command in an audio file.
`vector screen [--no-daemon]` | Print the front window as the model sees it.
`vector screen --browser` | Print the front browser page.
`vector daemon [--no-voice]` | Keep Lara loaded for faster commands.
`vector status` | Show the daemon and model server status.
`vector cancel` / `pause` / `resume` | Stop, hold or continue the daemon's command.
`vector stop [--server]` | Stop the daemon. `--server` also stops a model server that `vector` started.
`vector serve` | Start the model server.
`vector setup` | Show all permission prompts, with `ok` or `MISSING` for each.
`vector mode [owner\|safe]` | Show or set Full access (`owner`) or Safe mode.
`vector test [suite ...] [--mode live\|netwatch]` | Do the test suites, always in Safe mode.
`vector sim [file\|folder ...] [--only <name>]` | Do scripted dialogues on recorded screens.

## Exit codes

Code | Result
--- | ---
0 | Done, or all tests passed
1 | Cannot start, or other error
2 | Not complete, a test failed, or `setup` found a missing permission
64 | Incorrect usage or a bad scenario file
66 | `listen`: no such audio file

## Test suites

`vector test` uses the real apps and model. It writes `app/logs/tests/<suite>.json`. No name, or `all`, does all.

**CAUTION:** Do not use the Mac during `typed20`, `appswitch`, `multistep10`, `stop`, `audio30` and `demo`. These suites operate the real screen.

Suites: `appbuild`, `guard`, `nomatch`, `typed20`, `appswitch`, `multistep10`, `stop`, `audio30`, `demo`, `voicepipe` and `offline`. `offline` does the other suites with no connection out of the Mac.

## Simulations

- `vector sim` uses the real model on scripted screens (`app/sim/*.json`), but does not do the actions.
- Results go to `app/logs/sim/`. `--only` selects scenarios by name.
- Start `vector serve` first. Format: [CONTRIBUTING.md](https://github.com/jvermaa/Lara/blob/main/CONTRIBUTING.md#adding-a-scenario).

## The daemon

- `vector daemon` listens on `app/tmp/vector.sock` (`VECTOR_SOCKET`).
- The menu bar app also sends its commands to the daemon.
- Stop: `vector stop` or Ctrl-C.
