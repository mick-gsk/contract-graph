# contract-graph

Check whether your TypeScript client still matches your Python API without starting
either service. For example, a backend can add a field that the frontend never reads,
or a client can expect a string where the server sends a number.

## Find a mismatch in the sample app

Use Git and Python 3.11+. Run these commands in Bash. In Windows PowerShell,
replace the activation line with `.venv\Scripts\Activate.ps1`.

```bash
git clone https://github.com/mick-gsk/contract-graph.git
cd contract-graph
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
contract-graph analyze --root tests/fixtures/fullstack_basic --config tests/fixtures/fullstack_basic/contract-graph.yaml --format json --output sample.json
```

Open `sample.json` and search for `match_mode`. The [Python model](tests/fixtures/fullstack_basic/backend/models.py)
defines the field, but the [TypeScript client](tests/fixtures/fullstack_basic/frontend/types.ts) omits it.
Both files belong to a deliberately inconsistent test case.

## Check your own repository

From the root of your application, generate a configuration if you don't already
have one. Adjust the provider and consumer paths in `contract-graph.yaml` to match
your source directories. On Windows, set `$env:PYTHONUTF8 = "1"` in PowerShell
if the terminal cannot print Unicode.

```bash
contract-graph init --preset fullstack
contract-graph analyze
contract-graph check --fail-on high
```

The CI check uses these exit codes:

- Exit code `0`: no findings above threshold.
- Exit code `1`: findings matched the configured fail threshold.
- Exit code `2`: configuration or runtime input error.

## How it works

`contract-graph` builds a directed graph from cross-boundary artifacts.

1. Parse: discover models, routes, interfaces, and config readers.
2. Discover: match provider contracts to consumer contracts.
3. Compare: detect field/type/optionality mismatches.
4. Policy: convert mismatches into CI-relevant findings.
5. Report: output terminal, JSON, or Markdown reports.

Detected mismatch families:

- Missing field in consumer.
- Missing field in provider.
- Type incompatibility.
- Optionality mismatch.
- Phantom type.

## Integration with drift

`contract-graph` and `drift` are complementary:

- `contract-graph` focuses on static cross-boundary contract drift (v1: Pydantic ↔ TypeScript).
- `drift` can consume structured findings for broader reliability workflows.

**CLI Integration:**

```bash
contract-graph analyze --format json | drift ingest
```

For complete integration guide, see [docs/drift-integration.md](docs/drift-integration.md).

**Stable Output Contract:**
All JSON output conforms to [`src/contract_graph/output_schema.json`](src/contract_graph/output_schema.json), ensuring reliable downstream tooling integration.

## Development

```bash
make install
make lint
make type-check
make test
make test-cov
```

Additional docs:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [DEVELOPER.md](DEVELOPER.md)
- [docs/MAINTAINER_RUNBOOK.md](docs/MAINTAINER_RUNBOOK.md)
- [docs/REPOSITORY_GOVERNANCE.md](docs/REPOSITORY_GOVERNANCE.md)
- [ROADMAP.md](ROADMAP.md)
- [SECURITY.md](SECURITY.md)

## License

MIT
