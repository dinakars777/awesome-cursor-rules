# Python Rules

Cursor rules for Python projects following modern best practices.

## General Principles

- Use Python 3.10+ features (match/case, type hints, etc.)
- Follow PEP 8 style guide
- Use type hints for all function signatures
- Prefer f-strings over .format() or % formatting
- Use pathlib for file operations
- Follow "Pythonic" idioms (list comprehensions, context managers, etc.)

## Type Hints

```python
# Good: Clear type hints
def process_user(user_id: int, name: str) -> dict[str, Any]:
    return {"id": user_id, "name": name, "processed": True}

# Bad: No type hints
def process_user(user_id, name):
    return {"id": user_id, "name": name, "processed": True}
```

## Error Handling

```python
# Good: Specific exceptions
try:
    data = json.loads(response)
except json.JSONDecodeError as e:
    logger.error(f"Failed to parse JSON: {e}")
    raise

# Bad: Bare except
try:
    data = json.loads(response)
except:
    pass
```

## Modern Python Features

```python
# Good: Use match/case (Python 3.10+)
match status_code:
    case 200:
        return "Success"
    case 404:
        return "Not Found"
    case _:
        return "Unknown"

# Good: Use walrus operator
if (match := pattern.search(text)):
    return match.group(1)
```

## What to Avoid

- ❌ Mutable default arguments: `def func(items=[])`
- ❌ Bare except clauses: `except:`
- ❌ Using `*` imports: `from module import *`
- ❌ Not using context managers for files
- ❌ String concatenation in loops

## Example .cursorrules

```
# Python Project Rules

## Language Version
- Use Python 3.10+ features
- Target Python 3.11 for production

## Style & Formatting
- Follow PEP 8
- Use Black for formatting (line length: 88)
- Use isort for import sorting
- Use type hints for all functions

## Code Patterns
- Prefer list/dict comprehensions over loops
- Use pathlib instead of os.path
- Use f-strings for string formatting
- Use dataclasses for data structures
- Use Enum for constants

## Error Handling
- Use specific exceptions, not bare except
- Always log errors with context
- Re-raise exceptions after logging

## Testing
- Use pytest for testing
- Aim for 80%+ code coverage
- Use fixtures for test data
- Mock external dependencies

## Dependencies
- Use pyproject.toml for dependencies
- Pin major versions in requirements
- Use virtual environments

## What NOT to do
- Don't use mutable default arguments
- Don't use global variables
- Don't ignore type checker warnings
- Don't commit commented-out code
```
