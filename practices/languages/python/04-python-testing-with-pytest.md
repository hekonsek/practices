<!-- id: 01a27f5a-2269-7633-8957-509e04983e0b -->
# Python testing with pytest

Status: 🟢

Python ships with the `unittest` module in its standard library, but its API is verbose and needs a lot of boilerplate. `pytest` has become the de facto standard for testing in the Python ecosystem. Tests are plain functions using plain `assert` statements.

pytest comes with clean fixtures support and a large plugin ecosystem covering common needs (such as coverage reporting, parallel execution, etc). pytest can also run existing `unittest` test suites, so adopting it doesn't require rewriting old tests.

We recommend using pytest as the test framework for every Python project and running the test suite as part of CI. Test code should follow similar standards to production code, including [type hints](03-python-type-hints.md).
