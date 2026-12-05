# Automations

A collection of standalone Python automation scripts under `scripts/`. Each script declares its Python version and dependencies inline, so you can copy it out of the repository and run it with uv. See the [uv script guide](https://docs.astral.sh/uv/guides/scripts/).

## Run a script

With [uv installed](https://docs.astral.sh/uv/getting-started/installation/), pass the path to the script you want to run.

```sh
uv run path/to/script.py
```

## Set up development

The development tools use Python 3.12 or newer. From the repository root, install the locked dependencies and activate the Git hooks.

```sh
uv sync --locked
uv run --locked pre-commit install
```

Run isort and Black across tracked Python files with `uv run --locked pre-commit run --all-files`.
