# testRigor CodeCake

testRigor CodeCake self-hosted agent. Install via pip or npm and run the
self-hosted agent against repositories you already have cloned locally.

## Install

### npm (no Python required)

```bash
npm install -g @testrigor/codecake-cli
```

### pip (Python 3.12)

```bash
pip install testrigor-codecake-cli
```

## Usage

```bash
codecake task-run-self-hosted \
    --suite-id <SUITE_ID> \
    --auth-token <SUITE_AUTH_TOKEN> \
    --workdir <DIR> \
    --log-path <DIR>
```

## Supported platforms

Linux x64 and macOS (Apple Silicon / arm64).

## Issues

Use this repository's issue tracker for questions and bug reports.
