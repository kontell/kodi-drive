---
name: kodi-freeze-diagnosis
description: >
  Work out why Kodi froze, hung, or stopped responding — including getting native
  backtraces off an unrooted Android TV box. Use when the UI is unresponsive, Kodi
  will not quit, playback will not stop, or everything went slow with no error.
  Covers separating a C++ hang from a Python one, spotting GIL starvation, and the
  log signature that predicts a whole-UI freeze an hour before it happens.
license: CC-BY-SA-4.0
metadata:
  category: diagnosis
  verified-kodi: "23.0-ALPHA1, 22.0-RC1 Piers, 22.0-BETA1 Piers, 21.3 Omega"
  verified-platform: "Android TV, Linux x86_64, Linux Flatpak"
  verified-date: "2026-12-02"
  verified-method: "observed"
---

# Diagnosing a frozen Kodi

A freeze is the hardest Kodi failure to work backwards from, because the log
usually keeps ticking. Background `CThread`s and Python services carry on writing
lines while the UI is dead, so **"the log looks alive" tells you nothing**.

Start by deciding which half is stuck.

## Is it C++ or Python?

These have completely different causes and completely different evidence.

**One grep separates them.** Count Python add-on log lines either side of the
suspected moment. In one case that ran **933 lines before, 0 after** — a
Python-wide freeze, with C++ entirely unaffected.

```sh
kodi-logtail grep '^\S+ \S+ .*(JELLYFIN|\[.*\])' | wc -l
```

| Python lines stop, C++ continues | a Python-side deadlock — often the GIL |
| C++ work stops, Python continues | a C++ hang — job system, a lock, a wait loop |
| Both stop | the app thread, or the process is gone |

**Every thread going silent at the same moment, with I/O wait high, means
storage is blocking the log itself.** Kodi flushes each log line with a
`write()` under one mutex, so a write that blocks stops every thread that logs.
With debug logging on, that is everything. Check `Dirty` and `Writeback` in
`/proc/meminfo` and the iowait column of `/proc/stat` across the gap. The usual
source is an add-on writing a large file; the mechanism and the fix are in
[`kodi-performance`](../kodi-performance/SKILL.md#a-large-file-write-stalls-all-of-kodi-through-its-log).
Observed on an Android TV: 10 s with no line from any thread while 120 MB of an
add-on's download drained to flash.

An add-on whose logging is error-only proves nothing by its silence. **Anchor the
timing on a line that fires unconditionally on a fixed cadence** — a poll loop, a
periodic sync — so absence is meaningful.

## GIL starvation has a specific signature

If Python is stuck, check context switches rather than CPU:

```sh
grep voluntary_ctxt_switches /proc/<pid>/task/*/status
```

**Roughly 193 voluntary context switches per second across every Python thread is
GIL starvation**, not idle polling. The number is not arbitrary: CPython's default
`sys.setswitchinterval()` is 0.005 s, and 1/0.005 = 200. Threads waiting on the
GIL wake at that interval, fail to acquire, and sleep again.

The thread actually holding it is the one burning real CPU. One add-on's service
held the GIL and froze every other Python add-on on the box — and Kodi could not
shut down, because stopping a Python service requires the GIL.

**Sample CPU over minutes, not seconds.** A 61-second window read 91% where the
13-minute average was 24%. The short sample suggested a runaway spin and sent the
analysis the wrong way.

## A Python call during an add-on's stop

A Kodi that froze while some add-on was being disabled or updated, with an
add-on's thread inside `xbmc.Player().pause()`, is the deadlock that
[`kodi-addon-lifecycle`](../kodi-addon-lifecycle/SKILL.md#playerpause-during-a-stop-freezes-kodi-for-good)
explains. An info label request gets no answer. Three threads give it away in
`thread apply all bt`, trimmed here from a headless Kodi 22 build with line
numbers; the Flatpak 22.0-RC1 shows the same frames without them:

```
Thread 1 "kodi.bin"
#6  CScriptInvocationManager::Process  at ScriptInvocationManager.cpp:41
#7  CApplication::Process              at Application.cpp:2407
#8  CApplication::Run
Thread "JobWorker"
#4  take_gil ()                        libpython3.13.so.1.0
#5  PyEval_RestoreThread ()            libpython3.13.so.1.0
#6  CPythonInvoker::stop               at PythonInvoker.cpp:541
#8  CScriptInvocationManager::Stop     at ScriptInvocationManager.cpp:339
#9  ADDON::CServiceAddonManager::Stop  at Service.cpp:128
Thread "<the add-on's Python thread>"
#9  KODI::MESSAGING::CApplicationMessenger::SendMsg  at ApplicationMessenger.cpp:143
#11 XBMCAddon::xbmc::Player::pause
#12 PythonBindings::xbmc_XBMCAddon_xbmc_Player_pause
```

The app thread waits for the script manager's lock, the job worker holds the
lock and waits for the GIL, and the Python thread holds the GIL and waits for
the app thread. The add-on being stopped need not be the one that paused.

## Native backtraces on an unrooted Android TV box

This is possible, and it is the single most useful technique here. It was
initially recorded as impossible, which cost a whole investigation.

```sh
adb bugreport br.zip
unzip -o br.zip -d br
# then find the section: "------ VM TRACES JUST NOW ------"
```

`dumpstate` runs privileged and SIGQUITs every Java process, so that section
carries full **native** backtraces for every Kodi thread — 84 of them in the
observed case — symbolised for exported functions in `libkodi.so`.

The obvious routes do not work: `kill -3` from `adb shell` fails with *Operation
not permitted*, and `/data/anr/*` is `0600 system`.

**Caveat:** static and inlined functions render as `(???)`. That is enough to
block some questions — in the case above it prevented identifying which lock a
wedged thread was waiting on.

**Pull logcat immediately.** Its main ring buffer is *minutes* deep under D-pad
input spam, not hours. And turn Kodi's debug logging on *before* reproducing, or
you lose the `CServiceAddonManager: stopping <addon>` lines that name the
blocking add-on.

One Android shell trap: **Android uses mksh, where `r` is a reserved alias**
(`fc -e -`). Do not name a helper function `r`.

## Native backtraces from a Flatpak Kodi

Three things get in the way, in this order.

**The crashlog is empty of what you want.** A Flatpak build ships without gdb,
so `kodi_crashlog-*.log` contains `gdb not installed, can't get stack trace.`
and nothing else but the log. Go to the core dump on the host instead:

```sh
coredumpctl list --since '-30 min'
coredumpctl dump <PID> --output=core.kodi
```

**Offline gdb resolves nothing.** Loading that core with the host's gdb walks
the *host's* libc, which is not the one inside the sandbox, and the unwind dies
in `?? ()` after a frame or two. `--solib-search-path` at the runtime does not
rescue it either, because the whole tree has to match.

**Attach live, with the sandbox as the sysroot.** `/proc/<PID>/root` is the
process's own filesystem view, so gdb finds the exact libraries it was built
against:

```sh
gdb -p <PID> -ex 'set sysroot /proc/<PID>/root' -ex 'thread apply all bt' -batch
```

That is what turns an unusable stack into a readable one. Measured on a hung
Kodi 22 beta: `?? ()` at every frame before, and after —

```
Thread 1 (LWP 1312086 "kodi.bin"):
#3  __pthread_clockjoin_ex ()  libc.so.6
#4  MHD_stop_daemon ()         libmicrohttpd.so.12
```

The binary is still stripped, so expect shared-library symbols and Kodi's
exported ones only; static and inlined functions stay `?? ()`, as they do on
Android. That is usually enough, because the frame you need is the one calling
into a library.

**Take the backtrace before killing anything.** A live attach is the only route
that works here, so a hang that has already been force-stopped cannot be
diagnosed this way.

## The signature that predicts a whole-UI freeze

On Kodi 22 beta, `CJobManager` can die silently and the UI freezes **up to an
hour later**, when something finally waits on a job. The evidence is in the log
long before any symptom:

> **Four `Thread JobWorker terminating (autodelete)` lines with one worker
> unaccounted for, and no `JobWorker start` afterwards.**

```sh
kodi-logtail grep 'JobWorker (start|terminating)'
```

Once that pattern appears, a freeze is guaranteed at the next operation that
waits on a job — most often stopping playback, because `CVideoPlayer`'s
destructor ends in a sleep loop waiting for its event queue to drain.

Corroborating markers, all of which simply stop:

| Marker | Meaning |
|---|---|
| `DoWork - took ...ms to load` | texture jobs, gone |
| `CApplicationPlayerCallback::OnAVStarted` | playback callbacks, gone |

Playback still *starts* and plays after the job manager dies — only the callbacks
are missing. So "video plays fine" does not rule this out.

See [`kodi-known-defects`](../kodi-known-defects/SKILL.md) for the mechanism and
its upstream status. Recovery is a force-stop; nothing else clears it.

## What fails silently

- The log keeps ticking during a total UI freeze, because background threads are
  not job workers.
- When storage blocks the log, the opposite holds: every thread falls silent
  at once, and the gap is the only evidence.
- The job manager dies with **no error line at all** — only an absence.
- A short CPU sample can read 4x the true average and invent a runaway spin.
- An error-only add-on log proves nothing by being quiet.
- A Flatpak crashlog reports `gdb not installed` and looks like the crash
  produced no backtrace at all, when the core dump is sitting in
  `coredumpctl`.
- A freeze that starts when an add-on is disabled or updated is blamed on that
  add-on, when the thread that holds the GIL can belong to another one.

## Open questions

- The 193/s GIL figure follows from CPython's default switch interval, so an
  add-on that calls `sys.setswitchinterval()` would shift it. Not observed in
  practice, but worth knowing before treating the number as fixed.
- Whether the `VM TRACES JUST NOW` route works on all Android TV vendors, or
  depends on the OEM's `dumpstate`, has been confirmed on only one device.

## See also

- [`kodi-logs`](../kodi-logs/SKILL.md) — capturing the evidence, and crashlogs
- [`kodi-known-defects`](../kodi-known-defects/SKILL.md) — the CJobManager bug
- [`kodi-process-control`](../kodi-process-control/SKILL.md) — force-stopping and
  restarting cleanly
- [`kodi-adb`](../kodi-adb/SKILL.md) — the Android tooling this leans on
- [`kodi-addon-lifecycle`](../kodi-addon-lifecycle/SKILL.md) — why the GUI waits
  for every add-on's stop, and the Python calls that freeze Kodi during one
