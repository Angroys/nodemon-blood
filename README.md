# nodemon-blood

Runs a command and restarts it when files change. A small macOS tool in the
[Blood](https://github.com/anomalyco/blood) language, based on [nodemon](https://github.com/remy/nodemon), and it reads
the same `nodemon.json`. Blood is pre-alpha, so treat this as an experiment.

> **Not a full copy yet.** This first version does part of what nodemon does. The goal is an exact copy, and the missing parts
> are listed below.

## Build

Needs Blood 0.0.23, Clang 16 or later and macOS 15 on Apple silicon.

```sh
blood build -o nodemon-blood
blood test                                    # unit tests
NODEMON_BLOOD_BIN="$PWD/nodemon-blood" blood test     # also runs the built program
```

## Use

```sh
nodemon-blood server.js                       # node, watching .js .mjs .cjs .json
nodemon-blood app.py                          # python
nodemon-blood -x "make test" -e c,h           # any command
nodemon-blood -w src -i '*.test.js' -d 500ms server.js --port 80
```

Type `rs` and Return to restart; Ctrl-C stops everything, a second Ctrl-C kills it. `nodemon-blood --help` lists the options.

Settings come from the command line, then `nodemon.json` (or `nodemonConfig` in `package.json`), then `~/nodemon.json`:
`watch`, `ignore`, `ignoreRoot`, `ext`, `exec`, `execMap`, `script`, `args`, `env`, `delay` (ms), `signal`, `stdin`,
`restartable`, `runOnChangeOnly`, `exitCrash`, `verbose`, `quiet`, `colours`.

`.git`, `node_modules`, `bower_components`, `coverage`, `.nyc_output`, `.sass-cache` and hidden files are ignored.

## Different from nodemon

- Everything the program started is stopped, including children that left its process group. What outlives the program
  gets SIGTERM after 1 second and SIGKILL after 10; on leaving, at once and after 2 seconds. A daemon that detached
  completely is not found. As in nodemon, a restart waits for as long as the program itself takes to stop.
- Exit code 2 counts as a crash and keeps watching, so a failing `make` does not end it.
- A missing program ends nodemon-blood with code 1, not 0.
- Changed permissions alone do not cause a restart.
- Changes within 30 ms cause one restart. `--delay 0` turns that off.
- Script arguments reach the program as typed; the shell does not expand them again.
- Colours only on a terminal, and not with `NO_COLOR`.

## Missing

Linux and Windows, polling (`--legacy-watch`), `events`, `--dump`, `nodeArgs`, `watchOptions`, use as a Node module,
Node's `fork` channel, extended globs such as `!(a|b)` and `{1..3}`, and changes behind symbolic links inside a watched
folder. If nodemon-blood itself is killed with SIGKILL, the program keeps running.

## Measured

Against nodemon 3.1.14 on Node 26, Apple silicon, medians of 4 runs (8 for restart, 7 for `--version`) on a busy machine,
so timings are approximate.

| | nodemon-blood | nodemon |
|---|---|---|
| Start until the command prints | 19 ms | 153 ms |
| Same, folder with 5,000 files | 16 ms | 107 ms |
| File change until the command prints again | 52 ms | 93 ms |
| `--version` | 10 ms | 79 ms |
| Idle memory (resident), small / 5,000 files | 6.3 / 6.3 MB | 55 / 64 MB |
| Peak memory (resident), small / 5,000 files | 6.4 / 6.4 MB | 56 / 64 MB |
| CPU time while idle for 8 s | below 10 ms | below 10 ms |
| Size | 0.55 MB program | 2.5 MB of packages, plus Node |

## How it works

FSEvents reports changes and one kqueue waits for them together with signals, input and the program's end, so nothing is
polled while idle.

## Licence

MIT, see [LICENSE](LICENSE). The option handling and pattern rules follow nodemon's source, copyright Remy Sharp and
contributors. This is not an official nodemon project.
