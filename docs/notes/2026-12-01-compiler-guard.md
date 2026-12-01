# A crash of the driver's compiler leaves one pipeline out, not the run (`LEONIDA_COMPILER_GUARD`)

Ported from [eikkapine/jaxe](https://github.com/eikkapine/jaxe) `8a1a3ca` (2026-12-01, one squashed commit,
no history shared with ours, so copied by hand): `jaxe-gpu/src/pipeline/make.rs` and the `warm-bad.txt`
helpers in `known.rs`. Not measured on AMD by us: we have no AMD card.

## What it does

jaxe reports that AMD's shader compiler crashes inside `amdxc64.dll` on an RX 9070 XT while it makes a
pipeline, with a read of the first pages of the address space, and not on the same pipelines in every run.
In our tree nothing caught that: the loader's crash reporter wrote a report and the run ended.

Now, while a pipeline worker is inside the driver's compile (`ID3D12Device::Create*PipelineState`, through
`library::pipeline`), an access violation below 64 KiB on that thread is caught by a vectored handler. The
handler notes where, wakes a watcher thread and leaves the worker asleep for good, since the crash may have
been under one of the driver's locks. The watcher:

- logs the pipeline's key and shaders, the faulting address and instruction;
- appends the key to `warm-bad.txt` beside the pipeline library (the cache folder, outside the
  repository), tagged with the translator and driver fingerprint;
- marks the pipeline as not made, so its draws or dispatches are dropped as an untranslated one's are;
- gives the worker's place in the queue counts back and starts a worker in its place.

Later runs read `warm-bad.txt` and do not compile the listed pipelines again, until the driver or the
translator changes (the fingerprint then differs and they are tried again). A line with a bare key, added by
hand, holds for every fingerprint.

Only the driver's compile is guarded. A crash in our own translation, in a load from the pipeline library
(which holds a lock per name), or on any thread that is not a pipeline worker still ends the run with a
crash report, as before.

## Switches

- `LEONIDA_COMPILER_GUARD=0`: no handler, and such a crash ends the run, as before. On by default: it
  acts only where the run would otherwise end, and costs one lock per pipeline made when nothing crashes.
- `LEONIDA_WARM_BAD=0`: `warm-bad.txt` is not read (pipelines in it are compiled again).

## Risk

The sleeping worker keeps whatever the driver held when it crashed. If that was a lock other driver calls
need, the run hangs instead of ending. jaxe runs with the guard on by default on AMD; we have not seen a
case either way.

## Port changes

- jaxe marks the whole build (translation included) as guarded; here only the driver's compile is, so a
  bug of ours still gives a crash report.
- Building no longer goes through `OnceLock::get_or_init`, which would have kept every later caller (and
  the watcher) waiting on a crashed worker. The panic catch from before stays. `now` (the ray-tracing
  structure builder's check) waits for a worker that is making the pipeline instead of building it twice.
- Our tree had no reader or writer of `warm-bad.txt` (the comment in `known.rs` named it); jaxe's line
  format is kept.

## Tested

The build and the tests only, no run of the game on any card. `cargo clippy --workspace
--all-targets` and `cargo clippy -p leonida-gpu --all-targets --all-features` with `-D warnings` pass;
`cargo test -p leonida-gpu` passes (535) with three new tests: a listed pipeline is not compiled, only a
worker's compile is marked, and the list's fingerprint rule. A real driver crash was not reproduced.

If you have an AMD card, please report your card, driver, and whether a run that used to end in the
driver's compiler now goes on (the log line "the driver's compiler crashed making a pipeline").
