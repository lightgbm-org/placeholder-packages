# placeholder-packages

This repository holds code for generating placeholder wheels, to claim names on PyPI.

```shell
python -m venv .venv
source .venv/bin/activate

# build wheels
pip install build twine
python -m build --wheel -o dist ./lightgbm-cu12
python -m build --wheel -o dist ./lightgbm-cu13

# upload to PyPI
twine upload \
  -r pypi \
  --verbose \
  ./dist/*.whl
```
