# Profusion

Profusion is a Python library implementing four Bloom filter variants: standard (`Bloom`), counting (`CountingBloom`), scalable (`ScalableBloom`), and memory-mapped counting (`MMCountingBloom`).

Bloom filters are probabilistic data structures for compact membership testing with no false negatives and a tunable false-positive rate. They can quickly test whether an element is definitely not in a set, though they cannot enumerate or remove stored items.

## Installation

```bash
pip install profusion
```

From a local checkout (requires Python 3.6+ and a platform with `fcntl`, such as Linux or macOS):

```bash
pip install mmh3
pip install .
```

Because `setup.py` imports the package to read its version, `mmh3` must be installed before running `pip install .`.

## Quick Start

### Standard Bloom Filter

```python
from profusion import Bloom

bf = Bloom(capacity=1000000, error_ratio=1e-5)

bf.add("apple")
bf.add("banana")
bf.add("carrot")

print("apple" in bf)  # True
print("donut" in bf)  # False

# Save to and load from a ZIP archive
bf.save("bloom_filter.bloom")
bf_loaded = Bloom(path="bloom_filter.bloom")

print("banana" in bf_loaded)      # True
print("elderberry" in bf_loaded)  # False
```

### Counting Bloom Filter

```python
from profusion import CountingBloom

cbf = CountingBloom(capacity=1000000, error_ratio=1e-5, bin_size=255)

cbf.add("apple", amount=3)
cbf.add("banana", amount=2)
cbf.add("carrot", amount=1)

print(cbf.value("apple"))   # 3
print(cbf.value("banana"))  # 2
print(cbf.value("donut"))   # 0

print(cbf.check("apple", trigger=2))   # True
print(cbf.check("banana", trigger=3))  # False

cbf.add("banana", amount=2)
print(cbf.value("banana"))  # 4
```

### Scalable Bloom Filter

```python
from profusion import ScalableBloom

sbf = ScalableBloom(max_error=1e-5, initial_size=1024, growth_factor=2)

for i in range(10000):
    sbf.add(f"element_{i}")

print(sbf.check("element_42"))   # True
print(sbf.check("nonexistent"))  # False

print(f"Internal filters: {sbf.blooms}")
print(f"Total capacity: {sbf.threshold}")

print(sbf.check_then_add("new_element"))  # False (not present, now added)
print(sbf.check_then_add("new_element"))  # True (already present)
```

### Memory-Mapped Counting Bloom Filter

```python
import os
from profusion import MMCountingBloom

mmcbf = MMCountingBloom("my_filter", capacity=1000000, error_ratio=1e-5, dir="/tmp")

mmcbf.add("apple")
mmcbf.add("banana", amount=2)

print(mmcbf.value("apple"))   # 1
print(mmcbf.value("banana"))  # 2

print(mmcbf.check("apple", trigger=1))   # True
print(mmcbf.check("banana", trigger=3))  # False

# Reopen the same backing file with matching parameters
del mmcbf
mmcbf_2 = MMCountingBloom("my_filter", capacity=1000000, error_ratio=1e-5, dir="/tmp")

print(mmcbf_2.value("apple"))   # 1
print(mmcbf_2.value("banana"))  # 2

# Remove the backing file when done
os.remove(mmcbf_2.path)
```

## Components and Structure

- `src/profusion/bloom.py` — `Bloom` standard bit-array Bloom filter and `BloomException`
- `src/profusion/counting_bloom.py` — `CountingBloom` counter-based filter with configurable `bin_size`
- `src/profusion/scalable_bloom.py` — `ScalableBloom` dynamically growing filter with decaying error rate
- `src/profusion/mmapped_counting_bloom.py` — `MMCountingBloom` `mmap`-backed, `flock`-synchronized counting filter
- `tests/` — `unittest` suites for each filter implementation (`python3 -m unittest discover -s tests`)

For detailed API documentation, defaults, persistence behavior, and caveats, see [USAGE.md](USAGE.md).
