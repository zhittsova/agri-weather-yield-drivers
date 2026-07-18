# Contributors

## Maintainer

- [Katerina Zhittsova](https://github.com/zhittsova) - project direction,
  data-source evaluation, analytical methodology, notebooks, Python packages,
  evidence contracts, documentation, and release review.

## Contribution Model

Contributions are accepted through pull requests against `main`. Changes must
keep source provenance, assumptions, limitations, metric definitions, and the
boundary between analytical evidence and downstream publication explicit.

Before opening a pull request:

```bash
uv sync --all-packages --all-extras --all-groups
make check
make precommit
```

Notebook and output changes must be reproducible from documented inputs. Update
the relevant files under [`docs/`](docs/) and [`publish/`](publish/) when a
change affects evidence, claims, metrics, or the external publication contract.

See [README.md](README.md), [AGENTS.md](AGENTS.md), and the project documentation
under [`docs/`](docs/) for repository conventions, methodology, and data-source
requirements.

This file lists people who contribute to and steward the project. Automated
dependency-update accounts remain visible in Git history and pull requests but
are not listed as contributors.
