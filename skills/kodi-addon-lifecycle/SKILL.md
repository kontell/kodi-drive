---
name: kodi-addon-lifecycle
description: >
  Survive being started, stopped, updated and superseded. Use when writing or
  debugging a Kodi service add-on, when Kodi will not quit, when settings writes
  vanish, when an add-on update leaves two generations running at once, or when
  Kodi freezes or a dialog lingers while an add-on is disabled or updated. Covers
  what abortRequested actually means, why Kodi's five-second kill is not a kill,
  the window where xbmcaddon.Addon() raises, why the GUI waits for every
  add-on's stop, and the Python calls that freeze Kodi during one.
license: CC-BY-SA-4.0
metadata:
  category: python-addon
  verified-kodi: "21.3 Omega, 22.0-BETA Piers, 22.0-RC1 Piers, 23.0-ALPHA"
  verified-platform: "Linux x86_64, Linux Flatpak, Android TV"
  verified-date: "2026-12-02"
  verified-method: "observed"
---

# The add-on lifecycle

A Kodi service does not get a clean start and a clean stop. It gets bounced,
updated over, superseded, and asked to stop in ways that do not guarantee it
ever does.

## `abortRequested` means Kodi is shutting down

It does **not** mean "this add-on is being bounced". It is raised on Kodi exit, on
a profile switch, and on an add-on bounce — but you cannot use it to distinguish
them, and treating it as a bounce signal is wrong.

Fold `Monitor.abortRequested()` into every abort predicate you have, because it
is raised **before** your `_shutdown` runs.

## "script didn't stop in 5 seconds" is not a kill

Kodi logs `script didn't stop in 5 seconds - let's kill it`, and then does not
kill it. It raises `abortRequested` and waits.

Kodi will not finalise a script while a thread that script created is still
alive — you will see `waiting on thread <id>`. Meanwhile your replacement has
already started, so **two object graphs and two sets of database connections run
side by side** for the rest of the old one's retry ladder.

## A stop flag in a window property does not reach orphan threads

This one looks fixed when it is not. A window property is shared across
generations, so the **replacement service lowers the flag about ten seconds into
the old one's teardown** — and the orphan's next retry check reads "carry on".

Measured, A/B, same shutdown path:

| Stop mechanism | Time to actually stop |
|---|---|
| Window property | **124 s** |
| Generation-owned `threading.Event` | **29 s** |

Two fixes that look identical in a diff; one does nothing. Own your stop flag in
the generation that created the threads.

A related failure: one stuck teardown left a shared "stop" property raised
forever, so **every later library thread exited at its first guard until Kodi was
restarted** — one warning line, no dialog, no retry.

## Two service generations overlap during an update

An add-on update raises `abortRequested` on the running service and starts its
replacement **without waiting for the old one to finish**. Measured overlap: about
ten seconds.

Consequences worth designing for:

- Window properties are shared across generations, so the outgoing service's
  teardown writes land on the live one.
- A teardown must check whether it has been **superseded** before writing shared
  state.
- Re-assert state on a tick rather than trusting an edge — no fix you ship can
  reach an *older* build's teardown retroactively.

## `xbmcaddon.Addon()` raises during an update

Kodi unloads an add-on before replacing any of its files
(`CAddonInstallJob::DoWork`) while every thread that add-on started keeps
running. For that window the constructor raises
`RuntimeError: Unknown addon id`.

A routine repository update opens this window as readily as a manual reinstall.

Three corollaries:

- **An empty setting read is ambiguous** — "store unavailable" and "user cleared
  it" look identical. Use a load canary.
- **A setting write in that window is silently dropped.**
- Read a whole record off **one** `Addon` object rather than making N
  `getSetting` calls, so you cannot straddle the window mid-read. It is also
  faster: each construction costs ~2.9 ms.

The same failure has a worse shape if it lands inside an exception handler. A
settings read that raised inside a `log()` call inside a service loop's own
`except` block killed the loop before it closed its window — and **a registered
window with no owner pins the whole UI**, recoverable only by restarting Kodi.

## Shutdown paths that wedge Kodi

- **`ThreadPoolExecutor.shutdown(wait=True)` waits forever** if a consumer
  abandoned a generator whose workers block on a semaphore only that consumer
  releases. Symptom: Kodi freezes on quit. A `finally` must cancel pending work
  and drain the semaphore.
- **HTTP retry ladders outlive the budget.** A default 3 retries with a 6 s
  connect timeout held a stopping thread for 125 s against a ~147 s budget.
  Fold the abort predicate into the retry loop.
- **A bare blocking `put` on a full queue** is how a slow writer becomes a Kodi
  that will not quit. Poll with a timeout and honour the stop flag.
- A stalled call **inside a held lock** parks every other thread on a bare
  `acquire()`, so the stack you need is not the one that looks busy.

## Every add-on's stop holds Kodi's app thread

Kodi stops a service when its add-on is disabled or updated, on a job worker
(`CServiceAddonManager::Stop`, `xbmc/addons/Service.cpp:128` at `22.0rc2-Piers`,
reached from the disable's event job and from the install job's `UnloadAddon`,
`AddonInstaller.cpp:830`). `CScriptInvocationManager::Stop` holds the script
manager's lock while `CPythonInvoker::stop` waits for the script to end, up to
five seconds whatever `wait` says (`ScriptInvocationManager.cpp:334-339`,
`PythonInvoker.cpp:511-530`). The app thread takes the same lock on every frame
(`CScriptInvocationManager::Process`, `ScriptInvocationManager.cpp:41`, called
from `CApplication::Process`, `Application.cpp:2426`), before it runs any
message.

So **for as long as any add-on's script takes to stop, Kodi's app thread
waits**: no frame is drawn, no info label answers and no builtin runs.
`JSONRPC.Ping`, which needs no app thread, still answers. Measured with a probe
service that takes 4 s to end after the abort, disabled over JSON-RPC while a
client asked for `System.CurrentWindow` every 50 ms:

| | Kodi 22 beta | Kodi 22.0-RC1, Flatpak | Kodi 23 alpha |
|---|---|---|---|
| longest info label wait | 3.96-4.01 s | 4.02 s | 3.96-4.03 s |
| longest `JSONRPC.Ping` | 0.0 s | 0.0 s | 0.0 s |

What a teardown asks of the app thread waits behind its own stop. **A dialog the
stopping script has open stays up until Kodi's five-second cut-off**, even when
the script runs `Dialog.Close` the moment it hears the abort, because a builtin
is a message to the app thread. A probe service with a select dialog open that
runs `Dialog.Close(all,true)` on the abort, on the same three Kodis, times from
the request:

| | dialog closed | script ended |
|---|---|---|
| the same builtin, with nothing stopping | 0.02-0.07 s | (still running) |
| the add-on disabled | 5.00-5.08 s | 5.01-5.08 s, after `let's kill it` |

An add-on that restarts its own service in-process can close its dialogs in the
teardown, since Kodi is stopping nothing then. One that Kodi stops cannot close
them before the cut-off.

## `Player.pause()` during a stop freezes Kodi for good

`xbmc.Player().pause()` and `xbmc.Player().stop()` send their message and wait
for the app thread **without releasing the GIL**: neither has the
`DelayedCallGuard` that `play()`, `playnext()`, `playprevious()` and
`playselected()` have (`xbmc/interfaces/legacy/Player.cpp:156-166` at
`22.0rc2-Piers`). `xbmc.executebuiltin(..., wait=True)` is built the same way
(`ModuleXbmc.cpp:123-125`).

Called while Kodi stops a script off its app thread, any add-on's, the call
never returns. The calling thread holds the GIL and waits for the app thread;
the app thread waits for the script manager's lock; the thread running the stop
holds that lock and waits for the GIL (`take_gil` under `PyEval_RestoreThread`
in `CPythonInvoker::stop`). Kodi stops drawing and answering, and the
five-second cut-off does not end it. The stacks are in
[`kodi-freeze-diagnosis`](../kodi-freeze-diagnosis/SKILL.md#a-python-call-during-an-add-ons-stop).

Observed with an add-on whose thread pauses through `pause()`:

| | Kodi 22 beta | Kodi 22.0-RC1, Flatpak |
|---|---|---|
| a pause 1 s into another add-on's 4 s stop | froze 3 of 3 | froze 3 of 3 |
| the add-on itself disabled within 50 ms of its pause | froze 6 of 6 | not run |
| both, with the pause sent through JSON-RPC | froze 0 of 9 | froze 0 of 9 |

That the same holds for `stop()` and `executebuiltin(..., wait=True)` is
inferred from the same missing guard, not reproduced.

**Pause, resume and stop through JSON-RPC instead.** `xbmc.executeJSONRPC`
releases the GIL for the whole call (`ModuleXbmc.cpp:134`), so the stopping
thread gets it and the stop ends. `Player.PlayPause` takes `"play": false`,
`true` or `"toggle"`, and answers `FailedToExecute` where the player cannot
pause (`json-rpc/PlayerOperations.cpp:358-359`); `Player.Stop` stops. A call
that lands during such a stop still waits for the app thread, until the stop is
over: when it lands on the add-on's own stop, the stop takes the full five
seconds (5.0-5.2 s observed) instead of freezing Kodi.

## A `threading.Thread` subclass must not keep `_stop`

Python 3.12 and earlier call `self._stop()` from `Thread.join()` and
`Thread.is_alive()` once the thread has ended. Python 3.13 removed the method.
A subclass that keeps a flag of its own in `self._stop` raises from every join
of an ended thread on the older Pythons and runs cleanly on the newer. This,
run under each CPython outside Kodi:

```python
import sys, threading

class Worker(threading.Thread):
    def __init__(self):
        super().__init__(daemon=True)
        self._stop = False          # a stop flag of the subclass's own

    def run(self):
        pass

w = Worker()
w.start()
print(sys.version.split()[0], "has Thread._stop:", hasattr(threading.Thread, "_stop"))
try:
    w.join()
    print("join() returned; is_alive():", w.is_alive())
except Exception as error:
    print("join() raised", type(error).__name__ + ":", error)
```

```
3.11.15 has Thread._stop: True
join() raised TypeError: 'bool' object is not callable
3.12.13 has Thread._stop: True
join() raised TypeError: 'bool' object is not callable
3.13.5 has Thread._stop: False
join() returned; is_alive(): False
```

Which Python an add-on runs on is the Kodi build's: Kodi's own dependency builds
bundle 3.11.7 for 21.3 Omega (3.8.15 on Windows) and 3.14.10 for 22.0rc2 Piers
(`tools/depends/target/python3/PYTHON3-VERSION`,
`project/BuildDependencies/scripts/`), and a Linux distribution's package takes
the distribution's Python. So the same teardown can pass on one Kodi and stop at
its first join on another, leaving the rest of it undone (inferred).

Name a subclass's own state so that `threading.Thread` does not use it
(`_stopping`). The names to avoid are those of `dir(threading.Thread)` and of
`vars(threading.Thread())` on every Python the add-on supports.

## Diagnosing a teardown that will not finish

Dump every thread's stack when a join goes long — and **dump it twice**. Blocked
and merely-slow are indistinguishable from one dump and obvious from two.

Log it at warning level, not debug: the person whose box is wedged has no reason
to be running with debug logging on.

## What fails silently

- The five-second "kill" does not kill.
- A window-property stop flag is lowered by the wrong generation.
- A setting write during an update is dropped with no error.
- An orphan thread keeps its own database connections and keeps working.
- A stuck teardown can leave a shared flag raised until Kodi restarts.
- A `Dialog.Close` sent from a teardown Kodi is running waits until Kodi has
  given up on that teardown.
- `Thread._stop` clashes only on Python 3.12 and earlier, so a test run on a
  newer Python passes.

## Open questions

- The ~10 s generation overlap was measured on one machine during a repository
  update; whether it scales with add-on size or thread count is unknown.
- Whether Kodi 22 changed the unload-then-replace ordering in
  `CAddonInstallJob::DoWork` has not been checked.
- A stop on the app thread, as at quit, pumps the app messenger while it waits
  (`PythonInvoker.cpp:526-529`), so a `Dialog.Close` might run there. A service
  with a dialog open still held a Kodi 22 quit for 6 to 12 s, and why has not
  been traced.

## See also

- [`kodi-plugin-handles`](../kodi-plugin-handles/SKILL.md) — the other way an
  add-on hangs something
- [`kodi-announcements`](../kodi-announcements/SKILL.md) — the shared thread your
  callbacks arrive on
- [`kodi-freeze-diagnosis`](../kodi-freeze-diagnosis/SKILL.md) — when it is Kodi
  rather than your add-on
