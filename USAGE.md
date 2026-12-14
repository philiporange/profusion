# Profusion Usage Reference

Profusion is a Python library with four Bloom filter classes. A Bloom filter is a compact structure that answers "have I seen this string before?" with no false negatives and a small, tunable chance of false positives. It cannot list or remove what it holds. There is no command-line interface; everything is used from Python.

| Class | Purpose | Persistence |
|---|---|---|
| `Bloom` | Membership test | ZIP file via `save` / `load` |
| `CountingBloom` | Membership plus per-element counts | ZIP file via `save` / `load` |
| `ScalableBloom` | Membership with automatic growth | ZIP file via `save` / `load` |
| `MMCountingBloom` | Counts in a memory-mapped file shared between processes | The mapped file itself |

## Quick Start

```python
from profusion import Bloom

bf = Bloom(capacity=100000, error_ratio=1e-6)
bf.add("apple")

print("apple" in bf)    # True
print("donut" in bf)    # False (almost certainly)
```

## Installation

Prerequisites: Python 3.6 or newer (per `setup.py`) and a platform with the `fcntl` module (Linux, macOS), because the package imports `MMCountingBloom` at import time.

From a checkout of the repository:

```bash
pip install mmh3
pip install .
```

Runtime dependency: `mmh3`. `requirements.txt` lists `mmh3` and `black`; `black` is only used for formatting. `setup.py` imports the package to read its version, so `mmh3` must already be installed when you run `pip install .` (see Known issues). The `dev` extra adds `black` and `pytest>=3.7`.

## Basic Usage

All constructors take keyword arguments only, except `MMCountingBloom`, which takes a required positional `name`. `Bloom`, `CountingBloom`, and `ScalableBloom` accept `str` (encoded as UTF-8) or `bytes`; `MMCountingBloom` accepts `str` only.

### Bloom

```python
from profusion import Bloom

bf = Bloom(capacity=1000000, error_ratio=1e-5)
bf.add("apple")
bf.add("banana")

print(bf.check("apple"))             # True
print("cherry" in bf)                # False (almost certainly)
print(bf.check_then_add("durian"))   # False: it was not present, and is now added
print(bf.check_then_add("durian"))   # True

bf.save("fruit.bloom")               # ZIP file with metadata.json and bf.bin

bf2 = Bloom(path="fruit.bloom")      # loads the saved filter
print("banana" in bf2)               # True
```

`Bloom(path=...)` loads the file if it exists; if the path does not exist, a new empty filter is created and the path is remembered, so a later `save()` with no argument writes there.

### CountingBloom

```python
from profusion import CountingBloom

cbf = CountingBloom(capacity=1000000, error_ratio=1e-5, bin_size=255)
cbf.add("apple", amount=3)
cbf.add("banana")

print(cbf.value("apple"))               # 3
print(cbf.value("banana"))              # 1
print(cbf.value("donut"))               # 0
print(cbf.check("apple", trigger=2))    # True: count >= 2
print(cbf.check("apple", trigger=4))    # False

cbf.save("counts.bloom")

cbf2 = CountingBloom()                  # loading is done with load(), see Known issues
cbf2.load("counts.bloom")
print(cbf2.value("apple"))              # 3
```

Counts are stored in bins that saturate at `bin_size`. Because several elements can share a bin, `value` returns the minimum over the element's bins and can over-report, never under-report.

### ScalableBloom

```python
from profusion import ScalableBloom

sbf = ScalableBloom(max_error=1e-5, initial_size=1024, growth_factor=2)
for i in range(10000):
    sbf.add(f"element_{i}")

print(sbf.check("element_42"))            # True
print(sbf.check_then_add("new_element"))  # False
print(sbf.check_then_add("new_element"))  # True
print(sbf.blooms, sbf.threshold, sbf.elements)  # internal filter count, capacity so far, elements added

sbf.save("scalable.bloom")

sbf2 = ScalableBloom()
sbf2.load("scalable.bloom")
```

When the number of `add` calls exceeds the combined capacity of the internal filters, a new, larger internal filter is appended. Each filter uses a tighter error rate than the last, so the overall error stays bounded by `max_error`.

### MMCountingBloom

```python
import os
from profusion import MMCountingBloom

mm = MMCountingBloom("page_views", capacity=100000, error_ratio=1e-5, dir="/tmp")
mm.add("home")
mm.add("about", amount=2)

print(mm.value("about"))             # 2
print(mm.check("home"))              # True (default trigger is 1)
print("missing" in mm)               # False

other = MMCountingBloom("page_views", capacity=100000, error_ratio=1e-5, dir="/tmp")
print(other.value("about"))          # 2: same backing file

mm.zero()                            # reset every count
os.remove(mm.path)                   # delete the backing file when finished
```

The backing file is `<dir>/<name>.mmcb`. Every `add`, `value` and `zero` call takes an exclusive `flock` on the file, so several processes can share one filter. The file is created zero-filled if missing, or recreated (wiping its contents) if its size differs from what the current parameters need, so open it with the same `capacity`, `error_ratio` and `dir` every time.

## API Reference

### `Bloom(**kwargs)`

| Keyword | Type | Default | Meaning |
|---|---|---|---|
| `capacity` | number | `1e6` | Expected number of elements. Must be > 0. |
| `error_ratio` | float | `1e-15` | Target false positive rate, strictly between 0 and 1. |
| `path` | str | `None` | If it names an existing file, the filter is loaded from it. |

Sizing: hashes = ceil(-ln(error_ratio) / ln 2); bits = ceil(hashes * capacity / ln 2). With the defaults that is 50 hashes and roughly 72 million bits (about 9 MB).

| Method | Signature | Description |
|---|---|---|
| `add` | `add(s: str) -> None` | Add an element. |
| `check` | `check(s: str) -> bool` | True if the element may be present. |
| `check_then_add` | `check_then_add(s: str) -> bool` | Returns whether it was already present, then adds it. |
| `save` | `save(path: str = None) -> None` | Write a ZIP file. A given `path` replaces the stored one. |
| `load` | `load(path: str) -> None` | Read a ZIP file written by `Bloom.save`. |
| `in` operator | `s in bf` | Same as `check`. |
| `len(bf)` | `-> int` | Number of bits. |
| `str(bf)` | `-> str` | `Bloom filter with <bins> bits`. |

Attributes: `type`, `capacity`, `error_ratio`, `path`, `hashes`, `bins`, `bytes`, `bf`.

### `BloomException`

Raised for invalid parameters and bad files. Messages seen in the code include `capacity must be > 0`, `error_ratio must be between 0 and 1`, `'<path>' must be a file`, `Unrecognized file format '<path>'`, `Input '<path>' contains incorrect bloom type` and `Invalid file format: missing <key>`.

### `CountingBloom(**kwargs)`

Accepts the `Bloom` keywords plus:

| Keyword | Type | Default | Meaning |
|---|---|---|---|
| `bin_size` | int | `255` | Maximum value of each counter. Must be > 0. Determines bytes per counter (255 uses one byte). |

| Method | Signature | Description |
|---|---|---|
| `add` | `add(s: str, amount: int = 1) -> bool` | Add `amount` to each of the element's counters, capped at `bin_size`. Returns True only if every one of those counters is at `bin_size` afterwards. |
| `value` | `value(s: str) -> int` | Minimum counter value across the element's bins. |
| `check` | `check(s: str, trigger: int = -1) -> bool` | True if `value(s) >= trigger`. A `trigger` outside `0..bin_size` (including the default `-1`) is replaced by `bin_size`. |
| `save` / `load` | as `Bloom` | ZIP file holding the parameters and `bf.bin`. `load` requires a file of type `counting bloom`. |
| `in` operator | `s in cbf` | `check(s)` with the default trigger. |

Note that `check_then_add` is inherited from `Bloom` and does not work on counting filters; use `value` / `add`.

### `ScalableBloom(**kwargs)`

| Keyword | Type | Default | Meaning |
|---|---|---|---|
| `max_error` | float | `1e-15` | Overall error bound, `0 < max_error < 1`. |
| `error_decay_rate` | float | `0.5` | Ratio between successive filters' error rates, `0 < rate < 1`. |
| `initial_size` | int | `131072` (`128 << 10`) | Number of bits in the first internal filter. Must be > 0. |
| `growth_factor` | number | `4` | Each new filter has this many times more bits than the previous. Must be >= 1. |
| `path` | str | `None` | See Known issues; use `load()` instead. |

| Method / attribute | Signature | Description |
|---|---|---|
| `add` | `add(s: str) -> None` | Add to the newest internal filter; append a new one once `elements > threshold`. |
| `check` | `check(s: str) -> bool` | True if any internal filter reports the element. |
| `check_then_add` | `check_then_add(s: str) -> bool` | If present returns True; otherwise adds it and returns False. |
| `new_bloom` | `new_bloom() -> None` | Append an internal filter manually. |
| `save` / `load` | as `Bloom` | ZIP file with `metadata.json` and `bf_<n>.bin` per internal filter. `load` requires type `scalable bloom`. |
| `blooms`, `elements`, `threshold` | int | Internal filter count, number of `add` calls, total capacity so far. |

### `MMCountingBloom(name, **kwargs)`

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `name` | str | required | File stem; the backing file is `<dir>/<name>.mmcb`. |
| `bin_size` | int | `255` | Counter ceiling, `1..255` (each counter is one byte). |
| `capacity` | number | `1e6` | Expected number of elements, > 0. |
| `error_ratio` | float | `1e-15` | Target false positive rate, strictly between 0 and 1. |
| `dir` | str | `/dev/shm` | Directory for the backing file; it must exist and be writable. |

| Method | Signature | Description |
|---|---|---|
| `add` | `add(s: str, amount: int = 1) -> bool` | Increment counters (capped at `bin_size`) under a file lock. True if all touched counters are at `bin_size`. |
| `value` | `value(s: str) -> int` | Minimum counter across the element's bins. |
| `check` | `check(s: str, trigger: int = 1) -> bool` | True if `value(s) >= trigger`. |
| `zero` | `zero() -> None` | Reset all counters to 0. |
| `in` operator | `s in mm` | `check(s)` with trigger 1. |

Attributes: `path` (full path of the backing file), `bins`, `hashes`, `bytes`, `name`, `dir`. Resources are closed when the object is garbage collected. This class hashes with SHA-256 rather than `mmh3`, and has no `save` / `load`; the file is the persistence.

## Configuration

There are no environment variables or config files. Behaviour is controlled by the constructor keywords above and these module defaults: `CAPACITY = 1e6`, `ERROR_RATIO = 1e-15`, `BIN_SIZE = 255`, `MAX_ERROR = 1e-15`, `ERROR_DECAY_RATE = 0.5`, `INITIAL_SIZE = 128 << 10`, `GROWTH_FACTOR = 4`, `DIR = "/dev/shm"`.

## Common Patterns

- Deduplicate a stream: `if not bf.check_then_add(item): process(item)`.
- Pick `capacity` at or above the number of elements you will add; past it, the false positive rate rises. If the count is unknown, use `ScalableBloom`.
- The default `error_ratio` of `1e-15` is very strict and uses about 50 hashes. A value such as `1e-6` is far smaller and faster when you can tolerate it.
- Persist with `save()` periodically; the ZIP file is deflate-compressed.
- Use `MMCountingBloom` with a `dir` on a RAM-backed or ordinary filesystem to share counters between processes on one machine.

## Troubleshooting

- `BloomException: capacity must be > 0` / `error_ratio must be between 0 and 1`: a constructor argument is out of range.
- `BloomException: Input '<path>' contains incorrect bloom type`: the ZIP was written by a different filter class, or `CountingBloom(path=...)` / `ScalableBloom(path=...)` was constructed with an existing file (construct without `path` and call `load(path)` instead).
- `BloomException: Invalid type: <type>`: `CountingBloom.load()` or `ScalableBloom.load()` was given a ZIP written by a different filter class.
- `BloomException: Invalid file format: missing <key>`: the ZIP lacks an expected entry or metadata field.
- `BloomException: bin_size must be > 0 and <= 255` (`MMCountingBloom`) or `bin_size must be > 0` (`CountingBloom`): `bin_size` is out of range.
- `BloomException: 0 < max_error < 1`, `0 < error_decay_rate < 1`, `growth_factor must be >= 1`, `initial_size must be > 0`: invalid `ScalableBloom` parameter.
- `BloomException: No path specified`: `save()` was called on a `CountingBloom` or `ScalableBloom` with no path given here or at construction.
- `FileNotFoundError` from `MMCountingBloom`: the `dir` does not exist (the default `/dev/shm` is not present on every operating system).

## Known issues

- `CountingBloom(path=...)` and `ScalableBloom(path=...)` on an existing file raise `BloomException` because the base class tries to load the file before the subclass sets its type; create the object without `path` and call `load()`.
- `CountingBloom(path=...)` with a non-existent path raises `FileNotFoundError` instead of creating a new filter; `ScalableBloom(path=...)` with a non-existent path raises `BloomException`.
- `"x" in cbf` (and `check` with no trigger) on a `CountingBloom` is true only when the element's count has reached `bin_size`, not when it has merely been added; pass `trigger=1` to test presence.
- `Bloom.save()` with no argument on a filter created without `path` fails inside `zipfile` instead of raising `BloomException`.
- `Bloom` loaded from a file does not restore `capacity` or `error_ratio`.
- `ScalableBloom` also builds an unused default-sized `Bloom` (about 9 MB) during construction because it calls the base constructor.
- `setup.py` imports the package to read the version, so `pip install .` fails unless `mmh3` is already installed.
- `scripts/run_tests.py` runs only the `Bloom`, `CountingBloom` and `ScalableBloom` tests, not the memory-mapped ones; `scripts/build.sh` formats with `black`, lints with `/usr/bin/flake8`, runs `python3 -m unittest discover -s tests` and downloads a `.gitignore` with `wget`.
