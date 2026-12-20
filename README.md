# delivery-gate

[![CI](https://github.com/ramenprotokol/delivery-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/ramenprotokol/delivery-gate/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)](pyproject.toml)

**A command-line tool that answers GO or NO-GO on a software release, checking what it can prove and asking a named person for the rest.**

[Run it yourself](#run-it-yourself) · [How it works](#how-it-works) · [Limits](#limits) · [Full detail](docs/details.md)

![Terminal showing delivery-gate refusing a release: three automatic checks and one attested check fail, and the decision is NO-GO with exit code 1](docs/demo.png)

<sub>Real output of `delivery-gate check --repo tests/fixtures/fail_repo --ci-status failure`. The folder path inside the quotes is replaced by "..." for privacy.</sub>

Every line of the report is labeled `AUTO` (the tool checked it itself) or `ATTESTED` (a person wrote it down in `release.yaml`, and the tool did not verify it). An attestation never gets upgraded to `AUTO`. The labels come from [`checks/`](src/delivery_gate/checks/), and [188 tests](tests/) cover them.

## What you can do

- **Block a release** until the changelog names the version, CI reported success, dependencies are pinned, and the git tree is clean and tagged.
- **Collect human sign-offs** in [`release.yaml`](docs/details.md#releaseyaml-format): rollback tested, on-call told, approver named, monitoring reviewed. Each needs a yes and a name.
- **Gate in CI.** The exit code is 0 for GO, 1 for NO-GO and 2 for a bad manifest or usage error.
- **Ask why it is blocked.** `delivery-gate investigate` lets a model you supply read the repo and write a fix list. It cannot change the verdict. [Details](docs/details.md#investigate-mode).

## How it works

```mermaid
flowchart LR
    A[Repo and release.yaml] --> B[Auto checks]
    A --> C[Attested checks]
    D[CI status flag] --> B
    B --> E[Report]
    C --> E
    E --> F[GO or NO-GO]
```

| Part | Source | What it does |
|---|---|---|
| Auto checks | [`checks/`](src/delivery_gate/checks/) | Changelog heading, CI status, exact dependency pins, clean tagged git state |
| Attestations | [`checks/attestation.py`](src/delivery_gate/checks/attestation.py) | Requires `answer: true` and a named `by:` for each sign-off |
| Manifest | [`manifest.py`](src/delivery_gate/manifest.py) | Reads `release.yaml`; a quoted `"false"` is rejected, never read as yes |
| Report | [`report.py`](src/delivery_gate/report.py) | Prints the labeled lines, the hold reasons and the decision |
| Investigate | [`investigate.py`](src/delivery_gate/investigate.py) | Optional model that reads the repo with read-only tools and explains the blockers |

A check you mark `not_applicable` needs a written reason and does not block GO.

## Limits

- The tool cannot tell whether an attestation is true. It records who said so.
- `investigate` needs an OpenAI-compatible model API and your own key. The offline demo above does not use it.
- Not on PyPI yet. Install from source.

## Run it yourself

You need Python 3.11 or later.

```bash
git clone https://github.com/ramenprotokol/delivery-gate.git
cd delivery-gate
pip install -e ".[dev]"

delivery-gate check --repo tests/fixtures/fail_repo --ci-status failure   # NO-GO, exit 1
delivery-gate check --repo . --ci-status success                          # gate this repo
pytest
```

In GitHub Actions: `delivery-gate check --repo . --ci-status ${{ job.status }}`. The flags, the `release.yaml` format and the model setup are in [docs/details.md](docs/details.md).

## Credits

Built by [Ramen Protocol](https://ramenprotokol.pages.dev) with AI agents. [MIT license](LICENSE).
