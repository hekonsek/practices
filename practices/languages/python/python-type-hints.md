<!-- id: 01a2501c-209a-7b50-be5f-25d830f0a7d8 -->
# Python type hints

Status: 🟢

Python is a dynamically typed language, which makes it quick to write small programs but harder to maintain them once the codebase starts to grow. Type hints (introduced in PEP 484) add optional type annotations to Python code. They don't change how the code runs. Instead, they're checked by static type checkers such as mypy or Pyright, much like TypeScript adds types on top of JavaScript.

Type hints catch a whole class of bugs before the code runs, make refactoring safer, and give IDEs accurate code completion. They also serve as documentation that can't go stale, which helps human readers and AI agents alike. Popular libraries such as Pydantic and FastAPI also use type hints at runtime for data validation and serialization, so typed code is now the norm in the Python ecosystem rather than an exception.

We recommend adding type hints to every new Python project, at least for function signatures and public APIs - ideally everywhere in the codebase. We also recommend running a type checker as part of CI. For existing untyped codebases, type hints can be introduced gradually, module by module. 
