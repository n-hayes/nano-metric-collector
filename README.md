# nano-metric-collector

> Lightweight Python CLI utility (2454dd) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/n-hayes/nano-metric-collector.git
cd nano-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "vertex| pulse| foxtrot"
metric-collector --verbose
```

## Highlights

- Build `0.7.3` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 n-hayes.
