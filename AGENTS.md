# AGENTS.md

## Repository layout

- Put each automation in a single file under `scripts/` using a descriptive `snake_case.py` filename.
- Keep scripts independently runnable with uv. Keep helper functions in the same file and avoid imports from other scripts or repository-local modules.
- Declare each script's Python requirement and runtime dependencies in its inline PEP 723 metadata. Use `dependencies = []` for standard-library-only scripts. Keep `pyproject.toml` for repository tooling.
- Put execution behind an `if __name__ == "__main__":` guard. Document required inputs, environment variables, and side effects in the script's docstring or command-line help.
- Read credentials from the environment or the relevant credential provider. Keep secrets and local configuration out of Git.

## Development

- Use uv with Python 3.12 or newer for repository tooling. Run `uv sync --locked` to install the locked development dependencies and `uv run --locked pre-commit install` to activate the Git hooks.
- Run an individual automation with `uv run path/to/script.py`. Check its documented invocation with safe inputs before committing.
- Run `uv run --locked pre-commit run --all-files` to apply isort and Black. Review and stage any changes the hooks make, then rerun the checks.
- Commit `uv.lock` whenever development dependencies change.
