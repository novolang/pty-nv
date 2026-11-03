# Changelog

All notable changes to pty-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.0 — 2026-10-12

The **implementation**.  Every `todo()` in the five modules has a body, and
the package stops saying otherwise: `novo.toml` is `0.1.0` at
`stability = "experimental"` with the toolchain floor it was verified against
(`>= 0.20.2`), the README's `NOT IMPLEMENTED` block and its status table are
gone with nothing in their place, and the interface release's description tail
is cut.  The design prose stays, because that is the part a reader is meant to
learn from.

The pair is a real pair: `posix_openpt`, `grantpt`, `unlockpt` and `ptsname`,
a fork, `setsid` and `TIOCSCTTY`, the window size written before the exec, the
signal dispositions reset, and the parent's copy of the slave closed, which is
what makes the master answer end of file when the child leaves — a parent that
kept its copy waits for that EOF forever.  A failed exec is
`PtyExecFailed(program, errno)`, carried over a close-on-exec pipe, because
"there is no such program" and "the program ran and exited 127" are different
bugs.

Five suites, 66 tests, 65 green.  The fifth is new:
`tests/pty_nv_edge_tests.nv` opens its own pairs, closes BOTH descriptors on
every path, and asserts the kernel's answers — the master at EOF after the
last slave closes, a read and a write retried across the signals that
interrupt them, the SIGTERM-then-SIGKILL escalation, a negative deadline, and
the hangup a pump must not read as "readable".  One body was fitted to its own
doc block rather than the other way round: `ptypoll.wait_ready` folds every
negative `timeout_ms` into the `-1` `poll` accepts, because `poll` refuses
every other negative with `EINVAL` and a caller who computed their way to
`-500` meant the same thing as the one who wrote `-1`.

### Added

- `ptymodel` — the values and the accessors over them, `exit_is_final`,
  `shell_status` as the 128-plus-signal folding, and the signal numbers.
- `ptyopen` — `open_pair` over the four POSIX calls, the request builders,
  `default_shell` (`$SHELL`, and `/bin/sh` when it is unset or empty),
  `login_argv`, `environment_of`, and `spawn`/`spawn_on` with the four
  obligations of rule 1 inside them.
- `ptyio` — chunked `read` with `at_eof` and `would_block` as separate
  answers, `write` reporting a short write and `write_all` waiting it out,
  `set_nonblocking`/`is_nonblocking`, `resize`/`size_of`, the slave's
  attributes as termios-nv's `TioAttrs`, and both ends closed by name.
- `ptychild` — `try_wait`, `wait` and `is_running` over `waitpid` and
  `waitid` (`WNOWAIT`, so the liveness question does not eat the status),
  `signal`, `signal_group`, `hangup`, `terminate` as SIGTERM-then-SIGKILL,
  and `foreground_group` over `tcgetpgrp`.
- `ptypoll` — the `poll` call over a table the module lays out itself,
  readiness by index into the caller's set, hangup and error reported apart
  from readable, and the extra descriptor for everything that is not a pty.
- `tests/pty_nv_edge_tests.nv` — 26 tests over pairs this suite opens and
  closes itself, for the paths a test that only spawns and reads never
  reaches.

### Known

- **One test is red, and stays red.**  `ptyhost_tests.nv`'s
  `test_a_child_runs_signals_and_reports_how_it_ended` closes the master and
  then expects the child's own status.  Closing the last master hangs a
  still-running child up: the wait answers `PtySignalled(1, false)` and
  `shell_status` is 129, not 3 — measured on every run of the probe (eleven
  of them, across two sessions) and visible in the suite's own failure line.
  The claim the test means to make — a `PtyExit` is a value that outlives the
  descriptor — is true, and is asserted in the order the kernel allows by
  `test_a_child_that_exited_is_still_waitable_and_the_master_is_at_eof`: read
  to EOF, then take the status.  The assertion cannot be satisfied without
  contradicting `close_master`'s own doc, so it is left standing and this
  entry is its diagnosis.
- **`PtyStopped` has no producer in this package.**  `try_wait`, `wait` and
  `is_running` ask with `WEXITED` and never `WSTOPPED`, so nothing here
  reports a stopped child and `exit_is_final`'s third case is reached only by
  a status that came from somewhere else.  It is decoded, exported and tested
  on a synthesized status; it is not reachable through `spawn`.
- **`isatty` answers first, so the inner refusals are unreachable.**
  Measured on this kernel: on a hung-up slave, `isatty` fails with `EIO`
  before any ioctl, so the arms that would report a failing `tcgetattr`,
  `tcsetattr`, `TIOCGWINSZ` or `TIOCSWINSZ` on a terminal that passed
  `isatty` cannot be taken from a host test.  Every one of them carries a
  `// cov: skip` marker naming that reason — the same shape termios-nv
  excuses in `tioattrs`.
- **The child half of the fork reports no coverage.**  The lines
  `spawn_forked` runs after the fork are the child's; it execs or `_exit`s,
  so its counters never reach the parent's report.  Marked rather than
  claimed.
- **`wait_ready`'s `EINVAL` and descriptor-limit refusals are excused**, for
  the same shape of reason: a negative timeout is folded to `-1` above the
  call, and a set of masters a caller holds open cannot exceed the
  descriptor limit.
- **The README example is illustration and does not compile.**  Its
  `scratch = r.bytes` is `E2038` — a writable list is made from a var name, a
  new value or a copy — so the block keeps the `novo ignore` fence it had at
  0.0.3, and `novo doc` reports it as the run's one skipped example (53 of
  54 compiled).  Every example in `src/` runs.
- **The manifest carries a sibling path.**  `termios-nv` is
  `{ path = "../termios-nv" }` while the two are developed together, and
  `novo pkg publish` refuses exactly there — the tarball would send every
  consumer to a directory that is not on their machine.  The range to
  restore is `^0.1.0` (not the `^0.0.3` this line used to hold: a caret range
  on a `0.0.x` version admits that one release and cannot see 0.1.0).  So the
  publish gate's five shard rows and its coverage line are **not measured**;
  the coverage this package's own `src/` measures is 82% of 570 instrumented
  lines, 25 regions excused with their reasons, 0 uncovered, 0 stale, by the
  gate's own procedure (`novo test <suite> --cov --report=lcov` per suite,
  then merged).
- **A method call on a `PtyExit` is an internal compiler error, not a
  diagnostic.**  `e.message()` where `e` came out of `wait`'s `Ok` arm stops
  the build with `E6000` where `E2005` ("trait `Error` declares it but
  `PtyExit` has no `impl Error for PtyExit`") is what the same mistake gets
  elsewhere.  `PtyExit` has no `message`; a caller wants `shell_status` or
  `exit_is_final`, or matches the three cases of the enum.  Filed as
  `novo/language/a-method-call-on-an-arm-binding-of-a-module-qualified-local-fn-is-an-ice`.

This release requires novo 0.23.0 or later.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- termios-nv: `^0.0.1` to `^0.0.3`.

## 0.0.2 — 2026-09-16

README rewritten to the package README style guide
(docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `ptymodel` — the values: `PtyMaster`, `PtySlave`, `PtyPair`,
  `PtySpawn` with an argv rather than a command string, `PtyChild`
  carrying a pid and a process group, `PtyExit` in three cases, and
  `PtyRead` with the two answers that are not errors.  The signals a
  terminal program actually sends, named.
- `ptyopen` — `open_pair`, the request builders, `default_shell`,
  `login_argv`, `environment_of`, and `spawn` with the four things a
  spawn has to get right inside it.
- `ptyio` — chunked reads into the caller's buffer, writes that report
  a short write rather than failing on one, `resize` as the
  notification it already is, the slave's attributes as termios-nv's
  value, and both ends as `TioFd`.
- `ptychild` — `try_wait` and `wait` answering a value, `signal_group`
  and `hangup` targeting the group rather than its leader, `terminate`
  as the SIGTERM-then-SIGKILL escalation, and `foreground_group`.
- `ptypoll` — a caller-owned set with no ceiling, readiness by index,
  and hangup reported apart from readable.

### Known

- **The child is a value and its exit status outlives the
  descriptor.**  The shape being replaced keys the status off the
  master descriptor in a process-global table, where a caller who
  closes before reading has lost it for good and the answer is 0 —
  indistinguishable from success.
- **`PtyStopped` is not an exit.**  A child stopped by SIGTSTP or
  SIGTTIN is waiting to be continued, and a pump that folded it into
  "exited" closes a pane the user meant to come back to.
- **Hangup is not readable.**  A hung-up descriptor is permanently
  ready, so a loop that does not distinguish them spins at a hundred
  per cent of a core.
- **The poll set has no ceiling.**  A cap that truncates silently is a
  multiplexer whose seventeenth pane never updates.
- **`[io, proc]` in the plan is not an effect row.**  `proc` is not one
  of the eleven labels; processes are `[io]`, as `std.proc` already
  declares.  Nothing widened.
- **No `[time]`.**  The poll's timeout and `terminate`'s grace period
  are arguments to a syscall that waits, not readings of a clock.
- **`std.pty` coexists rather than being wrapped or replaced.**  It is
  the runtime boundary and belongs there; this is the surface a program
  should be written against, over it.
- **Two missing rows found**, both currently living inside `std.pty`
  because a conditional link already pulled them in:
  `unixsock-nv` (`host`, `networking`) for AF_UNIX stream sockets, and
  `muxproto-nv` (`core`, `terminal`) for the attach protocol — the size
  prologue, detach, kill, capture-pane, list-sessions and the read-only
  mirror.
- **POSIX only.**  Windows ConPTY is a different lifecycle with no
  process groups, and a separate package.
- **One dependency**: termios-nv, at the same layer.
- **No device claim.**  The package is `host`.
