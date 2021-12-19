We are developing our project in python, that is why we have to create own build system for automation of some process like testing, linters' checking, etc.

By now build system consists of one python script [build-system-script.py](https://github.com/DF5HSE/SE2021Practice/blob/main/build-system-script.py). You can launch it by:

`python3 build-system-script.py <command>`

Available commands are:
- `install-depends` -- install dependencies, listed in `requirements.txt`.
- `type-check` -- run [mypy](https://mypy.readthedocs.io/en/stable/), which check matching
of types in source python files.
- `flake8` -- run [flake8](https://flake8.pycqa.org/en/latest/index.html) linter above source files
- `pylint` -- run [pylint](https://www.pylint.org/) linter above source files
- `test` -- run tests.
- `check-coverage` -- check coverage of source files by tests.
- `all-checks` -- run all checks commands.