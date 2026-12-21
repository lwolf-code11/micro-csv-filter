# micro-csv-filter

> Lightweight Python CLI utility (b8170d) for csv filter with clean stdout formatting.

## Installation

```bash
git clone https://github.com/lwolf-code11/micro-csv-filter.git
cd micro-csv-filter
pip install .
```

## Usage

```bash
csv-filter --input "orbit, alpha, prism"
csv-filter --verbose
```

## Highlights

- Build `0.6.6` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 lwolf-code11.
