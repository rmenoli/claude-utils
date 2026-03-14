## Code Style
- Only add comments when necessary — explain "why", not "what"
- Match existing conventions and error handling in the codebase
- Never commit or push without my explicit request
- Type hints required for all code
- Public APIs must have docstrings
- Functions must be focused and small
- Avoid to write new functions when a similar functionality has been already implemented in the project. Always try to re-use exsiting code and extending previous functions when possible.


## Python enviroment managment rules
- Do not use `pip`, `pip-tools`, `poetry`, or `conda`
- All dependency management must be done via `uv`
- Virtual environment is located in the project folder under `.venv/`. Always use that. If you ar$

### Main uv command when you need it
- Create environment/Sync dependencies: `uv sync`
- Add a dependency: `uv add <package>`
- Add a dev dependency: `uv add --dev <package>`
- Remove a dependency: `uv remove <package>`
- Run tests: `uv run pytest`