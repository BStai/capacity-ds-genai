# GitHub Copilot Instructions

## Python Coding Standards

1. **Native Generics**: Replace `List`, `Tuple` with `list[]`, `tuple[]`, `Optional[T]`
   with `T | None`, and `Dict` with `dict[]` and so on.
2. **`match` Statements**: Convert `if-elif-else` chains to `match` (Python 3.10+).
3. **Type Hints**: Add type hints to all function arguments and return values.
4. **Google Docstrings**: Use Google-style docstrings.
5. **Pydantic Models**: Use Pydantic for data validation and schema parsing
   (v2.0+).
6. **Inline Comments**: Do not add inline comments unless necessary. Remove
   existing ones that are not helpful.
8. **F-Strings**: Use f-strings for string formatting.
9. **pytest**: Use `pytest` for testing.
10. **Refactoring**: Refactor code to be more modular and reusable; do not change
    underlying logic.
11. **Enums**: Use `enum.Enum` for constant values. If inline strings are used,
    convert them to `(str, Enum)`.
12. **Logging**: Use the `structlog` module instead of print statements.
13. **HTTP Requests**: Use `httpx` instead of `requests`; always set
    `httpx.Timeout(..., connect=...)`.
14. **Line Length**: Keep line length to a maximum of 88 characters.
15. **DataFrames**: Use meaningful names instead of the generic `df` for pandas
    DataFrames.
16. **Exceptions**: Do not over-handle exceptions; keep `try/except` blocks to a
    minimum.
17. **UV**: This is a uv project. Use `uv` commands, python isn't on path (e.g., `uv add <package>`)
    instead of editing `pyproject.toml` manually.
18. **Dashes**: `-` is the proper character to use for dashes in Python (not the en-dash ‑).
19. **Paths**: Use `pathlib.Path` instead of `os.path` for file and directory
    manipulation.
20. **Docstring Format**: Follow these rules to avoid Ruff linting errors:
    - Ensure exactly one blank line between summary and description
    - Insert a blank line before each section (Args, Returns, Raises, Note, etc.)
    - Insert a blank line after each section
    - No blank lines allowed between the end of the docstring and the beginning of the function code
21. NEVER tell llms to respond with json, always use structured outputs instead.
